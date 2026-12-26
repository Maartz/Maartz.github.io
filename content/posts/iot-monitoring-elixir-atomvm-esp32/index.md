+++
title = "Erlang on a $3 chip, with AtomVM, Phoenix and Ash"
date = 2025-12-14
description = "Temperature, humidity and gas, from a tiny ESP32 to a LiveView dashboard"
+++

![IoT Monitoring System Overview](illustration.webp)

I've started to play with hardware, and I built a small system that measures the temperature, the humidity and the gas in the air.

I had one rule: no C, and no Arduino IDE. I wanted to stay on the BEAM all the way, from the chip to the dashboard.

And it's possible! Here's the plan:

- an ESP32 with two sensors, running Erlang with [AtomVM](https://www.atomvm.net/)
- an API made with [Ash](https://ash-hq.org/)
- TimescaleDB to store the measures
- a dashboard with LiveView and Chart.js

## Erlang on a tiny chip

![AtomVM running on ESP32](atomvm.webp)

An ESP32 costs around $3. It has Wi-Fi, and about 320 KB of memory. That's not much. The real BEAM wouldn't even start, but AtomVM does. It's a small VM that runs the same bytecode.

The first thing I did was to take two of them and make them talk to each other:

```erlang
%% Simple ping-pong between two ESP32 nodes
-module(ping).
-export([start/1]).

start(RemoteNode) ->
    Pid = spawn(RemoteNode, pong, start, []),
    Pid ! {ping, self()},
    receive
        pong -> io:format("Received pong!~n")
    after 5000 ->
        io:format("Timeout~n")
    end.
```

`spawn` on another node, `!`, `receive`... It's the Erlang you know, on a chip that's smaller than a coin.

You don't get everything, of course. There's no hot code reloading, and only a part of the standard library is there. But it's enough to build something real.

## The sensors

| Sensor | What it measures | How it talks |
|--------|---------|-----------|
| SHT31 | Temperature and humidity | I2C |
| MQ-2 | Gas | Analog |

A piece of advice, because I made the mistake for you: I bought a DHT22 first. It doesn't speak I2C, it has its own protocol on one wire. The SHT31 costs a bit more, but it's much easier to use. And if you care about air quality, take an MQ-135 rather than the MQ-2.

Here's the wiring:

```
ESP32          SHT31
------         -----
3.3V  ───────  VIN
GND   ───────  GND
GPIO21 ──────  SDA
GPIO22 ──────  SCL

ESP32          MQ-2
------         ----
3.3V  ───────  VCC
GND   ───────  GND
GPIO34 ──────  AO (Analog Out)
```

## Reading the temperature

To read the SHT31, we send it a command, we wait 20 ms, and it gives us 6 bytes. Two for the temperature, one to check them, two for the humidity, and one to check again.

*And how do we take that apart?*

That's where Erlang shines. Look at the line with `<<TempMSB, TempLSB, ...>>`:

```erlang
-module(sht31).
-export([start/2, read_temperature_humidity/1]).

-define(SHT31_ADDR, 16#44).
-define(CMD_MEASURE_HIGH, 16#2C06).

start(SDA_Pin, SCL_Pin) ->
    I2C = i2c:open([
        {scl, SCL_Pin},
        {sda, SDA_Pin},
        {clock_speed_hz, 100000},
        {peripheral, "i2c0"}
    ]),
    {ok, I2C}.

read_temperature_humidity(I2C) ->
    CmdMSB = (?CMD_MEASURE_HIGH bsr 8) band 16#FF,
    CmdLSB = ?CMD_MEASURE_HIGH band 16#FF,
    Command = <<CmdMSB, CmdLSB>>,

    ok = i2c:write_bytes(I2C, ?SHT31_ADDR, Command),
    timer:sleep(20),

    {ok, Data} = i2c:read_bytes(I2C, ?SHT31_ADDR, 6),
    <<TempMSB, TempLSB, _TempCRC, HumMSB, HumLSB, _HumCRC>> = Data,

    TempRaw = (TempMSB bsl 8) bor TempLSB,
    HumRaw = (HumMSB bsl 8) bor HumLSB,

    Temperature = -45.0 + (175.0 * TempRaw / 65535.0),
    Humidity = 100.0 * HumRaw / 65535.0,

    {ok, Temperature, Humidity}.
```

We describe the shape of the data, and we get the values. We could even write `<<TempRaw:16, _TempCRC, HumRaw:16, _HumCRC>>`, and Erlang would put the two bytes together for us. The two formulas at the end come from the documentation of the sensor.

## Read, send, sleep

Now we can write the main loop. It connects to the Wi-Fi, reads the sensors, sends the result to our API, and goes to sleep for a minute:

```erlang
-module(iot_node).
-export([start/0]).

start() ->
    register(iot_node, self()),

    %% Start buffer manager for offline resilience
    {ok, _BufferPid} = buffer_manager:start_link(),

    %% Initialize RGB LED for status indication
    {ok, _RgbPid} = rgb_led:start_link(RedPin, GreenPin, BluePin),

    %% Connect to WiFi
    case network:wait_for_sta(StaConfig, 30000) of
        {ok, {Address, _, _}} ->
            %% Start Erlang distribution!
            Node = list_to_atom(io_lib:format("atomvm@~p", [Address])),
            net_kernel:start(Node, #{name_domain => longnames}),
            net_kernel:set_cookie(<<"AtomVM">>),

            start_sensor_monitoring();
        Error ->
            Error
    end.

simple_loop(I2C, ADC) ->
    %% 1. Read sensors
    {ok, Temp, Hum} = sht31:read_temperature_humidity(I2C),
    {ok, RawGas, _, _} = mq_sensor:read_value(ADC),

    %% 2. Build JSON:API payload
    Json = io_lib:format(
        "{\"data\":{\"type\":\"reading\",\"attributes\":{"
        "\"device_id\":\"~s\","
        "\"temperature\":~.2f,"
        "\"humidity\":~.2f,"
        "\"gas_level\":~p}}}",
        [node(), Temp, Hum, RawGas]
    ),

    %% 3. POST to Phoenix backend
    case http_post(ApiUrl, Json) of
        {ok, 201} -> rgb_led:set_color(green);
        {error, _} -> rgb_led:set_color(yellow)
    end,

    %% 4. Sleep and repeat
    timer:sleep(60000),
    simple_loop(I2C, ADC).
```

There's a small RGB LED too. Green when the server has answered, yellow when it hasn't. When there's no screen, that's really handy.

So far so good. But what happens if the server is down? With this version, the loop waits for the network, and during that time nobody reads the sensors.

So I've split it into 3 processes:

- one reads the sensors every minute and puts the result in a buffer. It never waits for anyone.
- one sends the buffer to the API every 10 minutes. This one can be stuck, it's not a big deal.
- the last one keeps an eye on the state, and on the LED.

If the server goes away, we keep measuring, and we send everything when it's back. It's the same answer as on a big server: one process per job.

## The API

On the server, I went for Ash. You describe your resource, and it does the boring part:

```elixir
defmodule MyApp.Monitoring.Reading do
  use Ash.Resource,
    data_layer: AshPostgres.DataLayer,
    extensions: [AshJsonApi.Resource]

  postgres do
    table "readings"
    repo MyApp.Repo
  end

  json_api do
    type "reading"
  end

  actions do
    defaults [:read, :create]

    read :recent do
      argument :hours, :integer, default: 24

      filter expr(inserted_at > ago(^arg(:hours), :hour))
      sort inserted_at: :desc
    end
  end

  attributes do
    uuid_primary_key :id

    attribute :temperature, :float, allow_nil?: false
    attribute :humidity, :float, allow_nil?: false
    attribute :gas_level, :integer
    attribute :device_id, :string, allow_nil?: false

    timestamps()
  end
end
```

You add the routes you want to expose, and Ash takes care of the JSON, the validations and the filters. There's no controller to write.

## The dashboard

![Real-time Dashboard](dashboard.webp)

LiveView, of course. It loads the readings of the last 24 hours, and adds the new ones when they arrive:

```elixir
defmodule MyAppWeb.DashboardLive do
  use MyAppWeb, :live_view

  @impl true
  def mount(_params, _session, socket) do
    if connected?(socket) do
      # Subscribe to new readings
      Phoenix.PubSub.subscribe(MyApp.PubSub, "readings:new")
      # Refresh every minute
      :timer.send_interval(60_000, self(), :refresh)
    end

    {:ok, assign_readings(socket)}
  end

  @impl true
  def handle_info(:refresh, socket) do
    {:noreply, assign_readings(socket)}
  end

  @impl true
  def handle_info({:new_reading, reading}, socket) do
    readings = [reading | socket.assigns.readings] |> Enum.take(100)
    {:noreply, assign(socket, readings: readings)}
  end

  defp assign_readings(socket) do
    readings = MyApp.Monitoring.Reading
    |> Ash.Query.for_read(:recent, %{hours: 24})
    |> Ash.read!()

    assign(socket, readings: readings)
  end
end
```

For the graphs, there's a small hook with Chart.js. The rest is a table:

```heex
<div class="grid grid-cols-1 md:grid-cols-2 gap-6">
  <div class="card">
    <h3>Temperature</h3>
    <canvas id="temp-chart" phx-hook="Chart"
            data-readings={Jason.encode!(@readings)}
            data-field="temperature">
    </canvas>
  </div>

  <div class="card">
    <h3>Humidity</h3>
    <canvas id="humidity-chart" phx-hook="Chart"
            data-readings={Jason.encode!(@readings)}
            data-field="humidity">
    </canvas>
  </div>
</div>

<div class="mt-8">
  <h3>Latest Readings</h3>
  <table>
    <thead>
      <tr>
        <th>Time</th>
        <th>Temperature</th>
        <th>Humidity</th>
        <th>Gas Level</th>
      </tr>
    </thead>
    <tbody>
      <%= for reading <- @readings do %>
        <tr>
          <td><%= Calendar.strftime(reading.inserted_at, "%H:%M") %></td>
          <td><%= reading.temperature %>°C</td>
          <td><%= reading.humidity %>%</td>
          <td><%= reading.gas_level %></td>
        </tr>
      <% end %>
    </tbody>
  </table>
</div>
```

![Interactive Charts](charts.webp)

## A database for the measures

One reading per minute and per chip, it adds up quickly. TimescaleDB is an extension for PostgreSQL which is made for that. It cuts the table by time, and it can keep the averages up to date for us:

```sql
-- Convert readings table to hypertable
SELECT create_hypertable('readings', 'inserted_at');

-- Create continuous aggregate for hourly averages
CREATE MATERIALIZED VIEW readings_hourly
WITH (timescaledb.continuous) AS
SELECT
    device_id,
    time_bucket('1 hour', inserted_at) AS bucket,
    AVG(temperature) AS avg_temp,
    AVG(humidity) AS avg_humidity,
    MAX(gas_level) AS max_gas
FROM readings
GROUP BY device_id, bucket;

-- Query last 7 days efficiently
SELECT * FROM readings_hourly
WHERE bucket > NOW() - INTERVAL '7 days'
ORDER BY bucket DESC;
```

One thing to know before you try: TimescaleDB wants the time column in every unique index, and the primary key is one of them. So `id` alone won't work, you need `id` and `inserted_at`.

## Wrap up

What I like the most is that you never have to change the way you think. A process on the chip, a process on the server, some messages between them. It's the same idea from the sensor to the graph.

Next, I'd like to add CO2 and light, get an alert when there's too much gas, and maybe control the lights. I also want to have a look at Nerves.

If you've got an ESP32 sleeping in a drawer, give it a try. It's $3 of fun.

+++
title = "One liner?"
date = 2022-10-09
+++

In my spare time, I like to mentor on the Exercism platform.

I do Elixir, Swift and a bit of Erlang, even if the latest is not a language I do quite often.

The Ruby syllabus is good, it covers 16 topics, from `Strings` to `Enumeration` and `Ostruct`.

I'd like to emphasize one exercise I've gone through and show how we can go from a one liner to a more production ready code.

The main goal is to show that, yes oneliners are cool and you can brag... but no one cares. Production code is the goto whenever you're trying to solve a kata or whatever.

___

## The gist
```
Given a number, find the sum of all the unique multiples of particular numbers up to but not including that number.

If we list all the natural numbers below 20 that are multiples of 3 or 5, we get 3, 5, 6, 9, 10, 12, 15, and 18.

The sum of these multiples is 78.
```

And here you can find my very first shot.

```ruby
class SumOfMultiples
  def initialize(*multiples)
    @multiples = multiples
  end

  def to(limit)
    return 0 if @multiples.include?(0)
    (0...limit).filter { |integer| @multiples.any? { |multiple| integer.remainder(multiple).zero? } }.sum
  end
end
```

It is quite simple, we make an early return if `multiples` contains 0.
Then we filter on the range from 0 to the `limit`, we use the block to look for a factor, the we filter and then we sum this up.

<!--more-->
___
## Sweet a one liner...
___

That's all folks, it ends here. See you on a next one!

Let's put the glasses up, crack the fingers, and let's dig a bit.

___

Well, at some point we recoginze that we are asking if something is a factor. So defining a `factor?` method would be helpful in communicating clearly what we want to do.

Let's implement that.

```ruby
class SumOfMultiples
  attr_accessor :multiples
  def initialize(*factors)
    @multiples = factors
  end

  def to(limit)
    return 0 if multiples.include?(0)
    (0...limit).sum { |integer| multiples.any? { |multiple| factor?(integer, multiple) } ? integer : 0 }
  end

  private def factor?(integer, multiple)
    integer.remainder(multiple).zero?
  end
end
```

The `factor?` follows the idiom of def that ends with a `?` and returns a boolean.

We check if the remainder of the division of `integer` by `multiple` is equal to zero.

It simplify a bit the `to(limit)` function, furthermore, the `sum` takes a block so we can do some stuff inside it.

One modification done is changing how we acces instance variable by leveraging attribute methods, [you can read more here](https://ivoanjo.me/blog/2017/09/20/why-i-always-use-attr_reader-to-access-instance-variables/)

Inside the block, we access the `multiples` instance variable and do a little ternary, if we've a factor, return the `multiple` otherwise 0.

In short, this first iteration enhance the intent and makes the code much easier to read, despite not being a oneliner anymore... rip.

---

Still I was not really conviced it was over. After all, we can see a pattern emerging. Do you see it?

- public method
- private mehtod
- public method
- private mehtod

What a strange style. It may lead to some cargo cultisme. And yes, [initialize is private](http://jackxxu.github.io/ruby/2016/06/02/ruby-private-initialize-method/).

Let's tackle this.

---

```ruby
class SumOfMultiples

  private

  def initialize(*factors)
    @multiples = factors
  end

  def factor?(integer)
    multiples.any? { |multiple| (integer % multiple).zero? } ? integer : 0
  end

  public

  attr_accessor :multiples

  def to(limit)
    return 0 if multiples.include?(0)
    (0...limit).sum { |integer| factor?(integer) }
  end
end
```

So I've decided to make it the more expressive possible. Another enhancement is to use `%` rather than remainder.

Furthermore, if we think about it twice, it's the `factor`'s duty to return either an integer or 0 if it's not a multiple.

### Huho...

Why on earth would I put the `attr_accessor` inside the public area, it should not be accessible from the outside. Moreover, `multiples=` is never used. It's a vulnerability that we need to cover.

```ruby
class SumOfMultiples

  private

  attr_reader :multiples

  def initialize(*factors)
    @multiples = factors
  end

  def factor?(integer)
    multiples.any? { |multiple| (integer % multiple).zero? } ? integer : 0
  end

  public

  def to(limit)
    return 0 if multiples.include?(0)
    (0...limit).sum { |integer| factor?(integer) }
  end
end
```

Nice. It's clean and tidy, I mean really?

---

Is `factor?` really checking for a factor? It should be put inside another function!

```ruby
  def factor?(integer, multiple) = (integer % multiple).zero?

  def has_factor?(integer)
    multiples.any? { |multiple| factor?(integer, multiple) } ? integer : 0
  end
```

---

Et voila!

Well, I'm not really a fan of this. `factor?` is quite bugging me.

So the factor? method has room to explore refinements. It would allow multiple.factor?(integer) where as a human we would read it as is multiple a factor of integer. 

Indeed, there are the two ways to express this, the name of the method will or at least should encourage one way or the other. is integer a factor of multiple? or is multiple a factor of integer? One way it might be, the other way may never be.

English is strange in a way, because I could read it either way with the given names and still have to think about what it is saying. Perhaps factor_of? would clarify the direction?

I'd be happier if I could do `multiple.factor?(integer)`, it'd be terrific.

### Refinement or Monkey patching?

Ruby allows you to extend the language. It's not an uncommon thing in programming. In Swift, you've got the `extend` keyword. It lets you add some functionnality to existing classes or structs.

In Ruby, there's somehow to flavors:

- Monkey patching
- Refinement

Monkey patching is global, so in the scope of this exercise, there's no biggie. But if we were only limited to the scope of this exercise, this article wouldn't have any reasons to exists. Or maybe someone will use this idea in his billion dollar app...

How do they  work then?

This way.

```ruby
class Integer
  def factor_of?(integer)
    (integer % self).zero?
  end
end
```

I directly modify the `Integer` class and add a `factor_of?` method. Sweet. But what if it clashes with other methods defined elsewhere? Oh that's a nice mess you have here.

Let's check what refinement is.

```ruby
module MathRefinements
  refine Integer do
    def factor_of?(integer)
      (integer % self).zero?
    end
  end
end
```

Here we define a module called `MathRefinements`, inside we refine the Integer class and add the `factor_of?` mehtod.
Unlike monkey patching, refinements are not global. Indeed, hence it's a module, we need to ask for it.

Let's do this with other few enhancement.

```ruby
module MathRefinements
  refine Integer do
    def factor_of?(integer)
      (integer % self).zero?
    end
  end
end

# With Monkey Patch
# class Integer
#   def factor_of?(integer)
#     (integer % self).zero?
#   end
# end

class SumOfMultiples

  using MathRefinements

  private

  attr_reader :multiples

  def initialize(*factors)
    @multiples = factors
  end

  def factors_of(integer)
    multiples.any? { |multiple| multiple.factor_of?(integer) } ? integer : 0
  end

  public

  def to(limit)
    return 0 if multiples.include?(0)

    (0...limit).sum { |integer| factors_of(integer) }
  end
end
```

I've added the monkey patch as well.

Another enhancement is to change the `factor_of?` to `factors_of`, because it is what it does. It returns an array of factors. No more no less.

It was very pleasing to transform this kata code to a production code.

### Conclusion

Oneliners are great, as I said earlier, you can brag about, but no one cares. It's not meant to be runned in production. If you think you can, you've been fooled. Runtimes or compilers doesn't care about 1 or 10 lines.

But humans cares. They will read the code and, I'm sorry to say that the human brain doesn't work like compiler.

Expressiveness is key, readibility is key and following SOLID principles is always a good think to do.

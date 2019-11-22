# Overview
RBI objects are the key part of any Parlour code; a definition is added to the final RBI file for each RBI object you've created.

All RBI objects need to be a child of a namespace: a class or a module. (The `root` namespace, passed as an argument to `Plugin#generate` or returned by `RbiGenerator#root`, is a special namespace which is neither a class nor a module.)

The methods listed below are the methods which you should use to create new RBI objects, or add information to existing ones.

All of the `create` methods all optionally take a block which the new RBI object instance is yielded to. This means that there are two styles for creating nested RBI object structures, and you can use whichever you prefer:

```ruby
root.create_module('Foo') do |foo|
  foo.create_method('bar')
end

# or, equivalently...

foo = root.create_module('Foo')
foo.create_method('bar')
```

The first and only positional argument is the name of the object, while all other arguments are keyword arguments.

> Note: before 0.6.0, the name of the object was also a keyword argument, `name:`.

> Note: most `add` methods were removed in 0.5.0 and replaced with corresponding `create` methods.

These are the `create` methods for each namespace. Click on any of these to see their documentation:

  - [`create_method`](https://aaronc81.github.io/parlour/Parlour/RbiGenerator/Namespace#create_method-instance_method)
  - [`create_class`](https://aaronc81.github.io/parlour/Parlour/RbiGenerator/Namespace#create_class-instance_method)
  - [`create_enum_class`](https://aaronc81.github.io/parlour/Parlour/RbiGenerator/Namespace#create_enum_class-instance_method)
  - [`create_module`](https://aaronc81.github.io/parlour/Parlour/RbiGenerator/Namespace#create_module-instance_method)
  - [`create_attribute`](https://aaronc81.github.io/parlour/Parlour/RbiGenerator/Namespace#create_attribute-instance_method)
    - [`create_attr_reader`](https://aaronc81.github.io/parlour/Parlour/RbiGenerator/Namespace#create_attr_reader-instance_method)
    - [`create_attr_writer`](https://aaronc81.github.io/parlour/Parlour/RbiGenerator/Namespace#create_attr_writer-instance_method)
    - [`create_attr_accessor`](https://aaronc81.github.io/parlour/Parlour/RbiGenerator/Namespace#create_attr_accessor-instance_method)
  - [`create_type_alias`](https://aaronc81.github.io/parlour/Parlour/RbiGenerator/Namespace#create_type_alias-instance_method)
  - [`create_constant`](https://aaronc81.github.io/parlour/Parlour/RbiGenerator/Namespace#create_constant-instance_method)
  - [`create_include`](https://aaronc81.github.io/parlour/Parlour/RbiGenerator/Namespace#create_include-instance_method)
  - [`create_extend`](https://aaronc81.github.io/parlour/Parlour/RbiGenerator/Namespace#create_extend-instance_method)

# Using comments
The following methods are available for using comments:

  - [`add_comment`](https://aaronc81.github.io/parlour/Parlour/RbiGenerator/RbiObject#add_comment-instance_method) _(note: available for all RBI objects, not just namespaces)_
  - [`add_comment_to_next_child`](https://aaronc81.github.io/parlour/Parlour/RbiGenerator/RbiObject#add_comment-instance_method)

It is important to understand that `add_comment` adds a comment directly to that object, meaning that it will appear above the definition in the RBI, no matter where `add_comment` was called.

```ruby
root.create_module('Foo') do |foo|
  foo.add_comment('This is a comment.')
  foo.create_method(name: 'bar')
end
```

The above code produces the following RBI. Note the position of the comment:

```ruby
# typed: strong
# This is a comment.
module Foo
  def bar; end
end
```

If the intention was to add the comment to the method `bar` instead, then you can either use `add_comment_to_next_child`, or call `add_comment` on the method instead.

```ruby
root.create_module('Foo') do |foo|
  foo.add_comment_to_next_child('This is a comment on bar.')
  foo.create_method('bar') do |bar|
    foo.add_comment('This is another comment on bar.')
  end
end
```

This produces:

```ruby
# typed: strong
module Foo
  # This is a comment on bar.
  # This is another comment on bar.
  def bar; end
end
```
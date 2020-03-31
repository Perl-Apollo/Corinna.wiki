[Click here to provide feedback](https://github.com/Ovid/Cor/issues/8).

# `UNIVERSAL::Cor`

All classes in Cor should inherit from `UNIVERSAL::Cor`. This class, in turn, inherits from `UNIVERSAL`. Any _additional_ behavior it provides is via `UNIVERSAL::Role::Cor`. This is to allow backwards-compatibility with inheritance from non-Cor OO code. This might be the entire implementation:

```perl
abstract class UNIVERSAL::Cor isa UNIVERSAL does UNIVERSAL::Role::Cor {}
```

For example, if I want to inherit from [HTML::TokeParser::Simple](https://metacpan.org/pod/HTML::TokeParser::Simple) to provide a better interface, I might want to do this:


```perl
class HTML::TokeParser::Cor isa HTML::TokeParser::Simple does UNIVERSAL::Role::Cor {
    method CONSTRUCT (%args) {
        if ( called directly and not from a child's CONSTRUCT method ) {
            $self->NEW(%args);
        }
    }

    # base method does nothing, but it means it's always safe to call next::method
    method ADJUST () {}

    method NEW (%args) {
        foreach my $key (%args) {
            # validated against :new
            # throw exception if slot for $key doesn't have :new or :new(optional)
            # assign $args{$key} to a slot. Any slot assignment checks :isa
        }
        foreach $attr (:new required attributes) {
            # throw exception if missing
        }
    }
}
```

That allows me to inherit from a non-Cor class, but still have all of the power of Cor.

# `UNIVERSAL::Role::Cor`

This is a first-pass suggestion of the Cor object behavior. It does provide a lot of behavior, but hopefully with sensible defaults that are easy to override. In particular, it might be nice to have the `to_string` be automatically called when the object is stringified. No more manual string overloading!

```perl
role UNIVERSAL::Role::Cor v.01 {
    method new(%args)   { ... }    # should be in `UNIVERSAL::Cor`?
    method can ()       { ... }    # with no args, returns list of methods (with sigs?)
    method does ()      { ... }    # with no args, returns list of consumed roles
    method isa ()       { ... }    # with no args, returns linearized ISA

    # these new methods are merely being mentioned, not
    # suggested. All can be overridden
    method to_string ()    { ... }    # overloaded?
    method clone ()        { ... }    # (shallow?)
    method object_id ()    { ... }    # guid, but only for the life of the program?
    method meta ()         { ... }    # MOP
    method dump ()         { ... }    # read-only to show internals (for debugging)
}
```

# Methods

## `isa`

Like `&UNIVERSAL::isa`, but calling it without arguments returns a linearized list of parents.

## `does`

Like `&UNIVERSAL::DOES`, but calling it withough aruguments returns a list of consumed roles.

Questions:

1. If role `Foo` is consumed but one or more methods are excluded or aliased, it's actually a different role. How should that be represented?
2. If a parent consumes a role, should we return that, too? I think not, but open to counter-arguments.

## `to_string()`

Overloaded stringification of Cor classes is assumed and the `to_string` method will be called automatically. It behaves like the current object stringification, but is easy to override in a subclass.

## `clone(%args)`

Provide a shallow clone of the object.  It takes an _optional_ list of named arguments, which it then uses to update the values of any corresponding slots.

For example (lifted from a Damian Conway example):

```perl
class Box {
    has ($height, $width, $depth) :reader :new;
        ...
    }

my $original_box = Box->new(height=>1, width=>2, depth=>3);

my $cloned_box   = $original_box->clone();          # h=1, w=2, d=3

my $updated_box  = $original_box->clone(depth=>9);  # h=1, w=2, d=9
```

The argument list permitted by clone() should be identical to that permitted by new(), and should be processed in exactly the same way, with the caveat that required arguments, of course, can be supplied by the existing object.

# `object_id()`

A GUID for an object. Cloning an object generates a different GUID.

# `meta()`

Returns a [MOP](https://metacpan.org/pod/MOP) instance for this class.

# `dump()`

Provides a string dump of data slots, perhaps similar to [Data::Printer](https://metacpan.org/pod/Data::Printer). Used only for debugging.

Poorly named. Suggestions needed.

# Compatibility

As you read the following, please keep in mind that  I don't know that the `CONSTRUCT`, `ADJUST`, `NEW`, or `DESTRUCT` (see [Constructors](https://github.com/Ovid/Cor/wiki/Constructors) and [Destructors](https://github.com/Ovid/Cor/wiki/Destructors)) should necessarily be in the base class because that means inheriting from non-Cor classes will break.

But if we put them in the `UNIVERSAL::Role::Cor`, they get flattened into your class and you can't override them. This is a major problem to be considered.

The alternatives:

* Ignore this (not acceptable)
* Put those methods in `UNIVERSAL::Cor` and require non-Cor classes to inherit from that if we inherit from them (that will probably break everything)
* Agree that Cor cannot inherit from non-Cor classes
* Inheriting from a non-Cor class creates a "mixin" class that slips between Cor and non-Cor
* Something else that someone smarter comes up with

The "mixin" idea is probably bad, but it works like this (note that there is no longer a reason to consume the role):


```
class HTML::TokeParser::Cor isa HTML::TokeParser::Simple {
    ...
}
```

Cor sees that the class we're inheriting from does not inherit from `UNIVERSA::Cor`, so it creates an anonymous class that is inserted _between the Cor and core class:

```
+--------------------------+
| HTML::TokeParser::Simple |
+--------------------------+
             ^
             |
+--------------------------+
|    Cor::Mixin::123456    |
+--------------------------+
             ^
             |
+--------------------------+
|   HTML::TokeParser::Cor  |
+--------------------------+
```

It is the `Cor::Mixin::` class that would consume the `UNIVERSAL::Role::Cor` role, thus allowing `HMTL::TokeParser::Cor` to override the universal behavior, but allow `HTML::TokeParser::Simple` to not inherit what it doesn't need.

I seriously doubt this approach will work, but it's the only thing I can think of right now that can allow us to try to allow Cor to inherit from core. Mixing Cor and core constructors will be difficult.
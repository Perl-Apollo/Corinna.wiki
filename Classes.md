[Click here to provide feedback](https://github.com/Ovid/Cor/issues/5).

**Note**: this is very rough and written in a pre-coffee morning haze while enjoying the luxury of coronavirus (which I don't have) confinement in southern France. Be gentle!

# Classes

Based off of [our grammar](https://github.com/Ovid/Cor/wiki/Cor-Grammar), declaring a Cor class can be as simple as:

```perl
class Foo {}

my $foo = Foo->new;
```

Of course, that object does nothing and is relatively useless, but you get the idea.

A class is:

* A declaration of a namespace (required)
* A version (optional)
* Classes it inherits from (optional)
* Roles it consumes (optional)
* Slots it has (optional)
* Methods it provides (optional)

You can read the [grammar](https://github.com/Ovid/Cor/wiki/Cor-Grammar) (that's more accurate), but basically, it looks like this:

```perl
class CLASSNAME VERSION isa LIST,OF,PARENTS does LIST,OF,ROLES {
    has ...
    has ...

    method foo (...) {...}
    method foo (...) {...}
}
```

So, nothing too radical. A `Customer` class which inherits from `Person` and implements `Serliazable::JSON` might look like this:

```perl
class Customer v1.31.0 isa Person does Serializable::JSON v0.03.2 {
    use DBI;

    has $customer_id :reader :builder;
    has $dbh = DBI->connect(...);

    method _build_customer_id {
        $customer_id = $dbh->selectcol_arrayref(...)->[0];
    }
}
```

We are considering allowing a "descriptor" before the class keyword. Currently, the only descriptor is `abstract` and that says "this class is abstract, must be inherited from, and we'll blow up and ruin your day if you try to instantiate it, so don't do that."

# Versions

In the class declaration (the first line), the every namespace listed is allowed to have a version number after it. For the class declaration, this is the version of the class. For the parents or roles, this is the minimum version of the class which is required.

Versions in Cor are defined as `VERSION ::= 'v' DIGIT {DIGIT} '.' DIGIT {DIGIT} '.' DIGIT {DIGIT}`. This raises some questions.

* What if we inherit from a non-Cor class which uses a different version scheme?
* Same question for roles if we allow consumption of non-Cor roles.
* How do we pin an exact version?
* How do we omit unwanted versions?
* Do we care about module authority?

[A single version scheme is highly desirable](https://xdg.me/blog/version-numbers-should-be-boring/) and I believe that my version scheme, as presented, is possibly too limited.

# Cor Behavior

Classes in Cor have the following behaviors:

* Inherits by default from `UNIVERSAL::Cor`
* Can inherit from non-Cor classes
* Use [C3 method resolution](https://en.wikipedia.org/wiki/C3_linearization)
* Allows multiple inheritance (reluctantly)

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

**Note**: I don't know that the `CONSTRUCT`, `ADJUST`, or `NEW` (see [Constructors](https://github.com/Ovid/Cor/wiki/Constructors)) should necessarily be in the base class because that means inheriting from non-Cor classes will break.

But if we put them in the `UNIVERSAL::Role::Cor`, they get flattened into your class and you can't override them. This is a major problem to be considered.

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
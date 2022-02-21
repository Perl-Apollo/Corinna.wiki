# Preface

This is a work in progress. Some of this won't be _exact_ mirrors of one another because I don't want to keep repeating some core assumptions of Corinna (such as true encapsulation). Also, for now, we'll try to stick with features which will be in released in the early versions of Corinna, not the full spect.

For those new to Corinna, here's a quick guide on how to convert from Moose or Moo (Moo/se) to Corinna. We will cover some of the basics.

Assume all Corinna examples begin with:

```perl
use feature 'class';
```

Assume all Moose examples end with:

```
__PACKAGE->meta->make_immutable;
```

Internally, that makes the Moose class definition immutable, not the object itself. However, it has the benefit of a significant performance improvement. There is no analog to `make_immutable` in Corinna because it is not necessary (it's also not necessary in Moo, but it's supported for those who wish to make it easier to upgrade from Moo to Moose.


# Attributes

## Instance Attributes

In Moo/se, [object attributes](https://metacpan.org/dist/Moose/view/lib/Moose/Manual/Attributes.pod) hold state for the object. In Corinna, they are called 'fields' and are declared with the `field` keyword.

An attribute in Corinna is declared with the `field` keyword. Inside the class, you can access its value directly in methods:

```perl
class Point {
    field ( $x, $y ) :param;

    sub  move_x ($dx) {
        $x += $dx; # no method call needed
    }

    sub  move_y ($dy) {
        $y += $dy; # no method call needed
    }
}
````

### Read-write attributes

Using the first example from the Moose attribute POD:

```perl
package Person;
 
use Moose;
 
has 'first_name' => ( is => 'rw' );
```

In Corinna, that would be:

```perl
class Person {
    field $first_name :reader :writer :param;
}
```

`field $first_name` simply declared an instance variable. By default, they are not exposed outside the class without a `:reader` or `:writer` attribute (or both).

`:reader` allows one to call `$person->first_name` to get the first name.

`:writer` allows one to set the first name via `$person->set_first_name("Bob");` The "writer" is `set_first_name`, not `first_name` (this may change). Because Perl does not, at the present time, allow multimethods, we have preferred to not build in a special case for this.

Again, this may change.

`:param` says "you can pass this value as a parameter to the constructor."

### Read-only attributes

Moose:

```perl
has name => ( is => 'ro' );
```

Corinna:

```perl
field $name :reader :param;
```

### Private attributes

Moose:

```perl
# you can also use `is => 'bare'`, but in practice, no one
# does because it's painful to use
has _private => ( is => 'rw' );
```

Corinna:

```perl
field $private;
```

Note that the Corinna version is really private. The Moose version still lets you call `$object->_private`. If you really don't want the method in Moose, you can set `is => 'bare'` (which we won't go into here), but the developer can still use `$object->{_private}` to get at the data. This is not possible in Corinna (though the developer can jump through a few hoops using the MOP to get at that data).

### Non-constructor attributes

You may wish to declare instance data that cannot be set via the constructor. By default, with Moo/se, everything can be set via the constructor and you must _ask_ with `init_arg` for it not to be set.

Moose:

```perl
has some_data => {
    is       => 'ro',
    init_arg => undef, # not set via constructor
);
```

Corinna:

Simply omit the `:param` modifier.

```perl
field $some_data :reader;
```

### Default values

In Moose, you set a default value via the `default` setting in the `has` option list, or via a `builder` (there are a number of ways of doing this, but we'll use a common idiom):

```perl
has _cache => (
    is       => 'ro',
    init_arg => undef,
    builder  => '_build__cache',
);

sub _build__cache {
    return Some::Cache->new;
}
```

Corinna:

```perl
has $cache { Some::Cache->new };
```

Note that one significant difference between these two styles is in in Moo/se, a subclass can override `_build__cache` and provide a different value. That is not the case for Corinna. [I explain why here](https://ovid.github.io/articles/the-problem-with-builder.html). If Perl had a decent type system, this would be safer, but for now, it does not.

That being said, sometimes you _do_ want to make it easy to override a parent's "build" method for an attribute. For the first version of Corinna, a common approach would be this:

```perl
has $cache;

method _build_cache () { Some::Cache->new }

ADJUST {
    $cache = $self->_build_cache;
}
```

With this approach, any builders you want overridden are called explicitly in the `ADJUST` phaser (called after construction, but before the object is returned). A subclass can easily override `_build_cache`.

However, _don't_ do this by default. Do it on a case-by-case basis where you have no choice in the matter. It's much safer that way. The common Moo/se `builder` idiom is sometimes useful, but we should use it only when needed, not just because it's easy.

Note that this is one of the many features we may revisit after the MVP.

## Class Attributes

Class data is shared across all instances of a class. If it's changed, it's changed for all instances of a class. As such, it's "global" to that class. For this reason, its use is generally discouraged. However, if you need it ...

Moose:

```perl
package My::Class;
 
use Moose;
use MooseX::ClassAttribute;
 
class_has 'Cache' => (
    is      => 'rw',
    isa     => 'HashRef',
    default => sub { My::Cache->new },
); 
```

For Corinna, use the `:common` modifier:

```perl
class My::Class {
    field $cache :common { My::Cache->new };
}
```

# Object Construction

## Arguments

## `BUILD`

## `BUILDARGS`

## MooseX::StrictConstructor

# Methods

# Inheritance

# Roles
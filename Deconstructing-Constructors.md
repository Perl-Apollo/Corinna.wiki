To understand the issue with constructors, let's take a look at (as of this writing) the [Cor attributes](https://gist.github.com/Ovid/0c0e69ea66df7d9709aab9dcd7d72271) for handling constructor data.

* `:required` (must be passed in the constructor)
* `:optional` (may be passed in the constructor)
* `:private` (must not be passed in the constructor)

These attributes are all attached to _slots_ (instance data), which are declared with `has`. For example:

```perl
has $name :required :isa(NonEmptyStr);
```

This illustrates our first problem.

**You cannot declare constructor arguments unless they have a corresponding slot.**

The next problem is the use of three attributes. I have worked very hard to ensure that they're composable, but the constructor attributes are not. You cannot write `has $foo :required :optional;`. We would have to check for that and throw an error if we see it. That's our next problem:

**Constructor attributes are not composable.**

However, I am trying to make it hard for developers to write invalid OO code for the attributes, so many collapse them in a single attribute?

* `:new(required)`
* `:new(optional)`
* `:new(private)`

Well, that sort of works, but it's _clumsy_ and it's papering over the real problem: we're coupling instance data declaration because Perl's current semantics doesn't give us decent ways of handling object construction. Let's look at an example in Moose and see how other languages handle this.

```perl
package Box {
    use Moose;
    has [qw/height width depth/] => (
      is       => 'ro',
      isa      => 'Num',
      required => 1,
    );

    sub volume ($self) {
        return $self->height * $self->width * $self->depth;
    }
}
```


So far, so good. But what if the box is a cube? We could write this:

```perl
my $box = Box->new( height => 7, width => 7, depth => 7 );
```

But that's just duplicating information for a special case, so maybe we want a nicer constructor that allows this?

```perl
my $box = Box->new(7);  # cube, 7 units each side
say $box->volume;       # 343 cubic units
```

One way of doing that is using the `BUILDARGS` method:

```perl
around 'BUILDARGS' => sub ($orig, $class, @args) {
    if ( 1 == @args ) {
        my $num = $args[0];
        @args = ( height => $num, width => $num, depth => $num );
    }
    $class->$orig(@args);
};

my $box = Box->new(7);  # cube, 7 units each side
say $box->volume;       # 343
```

That's ugly as sin, but it almost works. Did you see the bug?

In Moose, you can pass a list to the constructor, or a hashref. This is legal:

```perl
my $box = Box->new(
    {
        height => 3,
        width  => 2,
        depth  => 3.5,
    }
);

# Attribute (depth) does not pass the type constraint because: Validation failed for 'Num' with value { depth: 3.5, height: 3, width: 2 }
```

Well, shoot. Our `BUILDARGS` should probably look closer to this:

```perl
around 'BUILDARGS' => sub ($orig, $class, @args) {
    if ( 1 == @args && !ref $args[0] ) {  # see the ref check
        my $num = $args[0];
        @args = ( height => $num, width => $num, depth => $num );
    }
    $class->$orig(@args);
};
```

That's not perfect, but it works. However, every time we require developers to remember all of these special cases, it becomes Yet Another SOB (source of bugs). In fact, whenever I write a `BUILDARGS` method, I just include a line of voodoo line noise:

```perl
around 'BUILDARGS' => sub ( $orig, $class, @args ) {
    # let's just cross our fingers
    my %args = 1 == @args ? $args[0]->%* : @args;

    # munge %args here

    $class->$orig(%args);
};
```

So how does Java handle this? Constructor overloading. They can provide _multiple_ constructor and the correct one will be called depending on the number and types of arguments.


```java
class Box {
    double width, height, depth;

    Box(double w, double h, double d) {
        width = w; height = h; depth = d;
    }

    Box(double len) {
        width = height = depth = len;
    }

    double volume() {
        return width * height * depth;
    }
}
```

Java, notoriously verbose, is much easier to read than Perl. But that brings us to our next problem with constructors:

**We don't have first-class constructors in Perl**

Internally, we `bless` a reference and Moo/se uses `BUILDARGS` hacks to fake multiple constructors. Or, as I sometimes mention to people, just skip the mess and have a new constructor:

```perl
sub new_box ( $class, $num ) {
    $class->new( height => $num, width => $num, depth => $num );
}

my $box = Box->new_box(7);
say $box->volume;       # 343
```

I don't have a solution for the constructor issues in Cor. Suggestions welcome.
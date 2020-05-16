# The Cookbook

This is a short list of examples of writing Cor modules to help developers
transition. We will be using Moose syntax for comparison because writing these
examples in core Perl and maintaining the same functionality would be too
tedious.

We generally won't show using the classes because that's unchanged (except that Cor expects a list, not a hashref).

Note that the `isa($type)` syntax is still up for debate.

# Point Object and Subclassing

[Source and discussion](https://metacpan.org/pod/distribution/Moose/lib/Moose/Cookbook/Basics/Point_AttributesAndSubclassing.pod).

## Moose

```perl
package Point;
use Moose;
 
has 'x' => (isa => 'Int', is => 'rw', required => 1);
has 'y' => (isa => 'Int', is => 'rw', required => 1);
 
sub clear {
    my $self = shift;
    $self->x(0);
    $self->y(0);
}
 
package Point3D;
use Moose;
 
extends 'Point';
 
has 'z' => (isa => 'Int', is => 'rw', required => 1);
 
after 'clear' => sub {
    my $self = shift;
    $self->z(0);
};
```

## Cor

```perl
class Point {
    has ( $x, $y ) :reader :writer :new :isa(Int);

    method clear () {
        ( $x, $y ) = ( 0, 0 );
    }
}

class Point3D isa Point {
    has $z :reader :writer :new :isa(Int);

    method clear () {
        $self->next::method;
        $z = 0;
    }
}
```

# Binary Tree

[Source and discussion](https://metacpan.org/pod/distribution/Moose/lib/Moose/Cookbook/Basics/BinaryTree_AttributeFeatures.pod).

## Moose

```perl
package BinaryTree;
use Moose;
 
has 'node' => ( is => 'rw', isa => 'Any' );
 
has 'parent' => (
    is        => 'rw',
    isa       => 'BinaryTree',
    predicate => 'has_parent',
    weak_ref  => 1,
);
 
has 'left' => (
    is        => 'rw',
    isa       => 'BinaryTree',
    predicate => 'has_left',
    lazy      => 1,
    default   => sub { BinaryTree->new( parent => $_[0] ) },
    trigger   => \&_set_parent_for_child
);
 
has 'right' => (
    is        => 'rw',
    isa       => 'BinaryTree',
    predicate => 'has_right',
    lazy      => 1,
    default   => sub { BinaryTree->new( parent => $_[0] ) },
    trigger   => \&_set_parent_for_child
);
 
sub _set_parent_for_child {
    my ( $self, $child ) = @_;
 
    confess "You cannot insert a tree which already has a parent"
        if $child->has_parent;
 
    $child->parent($self);
}
```

## Cor

This needs some work and I'm stopping on it for now. [There's an open question about readers/writers](https://github.com/Ovid/Cor/wiki/Questions#2-readers-with-custom-writers).

```perl
class BinaryTree {
    has $node :reader :writer;
 
    has $parent           :reader :writer :predicate :weak :isa('BinaryTree');    
    has ( $left, $right ) :reader :writer :predicate :weak :isa('BinaryTree')
                          :builder :new(optional);
    
    method _build_left ($child) {
        $left = $child
        $self->_set_parent_for_child($left);
    }
    method _build_right ($child) {
        $self->_set_child($child);
    }

    method _set_child($child) {
        $self = BinaryTree->new( parent => $self );
        $self->_set_parent_for_child($self);
    
        confess "You cannot insert a tree which already has a parent"
            if $child->has_parent;
    
        $child->parent($self);
    }
```
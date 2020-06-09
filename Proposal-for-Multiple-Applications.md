# Proposal: Multiple Role Application

In the Grace programming language, you can re-apply roles. Here’s an example:

```grace
method counterTrait {
    // this method is a trait — it returns a fresh object that has two methods, but no fields
    // That object does have state, though — the captured value of counter. 
    var counter:Number := 0
    object {
        method inc { counter := counter + 1 }
        method value { counter }
    }
}

class twoCounters {
    // this class uses the counterTrait twice — but aliases and excludes 
    // both methods to avoid a trait conflict.
    use counterTrait 
        alias inc1 = inc
        alias value1 = value
        exclude inc
        exclude value
    use counterTrait 
        alias inc2 = inc
        alias value2 = value
        exclude inc
        exclude value
    method incFirst { inc1 }
    method incSecond { inc2 }
    method showBoth { "counter1 = {value1}; counter2 = {value2}" }
}

// try it out
def c = twoCounters
c.incFirst
c.incFirst
c.incSecond
print(c.showBoth)
```

The output is `counter1 = 2; counter2 = 11, as you would expect.  Each trait
has its own hidden state.

In Cor, we could do the same thing:

```perl
role counterRole {
    has $counter :reader :isa(NonNegativeInt) = 0;
    method inc () { $counter += 1 }
}

class twoCounters does CounterRole [inc => inc1, counter => value1 ],
                  does CounterRole [inc => inc2, counter => value2 ]
{
    method incFirst  () { $self->inc1 }
    method incSecond () { $self->inc2 }
    method to_string () { sprintf "counter1 = %i; counter2 = %i", $self->value1, $self->value2 }
}

// try it out
my $c = twoCounters->new;
$c->incFirst;
$c->incFirst;
$c->incSecond;
print $c;
```

Each subsequent application of a role would introduce a new lexical scope over the
slots bound to that scope, keeping them separate.

This is interesting because we have greater reusability. Have a role which
provides a cache and your class needs two caches? To reuse the role, you’d
have to create “stub” class just to consume the second instance of that role.
This proliferation of classes just to work around language limitations defeats
the purpose of roles.

However, the semantics are new and not everyone on the #cor IRC channel was
convinced. I would love to hear more feedback on pros and cons.

One con is a huge semantic difference: the class above would no longer be
required to implement the role’s `inc` and `counter` methods. I’m unsure if
that’s really an issue, but it’s worth keeping in mind.

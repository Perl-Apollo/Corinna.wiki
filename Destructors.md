[Click here to provide feedback](https://github.com/Ovid/Cor/issues/7).

(Hat tip to Damian for prompting me on this. I had been meaning to get around to it, but he was kind enough to provide me with the background. Heck, I could have just cut-n-pasted his email)

Just as we have [constructors](https://github.com/Ovid/Cor/wiki/Constructors), we also need destructors. These are special methods called during object destruction to ensure that everything that needs to be cleaned up/finalized, is cleaned up/finalized.

Core Perl has an issue here:

```perl
#!/usr/bin/env perl
use Less::Boilerplate; # personal version of Modern::Perl

package Parent {
    sub new       { bless {} => shift }
    sub inherited { say "Inherited" }
    sub DESTROY   { say "Parent" }
}

package Child {
    our @ISA = 'Parent';
    sub new     { bless {} => shift }
    sub DESTROY { say "Child" }
}

{
    my $thing = Child->new;
    $thing->inherited;
}

say "Done";
```

Running that prints:

```
Inherited
Child
Done
```

Note that `Parent` is not printed because the parent destructor is not called. Thus, you need to call `$self->next::method` at the end of every `DESTROY`.

Moose has sane object destruction via [DEMOLISH](https://metacpan.org/pod/Moose::Manual::Construction#OBJECT-DESTRUCTION), but Cor ain't Moose. Moose has `BUILD` and `DEMOLISH` for construction/destruction, so Cor should have `CONSTRUCT` and `DESTRUCT` for its object construction/destruction.

Most of the time you won't need to add behavior to the `DESTRUCT` phase, but
if you do:

```perl
DESTRUCT ($destruction) {
    if ($destruction->is_global) {
        ...
    }
    else {
        ...
    }
}
```

The `DESTRUCT` phase receives a `Cor::Destruction` object which currently has
only  one method, `is_global`:

```perl
class Cor::Destruction {
    has $is_global :reader :isa(Bool) :new;
}
```

# Order of Data Destruction

In core Perl, it's often hard to know exactly _when_ data gets destroyed in
object destruction. For Cor, we suggest a deterministic order:

1. Children destroyed before parents
2. Instance data before class data
3. Attributes destroyed in alphabetical order of slot identifier name (local respected)

With the above, we can reason about exactly when and how object destruction
occurs.
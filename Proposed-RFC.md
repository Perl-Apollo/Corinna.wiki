Pursuant to [the new RFC process Perl is experimenting with](https://github.com/Perl/RFCs), we will create an RFC for Corinna.

This is an incomplete WIP that will be worked on as I have time.

---

# Preamble

    Author:  Curtis "Ovid" Poe <curtis.poe@gmail.com>
    Sponsor:
    ID:      OVID
    Status:  Exploratory
    Title:   Corinna—Bring Modern Object-Oriented Programming (OOP) to the Perl core

# Abstract

It's time to bring modern OOP to the Perl core, but we still plant to keep Perl being Perl.

# Motivation

Depending on how you what you call an OOP system, the CPAN appears to have 80+ contenders. It's a bewildering array of buggy, half-implemented systems. Even the best of them have limitations, largely imposed by the Perl language itself. If you've not already done so, I strongly recommend reading [The Lisp Curse](http://winestockwebdesign.com/Essays/Lisp_Curse.html). That explains our mess in spades.

* What problem are we trying to solve?

We're trying to solve the ever-present problems with "what OOP system do I use?" coupled with "Perl looks ancient."

* Why doesn't the existing syntax/functionality cover it?

While we don't propose changing or removing `bless`, it's the "assembly language of OO." It allows you to build powerful things on top of it, but every who does is spending time repeating lots of boilerplate code and rewriting the same bugs over and over.

Of the existing CPAN modules, Moo/se seems to have won, but they have numerous issues, partly due to limitations imposed by the Perl language itself.

# Rationale

* Why does the new syntax/functionality solve the problem described above?

The syntax of Corinna is clear, concise, and makes it easier to write safe code, along with avoiding some of the mistakes inherent in Moo/se.

* Why choose this solution, and reject others?

As we understand it, Moose has already been rejected because it would pull in a large number of modules into the Perl core and P5P does not wish to maintain them.

Moo is faster and smaller, but thanks to how the `meta` method works, it's easy to try metaprogramming and get your Moo class inflated to Moose. Thus, including Moo in the core would force us to either include Moose or to break backwards compatibility.

Further, Moo/se:

> * Uses blessed hashrefs and this doesn't encapsulate/isolate your data
> * The attributes make it hard to _not_ expose them to consumers (including subclasses), making it more difficult to minimize your contract
> * It's natural to write mutable objects in Moo/se, creating reference structures with strange action at a distance
> * Moo/se _encourages_ creating "builders" which allow [subclasses to override parent class data which should be private](https://ovid.github.io/articles/the-problem-with-builder.html)
> * Due to legacy code, we have to allow both hashrefs and key value pairs in constructors, unnecessarily complicating the implementation and breaking poorly-implemented `BUILDARGS`.

There's more which can be said, but the Moo/se have taught us a huge amount about what we would like in OO, but come with considerable baggage. I'm sure we can easily troll through the innumerable alternatives on the CPAN and find similar issues.

# Specification

The specification would be daunting for the RFC. It's largely based on [our MVC description](https://github.com/Ovid/Cor/wiki/Corinna-Overview) and the [Object::Pad](https://metacpan.org/pod/Object::Pad) test suite.

The primary grammar looks like:

```
Corinna     ::= CLASS | ROLE
CLASS       ::= DESCRIPTOR? 'class' NAMESPACE
                DECLARATION BLOCK
DESCRIPTOR  ::= 'abstract'
ROLE        ::= 'role' NAMESPACE
                DECLARATION BLOCK
NAMESPACE   ::= IDENTIFIER { '::' IDENTIFIER } VERSION? 
DECLARATION ::= { PARENTS | ROLES } | { ROLES | PARENTS }
PARENTS     ::= 'isa' NAMESPACE  { ',' NAMESPACE }
ROLES       ::= 'does' NAMESPACE { ',' NAMESPACE }
IDENTIFIER  ::= [:alpha:] {[:alnum:]}
VERSION     ::= 'v' DIGIT {DIGIT} '.' DIGIT {DIGIT} '.' DIGIT {DIGIT}
DIGIT       ::= [0-9]
BLOCK       ::= # Perl +/- Extras
```

The method grammar (skipping some bits to avoid defining a grammar for Perl):

```
METHOD     ::= MODIFIERS 'method' SIGNATURE '{' (perl code) '}'
SIGNATURE  ::= METHODNAME '(' current sub argument structure + extra work from Dave Mitchell ')'
METHODNAME ::= [a-zA-Z_]\w*
MODIFIERS  ::= MODIFIER { MODIFIER }
MODIFIER   ::= 'has' | 'private' | 'overrides' | 'abstract' | 'common'
```

# Backwards Compatibility

Currently, Corinna's syntax is generally backwards-compatible because the code does not parse on older Perls that `use strict`;

```
$ perl -Mstrict -Mwarnings -E 'class Foo { has $x; }'
Global symbol "$x" requires explicit package name (did you forget to declare "my $x"?) at -e line 1.
syntax error at -e line 1, near "; }"
Execution of -e aborted due to compilation errors.
```

Various incantations all cause the same failures. If `strict` is not used, you will get runtime failures with strange error messages due to indirect object syntax:

```
$ perl -e 'class Foo { has $x }'
Can't call method "has" on an undefined value at -e line 1.
```

If you use `strict` but you have an empty class or role body, you will also get errors about indirect object syntax because Perl will think the block delimiters, `{ ... }` are a hashref and not a block.

* [`B::Deparse`](https://metacpan.org/pod/B::Deparse)
* [`Devel::Cover`](https://metacpan.org/pod/Devel::Cover)
* [`Devel::NYTProf`](https://metacpan.org/pod/Devel::NYTProf)
* [`PPI`](https://metacpan.org/pod/PPI) (hence [`Perl::Critic`](https://metacpan.org/pod/Perl::Critic) etc)

Also, is it possible to emulate this for earlier Perl versions (or at least, a useful and correct subset), even if slow? And if **not**, what sort of API or functionality is missing that if added would make similar future "polyfill"s possible?

# Security Implications

CVEs are not fun. Try to foresee problems.

# Examples

PEPs have this as "How to Teach This". That's a valid goal, but there are different audiences (from newcomers, to experienced Perl programmers unfamiliar with your plan).

Most of us are not experienced teachers, but many folks reading your RFC are experienced programmers. So probably the best way to demonstrate the benefits of your proposal is to take some existing code in the core or on CPAN (and not your own code) and show how using your new feature can improve it (easier to read, less buggy, etc)

# Prototype Implementation

Is there something that shows the idea is feasible, and lets other people
play with it? Such as

* A module on CPAN
* A source filter
* Hack the core C code - fails tests, but lets folks play

# Rejected Ideas

Why this solution/this syntax was better than the obvious alternatives.

We've seen before that there will be **F**requently **A**sked **Q**uestions.
eg *Why not have different behaviour in void context?*

Likely the answer is in the previous discussion **somewhere**, but most people won't stop to read all the comments. It needs to be easy to find, and updated as it becomes clear which questions are common.

Hence it **needs** to be in the RFC itself. Without this, the RFC process as a whole won't scale.

# Open Issues

Use this to summarise any points that are still to be resolved.

# Copyright

Copyright (C) 2038, A.U. Thor.

This document and code and documentation within it may be used, redistributed and/or modified under the same terms as Perl itself.

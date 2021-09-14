[Please see the main page of the repo for the actual
RFC](https://github.com/Ovid/Cor). As it states there:

> Anything in the Wiki should be considered "rough drafts."

# Motto

"Good enough" is not good enough.

# README

Please read the [README](https://github.com/Ovid/Cor/blob/master/README.md) to
understand the overall approach here.

# Corinna

Corinna, previously called “Cor” is an attempt to bring effective OO to the Perl core and _leapfrog_ the capabilities of many
OO languages today.

It is important to note that Corinna must not simply be better than Perl's current OO.
That's an absolute mistake to think that way. Corinna must be better than what you can get
in Python 3, Ruby, Swift, and so on. It must be _the_ OO language that people want
to work with.

Read [The Lisp Curse](http://winestockwebdesign.com/Essays/Lisp_Curse.html) to get a sense of why this is so important.

# Overview

The "canonical" description of Corinna is at [Corinna Overview](https://github.com/Ovid/Cor/wiki/Corinna-Overview). This page should be the "go to" page for all descriptions of Corinna behavior. If other pages disagree (they do!), please create an issue. The overview is part of an attempt to move from specifying Corinna to getting her into the Perl core.

# The Proposal

* [Rationale](https://github.com/Ovid/Cor/wiki/Rationale)
* [Grammar](https://github.com/Ovid/Cor/wiki/Cor-Grammar)
* [Classes](https://github.com/Ovid/Cor/wiki/Classes)
* [Attributes](https://github.com/Ovid/Cor/wiki/Slot-Attributes)
* [Constructors](https://github.com/Ovid/Cor/wiki/Constructors)
* [Destructors](https://github.com/Ovid/Cor/wiki/Destructors)
* [Methods](https://github.com/Ovid/Cor/wiki/Methods)
* [UNIVERSAL::Corinna base class](https://github.com/Ovid/Cor/wiki/UNIVERSAL::Corinna)
* [Class Data and Methods](https://github.com/Ovid/Cor/wiki/Class-Data-and-Methods)
* [Roles (WIP)](https://github.com/Ovid/Cor/wiki/Roles)
* [Cookbook (WIP)](https://github.com/Ovid/Cor/wiki/Cookbook)
* [Open Questions](https://github.com/Ovid/Cor/wiki/Questions)
* [Things we're not implementing right now](https://github.com/Ovid/Cor/wiki/Cor-v2)

If you're curious, [the original proposal is here](https://gist.github.com/Ovid/68b33259cb81c01f9a51612c7a294ede). We've come a long way since then.

# Miscellaneous

* [Video of first presentation](https://www.video.uni-erlangen.de/clip/id/12886)
* [Original discussion here](https://gist.github.com/Ovid/68b33259cb81c01f9a51612c7a294ede).

# IRC

Catch us on irc.perl.org, #cor.

# Authors

Corinna is the product of Ovid's deranged mind, but he largely stole a bunch of ideas from Stevan Little, who's [working on a prototype](https://github.com/stevan/Cor). Sawyer X asked great questions and gave a few good ideas to make it even better. If this goes into the core, Sawyer is the person who will likely guide that effort.

Damian Conway has worked to pervert the process.

Also, Paul Evans is also playing with some of these ideas. See [Object::Pad](https://metacpan.org/pod/Object::Pad).
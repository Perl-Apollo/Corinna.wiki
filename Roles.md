[Click here to provide feedback](https://github.com/Ovid/Cor/issues/9).

# History

Roles, originally called "traits", worked their way into Perl via Smalltalk. In particular, the paper [Traits: Composable Units of Behavior](http://scg.unibe.ch/archive/papers/Scha02bTraits.pdf) was widely circulate and cited. It's very easy to read and explains the problem very clearly. Unfortunately, it made some silent assumptions about the audience that were not clearly explained (this is from my direct correspondence with the authors).

So I _strongly_ recommend a follow-up paper of theirs, [Traits: The Formal Model](http://scg.unibe.ch/archive/papers/Scha02cTraitsModel.pdf). I'll refer the specifics of roles to this paper (and the "Composable" paper) and just list a summary here.

# Writing a Role

While you should consult [the grammar](https://github.com/Ovid/Cor/wiki/Cor-Grammar), writing a role looks like this:

```perl
role DoesSomething v0.1 does Something::Else, Some::Other::Thing {
    has ...
    has ...

    method foo ...
    method bar ...
}
```

And in your class:

```perl
class MyClass does DoesSomething {
}
```

And now `MyClass` will have the `foo` and `bar` methods _flattened_ into it, just as if they were written into the class.

# Behaviors

1. When consumed, a role flattens all _methods_ (not subs) into the consumer
2. Slots are not flattened into the consumer
3. Methods created by slot attributes (e.g., `:reader`) are flattened into the consumer
4. Composing multiple roles is commutative (`(A + B) = (B + A)`)
5. Composing multiple roles is associative (`(A + B) + C = A + (B + C)`)
6. Barring aliasing or exclusion, any methods with duplicate names will generate an exception
7. If you class provides a method with the same name as one of the role methods, an exception will be generated unless you alias or exclude the role method

The commutative and associative properties are extremely important and sometimes overlooked. They help to avoid one of the key issues with inheritance; specifically, that order matters. Rather than get distracted by this, I'll write up a separate page if it's controversial.

The last point, however, is a bit controversial. The intent is to ensure that "big systems" are safe to manage. For example, if you're working on a million line codebase, it's easy enough for a new developer to add a `auth` method to a class, not realizing they just silently overrode the `Role::Security` role's `auth` method. And hey, you have 32% code coverage, so your tests don't catch it either and it gets rolled (role(d)?) into production and everything blows up.

Or you can program in Cor, silently override that `auth` method and the code won't even compile (or maybe it will just warn).

**Note**: The reason for this difference is that, in the "Composable" paper, there was clear, explicit discussion of classes overriding role methods automatically. However, the authors were working with a specially modified Smalltalk browser that highlighted if a class method was overriding a role method. Thus, there was no silent change of behavior. In correspondence with the authors, they stated that if your language doesn't provide the tooling support to alert the developer of this case, they felt roles would be unusable if they _silently_ allowed their behavior to be overridden.

# Method Modifiers

It is not yet clear if Cor will provide method modifiers. However, if it does, Stevan and I are in agreement that they won't be allowed for role methods. This is because they break commutative and associative contracts.

For example, if a method returns a number and has two modifiers applied to it. One modifier adds a percentage and another adds a fixed amount. The final result depends on the order in which those modifiers get applied.

# Aliasing and Excluding

TBD. Maybe we don't allow this in the first version?
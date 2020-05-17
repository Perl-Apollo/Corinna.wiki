[Click here to provide feedback](https://github.com/Ovid/Cor/issues/4).

# Slots

Instance data for classes are in "slots." Slots are declare by: `has $var;`.

**Note** Other types such as `has @var` or `has %var` might come later. They're not in this proposal because it's unclear what `has @var :reader :writer;` means. Does it accept and return lists? It's also required in the constructor in that version. Does it then require an array reference? Due to the flattening nature of some variables in Perl, I'd rather punt on this for the time being.

The variable _is_ the slot and only the slot. The `has` keyword does _not_ create any readers, writers, have anything to with the constructors, and so on. It _only_ declares the slot. It's the attributes which handle everything else.

`has $x;` is a private slot. Absent other attributes modifying it, it is:

* Read-write (internally)
* Forbidden in the constructor
* Has no public reader or writer

`has $x = $value;` supplies a lazy, default value. See also `:builder` below.

# Attributes

Attributes are for object construction and data modification, and helpers ("nice to haves" which make working with objects more pleasant).

## Object Construction

Slots are defined via `has $varname;`. This does _nothing_ outside of declaring the slot. Nothing at all. Instead, if we wish to specify arguments for the constructor, we use the `:new(...)` syntax. Here are the options:

| Attribute | Meaning |
|---|---|
| `:new(required)` | Must be passed to the constructor |
| `:new(optional)` | May be passed to the constructor |
| `:new(forbidden)` | Must not be passed to the constructor |
| `:new` | Same as `:new(required)` |

Absent a `:new(...)` attribute, the attribute must not be passed to the constructor.

## Helpers

| Attribute | Meaning | Notes |
|---|---|---|
| `:reader`, `:reader($name)` | Creates a read-only public method for the data | N/A |
| `:writer`, `:writer($name)` | Creates a public method for modifying the data | This is frequently a code smell |
| `:predicate`, `:predicate($name)` | Creates a `has_$name` boolean predicate | What's the difference between uninitialized and `undef`? |
| `:handles(@list\|%kv_pairs)` | Delegates the methods to the object in this slot | Requires an object! |

Note that writer should probably create something like `set_$name` to avoid overloading the meaning of the method name, and would likely return the invocant. Setting `:reader($name)` and `:writer($name)` to the same `$name` would be an error. This is in part because Cor would need to special case that and have to write more complicated internal code.

See [Custom Writers](https://github.com/Ovid/Cor/wiki/Cookbook#attributes-custom-writers) for more explanation.

## Data Modification

(Arguably, the `:writer` attribute could go here)

| Attribute | Meaning | Notes |
|---|---|---|
| `:builder`, `:builder($name)` | Creates a lazy builder for the slot. | Conflicts: `:new(required)` |
| `:weak` | Weakens the variable in the slot | N/A |
| `:clearer` | Clears the slots. Sets it to `undef` if no default value | Makes no sense without `:reader`? |
| `:immediate` | Slot value is not lazy | Required `:builder` or `= $default` |

# Valid Combinations

The above seems to simplify this work quite a bit. Assuming `:writer` to be a code smell, the following are "valid" combinations that are likely to be seen.

| Declaration | Constructor | Attribute |
|---|---|---|
| has $x ; | No | No |
| has $x :reader; | No | Yes |
| has $x :new(required); | Yes | No |
| has $x :new(optional); | Optional | No |
| has $x :new(forbidden); | No | No |
| has $x :reader :clearer; | No | Yes |
| has $x :reader :new(required); | Yes | Yes |
| has $x :reader :new(optional); | Optional | Yes |
| has $x :reader :new(forbidden); | No | Yes |
| has $x :builder :new(optional); | Optional | No |
| has $x :builder :new(forbidden); | No | No |
| has $x :new(optional) = $default; | Optional | No |
| has $x :new(forbidden) = $default; | No | No |
| has $x :reader :new(required) :clearer; | Yes | Yes |
| has $x :reader :new(optional) :clearer; | Optional | Yes |
| has $x :reader :builder :new(optional); | Optional | Yes |
| has $x :reader :new(forbidden) :clearer; | No | Yes |
| has $x :reader :builder :new(forbidden); | No | Yes |
| has $x :reader :new(optional) = $default; | Optional | Yes |
| has $x :reader :new(forbidden) = $default; | No | Yes |
| has $x :builder :new(optional) :immediate; | Optional | No |
| has $x :builder :new(forbidden) :immediate; | No | No |
| has $x :new(optional) :immediate = $default; | Optional | No |
| has $x :new(forbidden) :immediate = $default; | No | No |
| has $x :reader :builder :new(optional) :clearer; | Optional | Yes |
| has $x :reader :builder :new(forbidden) :clearer; | No | Yes |
| has $x :reader :builder :new(optional) :immediate; | Optional | Yes |
| has $x :reader :new(optional) :clearer = $default; | Optional | Yes |
| has $x :reader :builder :new(forbidden) :immediate; | No | Yes |
| has $x :reader :new(forbidden) :clearer = $default; | No | Yes |
| has $x :reader :new(optional) :immediate = $default; | Optional | Yes |
| has $x :reader :new(forbidden) :immediate = $default; | No | Yes |
| has $x :reader :builder :new(optional) :immediate :clearer; | Optional | Yes |
| has $x :reader :builder :new(forbidden) :immediate :clearer; | No | Yes |
| has $x :reader :new(optional) :immediate :clearer = $default; | Optional | Yes |
| has $x :reader :new(forbidden) :immediate :clearer = $default; | No | Yes |

# Illegal:

We're working hard to ensure that you _can't_ create an illegal set of attributes for a slot, but we still have a few).

* `:builder` and `= $default`
* `:builder` or `= $default` with `:new(required)`
* `:immediate` without `:builder` or `= $default`
* `:clearer` without `:reader` (do we really care about this?)

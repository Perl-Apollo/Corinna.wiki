# TRIAL GRAMMAR

Below is a minimal and almost certainly incorrect grammar as a starting point for discussion.

    (*
        cheating by allowing regexes and character classes
    *)

    Cor         ::= CLASS | ROLE
    CLASS       ::=  DESCRIPTOR? 'class' NAMESPACE VERSION? DECLARATION BLOCK?
    DESCRIPTOR  ::= 'abstract'
    ROLE        ::= ‘role’ NAMESPACE VERSION? DECLARATION BLOCK?
    NAMESPACE   ::= IDENTIFIER { '::' IDENTIFIER } VERSION?
    DECLARATION ::= { PARENTS | ROLES } | { ROLES | PARENTS }
    PARENTS     ::= 'isa' NAMESPACE  { ',' NAMESPACE }
    ROLES       ::= 'does' NAMESPACE { ',' NAMESPACE }
    IDENTIFIER  ::= [:alpha:] {[:alnum:]}
    VERSION     ::= 'v' DIGIT '.' DIGIT {DIGIT}
    DIGIT       ::= [0-9]
    BLOCK       ::= # Work in progress. Described below
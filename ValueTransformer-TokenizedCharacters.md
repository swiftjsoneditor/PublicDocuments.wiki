# Tokenized Characters Value Transformer

Tokenized Character transformer creates random string using tokenized random values. 

#### Example

**([^#(0)][#][#])-[#][#][#]-[#][#][#][#]** will produce random sequence as (298)-543-2345 as some random phone number.

Tokenized characters use a basic token in form of **[some token value]** that will produce 1 single random character.

## Token

Token represents basic single random character evaluation and has basic form **[something goes here]**

## Token, Negate Token & Pool

[token_type] - Basic token

[^token_type(exclude characters)] - Negate token excluding characters

[{characters in pool to use}] - Pool, only defined characters

## Token Types

| Sign | Description|
| --- | --- |
| **[#]** |  Any random number.|

**[^#(07)]** - Any random number excluding 0 and 7.
**[a]** - Any random lowercase letter.
**[^a(abc)]** - Any random lowercase letter excluding a,b,c.
**[A]** - Any random uppercase letter.
**[^A(abc)]** - Any uppercase letter excluding a,b,c.
**[*]** - Any random symbol.
**[^*(%&)] - Any random symbol excluding %,&.
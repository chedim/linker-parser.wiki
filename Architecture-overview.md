# Main parsing loop
Parsing performed in a loop by `TokenGrammar` class. The following operations may be performed during each loop:
- Buffer population
- Character consumption
- Token advancement
- End of input handling

## Buffer population
The parser tries to keep _at least_ two unconsumed characters in its buffer. Exceptions to this rule occur either upon source exhaustion or when a failed token returns consumed characters to the buffer.

## Character consumption
After ensuring that parser buffer contains at least 2 characters (may be less if parser approaches the end of input), parser verifies that current `PartialToken` implements `ConsumingToken` interface. If it doesn't, then character consumption is skipped and parser proceeds to token advancement. Otherwise, parser invokes `ConsumingToken::consume` method with two parameters: 
- the character to consume (character at position 0 of the buffer)
- a boolean flag that indicates if this character is the last character of parser's input

At this point `PartialToken::advance` may either consume the character and return empty `Optional<StringBuilder>`, or it may refuse to consume the character and return a non-empty `Optional<StringBuilder>` (contents of which will be pushed back to the buffer), which would also signal the main loop to proseed to token advancement.

If the character was consumed successfully, then parsing loop skips all the following operations for the current iteration and advances to the next iteration.

Internally, `ConsumingToken` instances usually handle `consume` calls by accumulating consumed characters in a buffer and then passing the buffer to pre-configured `TokenMatcher` instance that tests the buffer against token's pattern (usually defined either as value of `private static final` field or with `@CapturePattern` field annotation) and returns `TokenTestResult` structure that can contain matched token, its length (which _may be bigger than the length of returned matched token_), and a `TestResult` value which can be one of:
* `TestResult.MATCH` - indicates a full token match upon which `ConsumingToken` can consider itself populated, should stop consuming any more characters and return any characters that did not match the token.
* `TestResult.MATCH_CONTINUE` - indicates a partial token match which usually causes `ConsumingToken` to continue consuming characters from parser. The token, however, may treat this result as `TestResult.MATCH`, especially when parser indicated that currently consumed character is the last character in parser input.
* `TestResult.CONTINUE` - indicates a possible token match which usually causes `ConsumingToken` to continue consuming characters from parser. The token, however, may treat this result as `TestResult.FAIL`, especially when parser indicated that current character is the last one.
* `TestResult.FAIL` - indicates that this token does not match consumed input and should be discarded. This usually causes `ConsumingToken` to trigger traceback operation by calling `PartialToken::pushback` on its parent.

*Note: refusal to consume characters at this stage indicates only that current token is done consuming characters and may mean both token failure and success.*

## Token advancement
After current token refuses to consume next character, `TokenGrammar` attempts to advance to the next available token by calling `PartialToken::advance` on the current token. This method must return the next token to test or null (if invoked on root token of the AST). In some cases current token may advance to a `FailedToken`, which can be used to return characters to parser buffer when it is not possible to do during character consumption. `TokenGrammar` will invoke `FailedToken::getToken` and expect it to return a `String` that will be returned to the buffer. After doing so, parser will try to repeat token advancement operation using returned `FailedToken` as its current token -- this ensures that `FailedToken` objects are never used outside of token advancement operations.

## End of input handling
In an ideal parsing operation, the last character of parser input should be consumed by the root token of AST for that input. After that root token usually signals the parser to stop processing by advancing it to `null` token. However, in some cases, parser may either hit end of input before it receives the `null` token, or it may have some unparsed characters in the buffer when such token is received. The first case is _always_ treated as error and will result in `ParserError` exception thrown. The second case is more complicated as it may happen when parser followed wrong alternative while populating the AST. To ensure that this is not the case, `TokenGrammar` tries to perform several operations on the current token:

* Forced token rotation -- may be used in case of mathematical equations.
* Forced token traceback -- some tokens in the AST may still has alternative routes available. The parser will trace the AST back using right-handed DFS algorithm until it finds the first token with available alternatives (`PartialToken::alternativesLeft` > 0) and restart parsing with its next alternative.

Only after failing to either rotate current token or trace AST back to an alternative a `ParserError` exception will be thrown.

# Pushback, Pullback, and Rotation operations
Besides `PartialToken::advance` and `PartialToken::consume` callbacks, each `PartialToken` supports four different operations that can be performed on that token:

- Pushback operation is performed on parent token by its child token when the latter fails and triggers parent token to pullback all its child tokens up to a token with available alternatives, after which the next `PartialToken::advance` operation on parent should advance the parser to that alternative. Pushback operation is usually performed inside of `PartialToken::consume` operation and `PartialToken::pushback` may return a non-empty `Optional<StringBuilder>` contents of which should be prepended by failed child to its return for `PartialToken::consume`.
- Pullback operation is performed by parent tokens on its children. This operation notifies a child about parent token failure and that the child must return to the parent all its consumed characters as `Optional<StringBuilder>`. An exception from this rule can be made by the child that triggered this pullback operation by invoking `PartialToken::pushback` on its parent -- the failed child has an option of returning its characters as part of its `PartialToken::advance` return.
- Rotation operation is performed either in main parsing loop on the root AST token, or by rotatable tokens on themselves, usually as one of the measures to avoid failing the token.
- Unrotation operation can be performed by rotatable tokens on themselves to propagate compatible tokens with bigger priority down the AST (closer to the root node).

Both rotation operations will have their own wiki pages with more detailed information about them.

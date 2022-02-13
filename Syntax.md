Test case body can be defined as so:
`#[test_case(inputs (=> modifiers output_matcher)? (comment)?)]`

# Inputs
Only mandatory part of `test_case` macro. Number of inputs must match number of tested function arguments and be greater than 0:
```rust
#[test_case(1 ; "valid")]
#[test_case(0, 3 ; "invalid")]
#[test_case(; "also invalid)]
fn is_odd(i: i32) {
    assert_eq!(i % 2, 1);
}
``` 
Type of input is determined by argument of tested function located at the same position. It has to be implicitly castable.

A `test_case` with only inputs is called *simple*.
*Simple* test cases allow tested function to return results similar to `#[test]` macro, eg.:
```rust
#[test_case("input")]
fn is_5_chars_long(s: &str) -> Result<(), Box<dyn Error>> {
    if s.len() == 5 {
        Ok(())
    } else {
        Err("Isn't 5 characters long".to_string().into())
    }
}
```

# Output
Test case provides simple validation mechanism that lets users skip writting manual assertions within test body. Test cases that have output part present are called *complex*.
*Complex* test case syntax looks as follows: `=> modifiers output_matcher`.
Turbofish operator (`=>`) is mandatory.

## Modifiers
Modifiers allow changing test case behavior.

### Inconclusive/Ignore
Inconclusive modifier indicates that test case should be skipped. It's equivalent to using `#[ignore]` attribute on normal `#[test]`. Both `ignore` and `inconclusive` keywords can be used to indicate this behavior. Example usage:

```rust
#[test_case(9 => ignore 3)]
#[test_case(4 => inconclusive 2)]
fn sqrt(number: u64) -> u64 {
    todo!() // Don't run tests until code gets implemented
}
```

> Note that there's currently no way of using `ignore` with *simple* test cases. If it needs to be paired with `-> Result<(), _>` we suggest using `=> ignore matches Ok(())`. More on `matches` later.

## Output matcher
There's number of syntaxes that can be used for return value validation.

### Equality comparison
Simpliest of the bunch. It uses `assert_eq!()` under the hood to compare value returned by function with expected value. Eg.:

```rust
#[test_case(2 => true)]
#[test_case(3 => true)]
#[test_case(0 => ignore true)]
fn is_natural(number: i32) -> bool {
    number >= 0
}
```

### Match comparison



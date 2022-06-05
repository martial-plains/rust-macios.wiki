To set up a language recognizer, create an instance of `NLLanguageRecognizer`. Call its `processString` method with the text you want to perform language identification for.

```rust
// Create a language recognizer.
let mut recognizer = NLLanguageRecognizer::new();
recognizer.process_str("Hello, world! Hejdå världen!");
```

To get the dominant language of the processed string use the `dominant_lang` function like this:

```rust
println!("{}", recognizer.dominant_lang());
```

To get language predictions for the processed text use the `lang_hypotheses_with_max` with the number of language predictions you'd like to identify

```rust
// Generate up to 4 language hypotheses.
let hypotheses = recognizer.lang_hypotheses_with_max(4);
println!("{}", hypotheses);
```

If you have to text that are completely different and you would like to process it differently from the former use the `reset` function. This will set the state of the language recognizer to the default which would remove any language constraints that were set and all other options to default. This will also remove all processed text.

```rust
// Reset the recognizer to its initial state.
recognizer.reset();
recognizer.process_str("Det här är ett annat språk.")
```
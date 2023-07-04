## Validate Input is Set Using `with`

For example, if your policy looks like this:

```rego
example {
	input.name != ""
	input.age > 18
}
```

Make sure that the test supplies input like this using `with`:

```rego
test_example {
	result := example with input as {
		"name": "Alice",
		"age": 40,
	}
	result == true
}
```

Without setting the input like this, the keys in input will be `undefined`. This will cause OPA to stop evaluating the rule.
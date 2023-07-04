Before continuing, this article will only help if you're using the `with` keyword the test. For example like this:

```rego
example_test {
	example with input as ...
}
```

## Validate Input Data Format

For example, if your policy looks like this:

```rego
example {
	input.name != ""
	input.age > 18
}
```

Make sure that the test supplies an object for the input like this:

```rego
test_example {
	result := example with input as {
		"name": "Alice",
		"age": 40,
	}
	result == true
}
```

If the `input` is not set to an object of the correct schema, some keys may be undefined. This can cause OPA to stop evaluating rules when you expected otherwise.

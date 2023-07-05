This page is for users running commands like this:

```sh
opa test example.rego example_test.rego
```

Perhaps you have a rule which you want to test in `example.rego`. This rule will be `true` when `input.foo` is set and set to `"bar"`, it will be false in all other cases.

```rego
package example

default allow := false

allow {
	input.foo == "bar"
}
```

Such a rule might have some tests like this, in `example_test.rego`:

```rego
package example_test

import data.example.allow

test_allow_valid_input {
	result := allow with input as {"foo": "bar"}

	result == true
}

test_allow_invalid_input {
	result := allow with input as {"foo": "baz"}

	result == false
}

test_allow_failing_test {
	result := allow with input as {"foo": "bax"}

	result == true
}
```

Running the tests using `opa test`, we might see output like this where one test, `test_allow_failing_test` in this case is failing.

```sh
$ opa test example.rego example_test.rego
example_test.rego:
data.example_test.test_allow_failing_test: FAIL (77.375µs)
--------------------------------------------------------------------------------
PASS: 2/3
FAIL: 1/3
```

In order to recreate this example in the playground, we need to create a single Rego file with the policy and the failing test. It'd look like this:

```rego
package example

default allow := false

allow {
	input.foo == "bar"
}

test_allow_failing_test {
	result := allow with input as {"foo": "bax"}

	result == true
}
```

See this example in the [Rego Playground](https://play.openpolicyagent.org/p/cZcaYjpqJb). When we run the example in the Playground, see:

```json
{
    "allow": false
}
```

This means that the test has evaluated to `false` as is not shown in the output. We want to dig into why this might be happening, we can do this using `print` statements like this:

```rego
package example

default allow := false

allow {
	print(input)
	input.foo == "bar"
}

test_allow_failing_test {
	result := allow with input as {"foo": "bax"}

	print(result)

	result == true
}
```

Now we can see the logs from those `print` statements in the [browser console](https://webmasters.stackexchange.com/a/77337).

If you are still not able to fix the issue, please use the `Publish` button in the top right to get a sharable link. You can then ask a question in the OPA slack ([get an invite](http://slack.openpolicyagent.org/)) or in the [discussion forum](https://github.com/orgs/open-policy-agent/discussions/new?category=opa-and-rego).
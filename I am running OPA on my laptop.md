You are having problems when running OPA from the command line. For example, you have a command like this:

```sh
opa test example.rego example_test.rego
```

Or perhaps like this:

```sh
opa eval 'data.example' -b bundle -i input.json
```

When asking for help you'll need to provide all the files to replicate what you have locally.

## I have many rules and tests

If you are having an issues with a specific rule, please create a minimal example locally in a new file. For example, if you have a file like this:

```rego
# example.rego
package example

rule1 {
	input.name != ""
}

# problem rule
rule2 {
	...
}
```

Create a new file like this:

```rego
# example_help.rego
package example

rule2 {
	...
}
```

Note: you'll need to include any rules `rule2` depends on too.

You can create a single file containing the tests too, for example if you have a file like this:

```rego
# example_test.rego
package example

test_rule1 {
	...
}

test_rule2 {
	...
}
```

If the problem is with `test2`, create a file like this:

```example_help_test.rego
package example

test_rule2 {
	...
}
```


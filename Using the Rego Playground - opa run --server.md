This page is for users running commands like this:

```sh
opa run -s example.rego 
```

When using OPA as a server, one is usually calling a particular endpoint from the OPA [REST API](https://www.openpolicyagent.org/docs/latest/rest-api/) to evaluate a particular rule.

For example, if you had a policy that looked like this in `example.rego`:

```rego
package example

default allow := false

allow {
	input.foo == "bar"
}
```

You might be calling the OPA REST API like this:

```sh
curl -X POST localhost:8181/v0/data/example/allow -d '{"foo": "bar"}'
```

This will return `true` because the `input` document in our policy will be set to the value of `{"foo": "bar"}` and the policy checks that the `foo` key is set to `"bar"`.

If we wanted to recreate this example in the [Rego Playground](https://play.openpolicyagent.org) to ask for help, we'd translate our example by filling out the playground fields like this:

* In the code editor on the left, paste in the contents of `example.rego`
* In the right hand panel titled `INPUT` paste in the value you are using for input in the request, e.g. `{"foo": "bar"}` in the example above.

To get the same result, we can select the `allow` rule in the code editor on the left and click `Evaluate Selection`. After doing this, the result is shown in the `OUTPUT` panel on the right.

An example playground for the above example can be [found here](https://play.openpolicyagent.org/p/NGVD9gPJmC).

Please use the `Publish` button in the top right to get a sharable link. You can then ask a question in the OPA slack ([get an invite](http://slack.openpolicyagent.org/)) or in the [discussion forum](https://github.com/orgs/open-policy-agent/discussions/new?category=opa-and-rego).
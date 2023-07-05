This page is for users running commands like this:

```sh
opa eval 'data.example.allow' -d example.rego -d data.json -i input.json
```

You are trying to evaluate a single rule in a policy file `example.rego` called `allow`. You are also providing some additional data via `data.json` and the input as `input.json`.

As an example, our `example.rego` file might contain the following:

```rego
package example

default allow := false

allow {
	input.foo == data.foo
}
```

Our `data.json` might contain data that looks like this:

```json
{
  "foo": "bar"
}
```

Our `input.json` might contain data that looks like this:

```json
{
  "foo": "baz"
}
```

Running our `opa eval` command we `false`:

```sh
$ opa eval 'data.example.allow' -d example.rego -d data.json -i input.json
{
  "result": [
    {
      "expressions": [
        {
          "value": false,
          "text": "data.example.allow",
          "location": {
            "row": 1,
            "col": 1
          }
        }
      ]
    }
  ]
}
```

It's possible to run this in the [Rego Playground](https://play.openpolicyagent.org) by filling out the different fields as follows.

* In the code editor on the left, paste in the contents of `example.rego`
* In the right hand panel titled `INPUT` paste in the contents of `input.json`
* In the right hand panel titled `DATA` paste in the contents of `data.json`

For our example files above, that would result in a Playground that [looks like this](https://play.openpolicyagent.org/p/8rkYeR3LxC).

Follow the above steps and click the `Publish` button in the top right to get a shareable link. You can then ask a question in the OPA slack ([get an invite](http://slack.openpolicyagent.org/)) or in the [discussion forum](https://github.com/orgs/open-policy-agent/discussions/new?category=opa-and-rego).
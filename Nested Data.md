```sh
$ cat data.json
{
    "bar": "baz"
}

$ opa eval -f pretty -d foo:data.json data
{
  "foo": {
    "bar": "baz"
  }
}
```
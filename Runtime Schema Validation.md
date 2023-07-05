We have a schema JSON:

```json
$ cat schema.json 
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "properties": {
    "first_name": {
      "type": "string"
    },
    "last_name": {
      "type": "string"
    },
    "contacts": {
      "type": "object",
      "properties": {
        "email": {
          "type": "string"
        },
        "phone": {
          "type": "string"
        },
        "address": {
          "type": "array",
          "items": [
            {
              "type": "string"
            },
            {
              "type": "string"
            },
            {
              "type": "string"
            }
          ]
        }
      },
      "required": [
        "email",
        "phone",
        "address"
      ]
    }
  },
  "required": [
    "first_name",
    "last_name",
    "contacts"
  ]
}
```

We have failing input: (contact, not contacts)

```sh
$ cat input.json 
{
  "contact": {
    "address": [
      "Buckingham Palace",
      "London",
      "SW1A 1AA"
    ],
    "email": "charlie@example.com",
    "phone": "01236547890"
  },
  "first_name": "Charlie",
  "last_name": "Egan"
}
```

We have valid input:

```sh
$ cat input2.json 
{
  "contacts": {
    "address": [
      "Buckingham Palace",
      "London",
      "SW1A 1AA"
    ],
    "email": "charlie@example.com",
    "phone": "01236547890"
  },
  "first_name": "Charlie",
  "last_name": "Egan"
}
```

We can run the failing example:

```sh
$ opa eval 'json.match_schema(input, data)' -d schema.json -i input.json | jq '.result[0].expressions[0].value'
[
  false,
  [
    {
      "desc": "contacts is required",
      "error": "(Root): contacts is required",
      "field": "(Root)",
      "type": "required"
    }
  ]
]
```

We can run the passing example:

```sh
$ opa eval 'json.match_schema(input, data)' -d schema.json -i input2.json | jq '.result[0].expressions[0].value'
[
  true,
  []
]
```


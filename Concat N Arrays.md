https://play.openpolicyagent.org/p/i0JT1LR9A7

```rego
package play

array_of_n_arrays := [
	[1, 2, 3],
	[4, 5, 6],
	[7, 8, 9],
]

output := [e | e := array_of_n_arrays[_][_]]
```


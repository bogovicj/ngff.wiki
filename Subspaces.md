How should transforms be applied to subsets of axes?

## Sequences

Note: I'm omiting some things in the official spec and using shorthands instead.


Suppose we have the spaces:

```json
"space" : [
  { "name" : "input", "axes" : [ "i", "j" "k" ] },
  { "name" : "output", "axes" : [ "x", "y", "z" ] }
]
```

Example 1.  It's clear that this transformation sequence:

```json
{
"type" : "sequence",
"transformations" : [
  { "inputAxes" : ["i"], "outputAxes" : ["x"], "scale" : [2] },
  { "inputAxes" : ["j"], "outputAxes" : ["y"], "scale" : [3] },
  { "inputAxes" : ["k"], "outputAxes" : ["z"], "scale" : [4] },
],
"inputSpace" : "input",
"outputSpace" : "output"
}
```

describes

```
x = 2*i
y = 3*j
z = 4*k
```

how should should this transform be built in code though (in a general way)?

### Permute for imglib2

Add permutations so that the relevant axes always appear in the first position.
For example 1, this would be building a transformation like this:

```
[i j k]
i -> x
[x j k]
permute [1,0,2]
[j x k]
j -> y
[y x k]
permute [2,1,0]
[k y x]
k -> z
[z y x]
permute [0,1,2]
[x y z]
```

If transformations have more output than input dimensions, we'll need to detect it and use a point
more dimensions.

```json
{
"type" : "sequence",
"transformations" : [
  { "inputAxes" : ["i"], "outputAxes" : ["x"], "scale" : [2] },
  { "inputAxes" : ["j"], "outputAxes" : ["y"], "scale" : [3] },
  { "inputAxes" : ["k"], "outputAxes" : ["z"], "scale" : [4] },
],
"inputSpace" : "input",
"outputSpace" : "output"
}
```


## Scope

### Intermediate axes (1)

Can axes exist that are defined in the sequence of transformations and are needed to get from input to output,
but that are not themselves in the input or output.  For example:

```json
"space" : [
  { "name" : "input", "axes" : [ "i" ] },
  { "name" : "output", "axes" : [ "x" ] }
],
"transform" : 
{
  "type" : "sequence",
  "transformations" : [
    { "inputAxes" : ["i"], "outputAxes" : ["tmp"], "scale" : [2] },
    { "inputAxes" : ["tmp"], "outputAxes" : ["x"], "translate" : [0.5] },
  ],
  "inputSpace" : "input",
  "outputSpace" : "output"
}
```


### Re-used axes (2)

Can an input axis be used by multiple transformations? For example:

```json
"space" : [
  { "name" : "input", "axes" : [ "i" ] },
  { "name" : "output", "axes" : [ "x", "y" ] }
],
"transform" : 
{
  "type" : "sequence",
  "transformations" : [
    { "inputAxes" : ["i"], "outputAxes" : ["x"], "scale" : [2] },
    { "inputAxes" : ["i"], "outputAxes" : ["y"], "scale" : [0.5] },
  ],
  "inputSpace" : "input",
  "outputSpace" : "output"
}
```


### Non-unique axes (3)

Can an axes in two different spaces share a name? For example, is this allowed:

```json
"space" : [
  { "name" : "input", "axes" : [ "x" ] },
  { "name" : "output", "axes" : [ "x" ] }
]
```

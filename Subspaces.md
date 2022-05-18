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

If transformations have more output than input dimensions, implementation will need to detect that fact
and pass points with the number of necessary dimensions.
more dimensions.

```json
{
"type" : "sequence",
"transformations" : [
  { "inputAxes" : ["i"], "outputAxes" : ["x","z"], "scale" : [2] },
  { "inputAxes" : ["j"], "outputAxes" : ["y"], "scale" : [3] },
],
"inputSpace" : "input",
"outputSpace" : "output"
}
```

then 

```
[i j]
(notice that the first transform has 1 input and 2 outputs)
add dimension (call it #, but its just a placeholder)
[i j #]
permute [0,2,1]
[i # j]
i,# -> x,z
[x z j]
permute [2,0,1]
[j x z]
j -> y
[y x z]
permute [1,0,2]
[x y z]
```

If re-used axes (2) is in-scope, then permuting before and after is not sufficient.
If for example:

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

```
[i]
(notice output is 2d, so pad)
[i a]
i -> x
[x a] # and now we don't have the correct input value for the second transformation
```



### low dim transform to high dim

A similar idea is to wrap the transformations in a class that maps the inputs and outputs
of a lowD transformationation into a higher dimensional point. I expect the performance
of this to be similar to the above method using permutations, but the API might be different.

Using this example again:

```json
{
"type" : "sequence",
"transformations" : [
  { "inputAxes" : ["i"], "outputAxes" : ["x","z"], "scale" : [2] },
  { "inputAxes" : ["j"], "outputAxes" : ["y"], "scale" : [3] },
],
"inputSpace" : "input",
"outputSpace" : "output"
}
```

then 

```
[i j]
(notice that the first transform has 1 input and 2 outputs)
add dimension (call it #, but its just a placeholder)
[i j #]
i,# -> x,z
(first transform: take inputs from dimension [0], map output to indexes [0,2]
[x j z]
j -> y
(second transform: take inputs from dimension [1], map output to indexes [1]
[x y z]
```


### All the axes all the time

Perhaps overkill, but safe. The values of all coordinates are tracked through the whole sequence.
This or the option below are needed if axes can be reused. Same example as before:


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

then:

```
[i]
i -> x
[i x]
i -> y 
[i x y]
(permute and crop to output space)
[x y]
```

A more involved example with intermediate axes as well:

```json
{
  "spaces": [
    { "name": "", "axes": ["0", "1", "2", "3", "4" ] },
    { "name": "f", "axes": [ "f" ] }
  ],
  "transforms": [
    { "name" : "0>ab", "input_axes": [ "dim_0" ], "output_axes": [ "a", "b" ] },
    { "name" : "12>cde", "input_axes": [ "dim_1", "dim_2" ], "output_axes": [ "c", "d", "e" ] },
    { "name" : "34>f", "input_axes": [ "dim_3", "dim_4" ], "output_axes": [ "f" ] },
    { "name" : "acf>z", "input_axes": [ "a", "c", "f" ], "output_axes": [ "z" ] }
  ]
}
```

then the sequence, tracking all coordinates would result in :

```
[0 1 2 3 4]
0 > a,b
[0 1 2 3 4 a b]
1,2 > c,d,e
[0 1 2 3 4 a b c d e]
3,4 > f
[0 1 2 3 4 a b c d e f]
a,c,f > z
[0 1 2 3 4 a b c d e f z]
(permute and crop to output space)
[z]
```

### Axis-point

Store axis values in a `Map<String,Double>`, and wrap this structure
in a `RealPoint` where values can be queried by strings (axis names),
instead of `long`s.

```
SpacePoint p = new SpacePoint( ["x", "y", "z"], [1, 2, 3] )
p.get("z") // returns 3

p.setSpace(["y", "z", "x"]),
p.getPosition() // returns [2, 3, 1]
```


### Track only required axes

Check which axes need to be used in subsequent transformations. Store those,
omit others.  Less overkill than the above method, but involves more bookkeeping, and analysis if the sequence
of transforms before starting to apply things. Main benefit is not carrying around lots of unnecessary stuff, 
but that may not be a huge benefit.

```
[0 1 2 3 4]
0 > a,b 
( [0 b] are not used in any subsequent transformations)
[1 2 3 4 a]
1,2 > c,d,e
([1 2 d e] are not used in any subsequent transformations)
[3 4 a c ]
3,4 > f
[a c f]
([3 4] are not used in any subsequent transformations)
[a c f]
a,c,f > z
([3 4] are not used in any subsequent transformations)
[z]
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

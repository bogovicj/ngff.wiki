# Coordinate transforms

## Spaces

Consider calling these "coordinate systems" instead?

[Details here](https://github.com/bogovicj/ngff/blob/coord-transforms/latest/index.bs#L212-L250), in summary:

* A named space is set of named axes
* There is a default space for array data
* Maybe call these "views" but the raw array data should be a "space" as well

### Uniqueness of axis names

Axis names should be unique across all spaces.

Unfortunately, it makes defining spaces a little more verbose.  For example, suppose we have two datasets "volume" and "target", and both have corresponding physical spaces, then axis names might need to look like this:
```json
{
  "name" : "volume_um",
  "axes" : [
    {"name": "volume-x", "type": "space", "unit": "micrometer"},
    {"name": "volume-y", "type": "space", "unit": "micrometer"},
    {"name": "volume-z", "type": "space", "unit": "micrometer"}
  ]
},
{
  "name" : "target_um",
  "axes" : [
    {"name": "target-x", "type": "space", "unit": "micrometer"},
    {"name": "target-y", "type": "space", "unit": "micrometer"},
    {"name": "target-z", "type": "space", "unit": "micrometer"}
  ]
}
```

### Discrete vs continuous

The spec should include some notion of discrete (indexable by integers) vs continuous (indexable by float/double).  This property should correspond to an axis, not a space [see here](https://github.com/bogovicj/ngff/blob/f0da62ad36bc138c4392df0ef19eb14fbdbcf0cb/latest/index.bs#L218).

Flagging an axis as discrete indicates to consumers of the data that the axis should not be interpolated; i.e., they may index the data at discrete (integer) coordinates, but not with continuous (floating point) coordinates. Channel dimensions are usually discrete. Physical spatial dimensions are usually continuous.

* Discrete axes may be transformed to a new set of discrete axes through a discrete transformation
* The output of a continuous transformation MUST not be a discrete axis.
* Discrete and continuous axes MUST not be "mixed" by a transformation.

Given the spaces:
```json
[ 
  {
    "name" : "discrete1",
    "axes" : [ {"name": "i1", "discrete" : true } ]
  },
  {
    "name" : "discrete2",
    "axes" : [ {"name": "i2", "discrete" : true } ]
  },
  {
    "name" : "continuous1",
    "axes" : [ {"name": "x1", "type": "space", "unit" : "meters" } ]
  }
  {
    "name" : "continuous2",
    "axes" : [ {"name": "x2", "type": "space", "unit" : "meters" } ]
  },
]
```

This is allowed:

```json
"transformation" : {
  "type": "translation",
  "translation" : [-25],
  "input_space" : "discrete1",
  "output_space" : "discrete2",
}
```

This is forbidden:
```json
"transformation" : {
  "type": "translation",
  "translation" : [0.5],
  "input_space" : "discrete1",
  "output_space" : "continuous1",
}
```

This is forbidden:
```json
"transformation" : {
  "type": "affine",
  "affine" : [1, 1, 0,  2, 2, 0],
  "input_axes" : ["i1", "x1"],
  "output_axes" : ["i2", "x2"],
}
```


## Transforms

* A transformation's inputs are points in one named space, and its outputs are points in another
  * a transform specifies its input and output spaces
  * dimensionality must match of course
* Transforms must have a unique name

### Dictionary keys

Brain storming some possible names for input / output spaces for transformations. At at this time, Bogovic likes `input_space` and `output_space`.  It is nice to emphasize that the value corresponding to that key must be the name of a space. `input` and `output` feel general, and unambiguous. Saalfeld likes "source" / "target" or the abbreviated "src" / "tgt"

* name of key for input / source space
   * `input`
   * `input_space`
   * `source`
   * `source_space`
* name of key for output / source space
   * `output`
   * `output_space`
   * `destination`
   * `destination_space`
   * `target`
   * `target_space`

### Multiple transforms between spaces?

@xulman says:
> Thinking of spaces as of vertices and transforms as of directed edges, building up chains of transforms to get from space A to B is as finding a path in the directed graph.. and there might be multiple paths -> will they give the same results? if not guaranteed, asking reader to implicitly figure out the path may lead to different interpretation of the same data among readers.

**TLDR; I think in this initial version, there MUST (SHOULD?) exist at most one transform between two spaces in each direction, including through composition.**

"including through composition" means that if `A>B`and `B>C` exist, then another explicit `A>C` transform may not exist.

It could be useful to have multiple transformations between the same two spaces if one has two or more registration methods and wants to compare them. In this case, two paths could give different results. In the future, we might consider giving each transform a "weight" or "cost" to indicate how much it should be preferred during path finding. [jefferislab/BridgingRegistrations](https://github.com/jefferislab/BridgingRegistrations) does that, for example.

### Thoughts with Davis

Should a transformation really know about it's input and output spaces? Or should that information live "one level up"?

Suppose there is a list of spaces, transforms, and a graph that explicitly holds edges, like this:

```json
{ "spaces" : [ 
  {  "name": "A", ... },                                                                                                                               
  {  "name": "B", ... }
]
},
{
"transforms" :[
    {  "name": "myScale", "type": "scale", "scale" : [2, 3] },
    {  "name": "myScale2", "type": "scale", "scale" : [1.9, 3.1] }
]
},
{
  "edges": [
    {   
      "input": "A",
      "output": "B",
      "transforms" : [ 
        ["myScale", "myTranslation"],
        ["myScale2", "myTranslation"]
      ],  
      "comments" : "this object holds the transforms whose inputs are space A and whose outputs are space B, there are two transformations"
    }   
  ]
}

```


Example
 
## Composing transformations

Given a set of transformations, implementations may need to compose transformations with compatible outputs / inputs.  For example, if these are given:

```json
[
{ "name":"A>B", "input_space": "A", "output_space": "B"},
{ "name":"B>C", "input_space": "B", "output_space": "C" }                                                                                                                                                                                     
]
```
The existence of 
```json
[
{ "name":"A>C", "input_space": "A", "output_space": "C",
  "type" : "sequence", 
  "transforms" : ["A>B", "B>C"]},
]
```
should be understood / implied without being explicitly defined. This will be useful for some downstream applications, but is by no means required.

## Inverting transformations

Given a transformation, implementations may need to invert transformations of sufficiently simple type. For example, given:

```json
[
{ "name": "simple", "input_space": "A", "output_space": "B",
  "type" : "scale", 
  "scale" : [2, 4, 8] },
]
```

then it may be useful to implicitly include the transformation 

```json
[
{ "name": "simple-inverse", "input_space": "B", "output_space": "A",
  "type" : "scale", 
  "scale" : [0.5, 0.25, 0.125] },
]
```
and to understand that "simple-inverse" transform is the inverse of "simple" (the composition of the two transforms is the `identity`).
In the context of registration, this enables viewers to show the moving image in target image space and to show the target image in moving image space without having to define another redundant transformation.

### Explicitly defining inverses 

Some non-linear registration methods output both forward and inverse transforms. It could be useful to have a structure that either groups the transforms together, or flags them as inverses of each other.  (TODO - sketch this out)

## Nothing can escape array space

TODO - explain this

## Convenience and shorthands for spaces

### Option 1 - Always explicit, no convenience

Every axis and every space must be explicitly given a name, including the discrete pixel / array space for every dataset.
For example, a dataset "volume" might have 

```
"array_space" : {
  "name" : "volume-array",
  "axes" : [
    {"name": "volume-0", "discrete": true},
    {"name": "volume-1", "discrete": true},
    {"name": "volume-2", "discrete": true}
  ]
{
```

### Option 2a - unique axes, unique space name

If no "array_space" is explicitly given, a default space is understood to exist (without being written in the metadata).
This default space has an attempt at a unique name say `<dataset-name>-array` with an attempt at unique axes names, say `<dataset-name>_dim_i`.

```
"array_space" : {
  "name" : "volume_array",
  "axes" : [
    {"name": "volume_dim_0", "discrete": true},
    {"name": "volume_dim_1", "discrete": true},
    {"name": "volume_dim_2", "discrete": true}
  ]
{
```

### Option 2b - Default axes, unique space name

If no "array_space" is explicitly given, a default space is understood to exist (without being written in the metadata).
This default space has an attempt at a unique name say `<dataset-name>-array` with default, shared axes names, say `dim_i`.

```
"array_space" : {
  "name" : "volume_array",
  "axes" : [
    {"name": "dim_0", "discrete": true},
    {"name": "dim_1", "discrete": true},
    {"name": "dim_2", "discrete": true}
  ]
{
```

### Option 3 - array space

If no "array_space" is explicitly given, a default space is understood to exist (without being written in the metadata).
This default space is shared among all datasets, and has default axes names, also shared across all datasets, say, `dim_i`.

```
"array_space" : {
  "name" : "",
  "axes" : [
    {"name": "dim_0", "discrete": true},
    {"name": "dim_1", "discrete": true},
    {"name": "dim_2", "discrete": true}
  ]
{
```

## Explicit array space

Currently (May 2022), the spec [assigns a default space to arrays](https://github.com/bogovicj/ngff/blob/d8735410a52931cf85c28b903d4d335819ba4be5/latest/index.bs#L256-L271).  We should consider overriding this default with an explicit space. This would serve only to rename the axes.
TODO: Does the path need to contain a leading slash?

If we do this, I'd propose
* its name MUST be equal to the default name 
* its axes MUST all be of `type : array`
* its axes MUST be all `discrete : true`
* the length of the axes list MUST equal the array dimensionality

For example, if this appears in the metadata corresponding to a 2d array at path `/raw`:
```json
{
  "spaces" : [
    {
      "name" : "/raw",
      "axes" : [
         { "name" : "i", "type" : "array", "discrete" : true },
         { "name" : "j", "type" : "array", "discrete" : true },
      ]
    }
  ]
}
```


## Subset brainstorming

Goal: describe transforms on subsets of axes. Example 1: specify the spatial and temporal resolution of a dataset with spatial, temporal, and channel dimensions. Example 2: [lens correction](https://github.com/ome/ngff/issues/84#issuecomment-1026844181).

**Main idea**: First, specify a space for a dataset by giving names and types to all its coordinate axes. Then, any transformations specified elsewhere need not act on all the axes, but only a subset of them. This requires that axis names be unique across spaces.

To be extra concise, I like the idea of giving an array of input / output axis names to a transform for this reason.

If invertibility / transform paths are not a concern, it also enables re-using transformations. TODO explain how to do this with [the affine registration example](https://github.com/bogovicj/ngff/wiki/Transform-Examples#affine-registration).

Assume two spaces:

```json
{
  "name" : "input",
  "axes" : [
    {"name" : "i", "type" : "space", "unit" : "nanometer"},
    {"name" : "j", "type" : "space", "unit" : "nanometer"}
  ]
},
{
  "name" : "output",
  "axes" : [
    {"name" : "x", "type" : "space", "unit" : "nanometer"},
    {"name" : "y", "type" : "space", "unit" : "nanometer"}
  ]
}
```

### Most explicit

Wrap in an object that declares input and output space.
Require that all axes in the `outputSpace` appear in exactly one of the `outputAxes` lists.
Require that every axis that appears in the `inputAxes` appears in the `inputSpace`

```json
"coordinateTransformations" : [
  {
    "type" : "dimensionWise",
    "transformations" : [
      { "type" : "coordinateField", "path" : "coordinates", "inputAxes" : ["i"], "outputAxes" : ["x"] },
      { "type" : "scale", "scale" : [2.5], "inputAxes" : ["j"], "outputAxes" : ["y"] },
    ]
    "inputSpace" : "input",
    "outputSpace" : "output"
  }
]
```

### Use a sequence instead



```json
"coordinateTransformations" : [
  {
    "type" : "sequence",
    "transformations" : [
      { "type" : "coordinateField", "path" : "coordinates", "inputAxes" : ["i"], "outputAxes" : ["x"] },
      { "type" : "scale", "scale" : [2.5], "inputAxes" : ["j"], "outputAxes" : ["y"] },
    ]
    "inputSpace" : "input",
    "outputSpace" : "output"
  }
]
```

### Implicit

Transformations on subset of axes may be listed on their own.
Implementations are responsible for inferring that a transformation between 
the input and output space exists from the set of input and output axes across all 
listed transformations.

```json
"coordinateTransformations" : [
  { "type" : "coordinateField", "path" : "coordinates", "inputAxes" : ["i"], "outputAxes" : ["x"] },
  { "type" : "scale", "scale" : [2.5], "inputAxes" : ["j"], "outputAxes" : ["y"] },
]
```

### Shorthands for identity

If some axes are directly mapped to others, the explicit way to express this is with the `identity` transformation.
For example, to map `j` to `y`:

```json
"coordinateTransformations" : [
  {
    "type" : "dimensionWise",
    "transformations" : [
      { "type" : "coordinateField", "path" : "coordinates", "inputAxes" : ["i"], "outputAxes" : ["x"] },
      { "type" : "identity", "inputAxes" : ["j"], "outputAxes" : ["y"] },
    ],
    "inputSpace" : "input",
    "outputSpace" : "output"
  }
]
```

If we do not require that axes names be unique across all spaces, we could omit
the `identity` from the transformation by using the same axis name in the input and output space.

```json
"space" : [
  {
    "name" : "input",
    "axes" : [
      {"name" : "i", "type" : "space", "unit" : "nanometer"},
      {"name" : "j", "type" : "space", "unit" : "nanometer"}
    ]
  },
  {
    "name" : "output",
    "axes" : [
      {"name" : "x", "type" : "space", "unit" : "nanometer"},
      {"name" : "j", "type" : "space", "unit" : "nanometer"}
    ]
  }
],
"coordinateTransformations" : [
  {
    "type" : "dimensionWise",
    "transformations" : [
      { "type" : "coordinateField", "path" : "coordinates", "inputAxes" : ["i"], "outputAxes" : ["x"] },
    ],
    "inputSpace" : "input",
    "outputSpace" : "output"
  }
]
```

Even with shared axis names, non-identity transformations could still be allowed since it's clear that every 
axis name in `inputAxes` refer to the input space, and likewise for the output space.

```json
"coordinateTransformations" : [
  {
    "type" : "dimensionWise",
    "transformations" : [
      { "type" : "coordinateField", "path" : "coordinates", "inputAxes" : ["i"], "outputAxes" : ["x"] },
      { "type" : "scale", "scale" : [2.5], "inputAxes" : ["j"], "outputAxes" : ["j"] },
    ],
    "inputSpace" : "input",
    "outputSpace" : "output"
  }
]
```

This only works because the enclosing object is clear about input and output
space. Without it it would not be clear which space is the input and which is
the output.  For example, this transform could be mapping from either "input"
to "output", or "output" to "input".

```json
"coordinateTransformations" : [
  { "type" : "scale", "scale" : [2.5], "inputAxes" : ["j"], "outputAxes" : ["j"] },
]
```

Therefore, if we want to allow the same axis names to be used for different spaces,
I recommend wrapping transforms on subspaces in an object.


### Another heuristic

We could consider other heuristics for determining how to map axes through the identity when not explicit.
For example:

```json
"space" : [
  {
    "name" : "input",
    "axes" : [
      {"name" : "i", "type" : "space", "unit" : "nanometer"},
      {"name" : "j", "type" : "space", "unit" : "nanometer"}
      {"name" : "k", "type" : "space", "unit" : "nanometer"}
    ]
  },
  {
    "name" : "output",
    "axes" : [
      {"name" : "x", "type" : "space", "unit" : "nanometer"},
      {"name" : "y", "type" : "space", "unit" : "nanometer"}
      {"name" : "z", "type" : "space", "unit" : "nanometer"}
    ]
  }
],
"coordinateTransformations" : [
  {
    "type" : "dimensionWise",
    "transformations" : [
      { "type" : "coordinateField", "path" : "coordinates", "inputAxes" : ["j"], "outputAxes" : ["x"] },
    ],
    "inputSpace" : "input",
    "outputSpace" : "output"
  }
]
```

Here, The `x` axis comes from the `j` axis, but it is not clear what to do for `y` or `z`.
We could map inputs to outputs in the order they appear - in this case
`y = i`, and `z = k`.  But this feels fragile, and I'd prefer something explicit.

### reordering z example

How could this make [re-ordering of z-sections](https://github.com/ome/ngff/issues/84#issuecomment-1127029432) possible?

```json
"spaces" : [
  { 
    "name" : "raw",
    "axes" : [
      {"name" : "x", "type" : "space", "unit" : "micrometers" },
      {"name" : "y", "type" : "space", "unit" : "micrometers" },
      {"name" : "z", "type" : "space", "unit" : "micrometers" }
    ]
  },
  { 
    "name" : "reordered",
    "axes" : [
      {"name" : "x", "type" : "space", "unit" : "micrometers" },
      {"name" : "y", "type" : "space", "unit" : "micrometers" },
      {"name" : "z", "type" : "space", "unit" : "micrometers" }
    ]
  }
],
"coordinateTransformations" : [
  {
    "type" : "dimensionWise",
    "transformations" : [
      { "type" : "coordinateField", "coordinates" : [ 0, 2, 3, 1, 4, 6, 5, 8, 9, 7 ], "inputAxes" : ["z"], "outputAxes" : ["z"] },
    ],
    "inputSpace" : "raw",
    "outputSpace" : "reordered"
  }
]
```

### Option A

Transformations can take an array axis names instead of a space name.

First, make a space to label the raw axes.
```json
{ "name" : "raw"
  "axes" : [
    {"name": "raw-c", "discrete" : true },
    {"name": "raw-z", "discrete" : true },
    {"name": "raw-y", "discrete" : true },
    {"name": "raw-x", "discrete" : true },
    {"name": "raw-t", "discrete" : true },
 ]
}
```

and a space for the calibrated axes
```json
{ "name" : "calibrated"
  "axes" : [
    {"name": "c", "discrete" : true },
    {"name": "z", "type": "space", "unit": "micrometer"},
    {"name": "y", "type": "space", "unit": "micrometer"},
    {"name": "x", "type": "space", "unit": "micrometer"},
    {"name": "t", "type": "time", "unit": "second"},
 ]
}
```

Next, transforms hold the information we need:
```json
[
{ 
  "name": "spatial-resolution", 
  "type": "scale",
  "scale" : [2, 3, 4], 
  "input_axes" : ["raw-z", "raw-y", "raw-x"],
  "output_axes": ["z", "y", "x"]
},
{ 
  "name": "temporal-resolution", 
  "type": "scale", 
  "scale" : [99],
  "input_axes" : ["raw-t"], 
  "output_axes": ["t"]
},
{ 
  "name": "channel-id", 
  "type": "identity", 
  "input_axes" : ["raw-c"], 
  "output_axes": ["c"]
}
]
```

### Option B

Can be more concise if we allow implicit names for the array space.
if the ith axis of an array has name `"dim_i"` then the "raw" space is unnecessary
and we can map to the calibrated space's axes more directly:

```json
[
{ 
  "name": "spatial-resolution",
  "type": "scale", 
  "scale" : [2, 3, 4], 
  "input_axes": ["dim_1", "dim_2", "dim_3"],
  "output_axes": ["z", "y", "x"]
},
{ 
  "name": "temporal-resolution", 
  "type": "scale", 
  "scale" : [99],
  "input_axes" : ["dim_4"], 
  "output_axes": ["t"]
},
{ 
  "name": "channel", 
  "type": "identity", 
  "input_axes" : ["dim_0"], 
  "output_axes": ["c"]
}
]
```

### Option C

"Top-level" transformations must work on spaces, not axes. Add a new tranformation type that
works dimension-wise.  Call it `type: dimensionWise`.

```json
{
    "name" : "all-dimensions",
    "type" : "dimensionWise",
    "input_space" : "",
    "output_space" : "cxyzt",
    "transformations" : [
        { 
          "name": "spatial-resolution",
          "type": "scale", 
          "scale" : [2, 3, 4], 
          "input_axes": ["dim_1", "dim_2", "dim_3"],
          "output_axes": ["x", "y", "z"]
        },
        { 
          "name": "temporal-resolution", 
          "type": "scale", 
          "scale" : [99],
          "input_axes" : ["dim_4"], 
          "output_axes": ["t"]
        },
        { 
          "name": "channel", 
          "type": "identity", 
          "input_axes" : ["dim_0"], 
          "output_axes": ["c"]
        }
    ]
}
```

The order of the list list of transformations does not matter.  An output axis label MUST appear at most once in 
the list of transformations.

### Option Z

OUTDATED - transforms are assumed to have inputs in array space in `inputSpace` is null, empty, or not provided.

Attach a transform to a dataset. When a transform is given as part of a space it is assumed to have inputs of "array space",
and outputs 

```json
{ "name" : "calibrated"
  "axes" : [
    {"name": "c", "type" : "channel", "discrete" : true },
    {"name": "z", "type": "space", "unit": "micrometer"},
    {"name": "y", "type": "space", "unit": "micrometer"},
    {"name": "x", "type": "space", "unit": "micrometer"},
    {"name": "t", "type": "time", "unit": "second"},
 ],
 "transform" : {
    "type" : "scale",
    "scale" : [ 1, 2, 3, 4, 99],
 }
}
```

### Option ZZ

OUTDATED - Transforms are separate from spaces.

Shorthand for the above - maybe scaling (and translating?) individual axes is so
fundamental that a shorthand is worth it.

```json
{ "name" : "calibrated"
  "axes" : [
    {"name": "c", "discrete" : true },
    {"name": "z", "type": "space", "unit": "micrometer", "scale" : 2 },
    {"name": "y", "type": "space", "unit": "micrometer", "scale" : 3 },
    {"name": "x", "type": "space", "unit": "micrometer", "scale" : 4 },
    {"name": "t", "type": "time", "unit": "second", "scale" : 99},
 ]
}
```


## Sequence type or List

Should transforms always be expressed as a `List[CoordinateTransform]` or rather as a `sequence` type `CoordinateTransform` when relevant?
[see here](https://github.com/ome/ngff/issues/101#issuecomment-1046331300)

**I prefer the `sequence` type because it makes referencing sequences by name possible, and interpreting input / output spaces is clearer.** 

### Single transformation no spaces

```json
[ 
  {
    "type" : "scale",
    "scale": [ 2, 3 ]
  }
]
```

vs

```json
{
  "type" : "scale",
  "scale": [ 2, 3 ]
}
```

Not much of a difference.

### Single transformation with spaces

```json
[
  {
    "type" : "scale", 
    "scale": [ 2, 3 ],
    "name" : "s",
    "input_space" : "in",
    "output_space" : "out"
  }
]
```

vs

```json
{
  "type" : "scale", 
  "scale": [ 2, 3 ],
  "name" : "s",
  "input_space" : "in",
  "output_space" : "out"
}
```

also not much of a difference, but suggestive of this difference:

### Multiple transformations with spaces

```json
[
  {
    "type" : "scale", 
    "scale": [ 2, 3 ],
    "name" : "s",
    "input_space" : "in",
    "output_space" : "out"
  },
  {
    "type" : "translation", 
    "translation": [ -0.6, 1.2 ],
    "name" : "t",
    "input_space" : "in",
    "output_space" : "out"
  }
]
```

vs

```json
{
  "type" : "sequence", 
  "transformations": [ 
      { "type" : "scale", "scale": [ 2, 3 ], },
      { "type" : "translation", "translation": [ -0.6, 1.2 ] }
  ],
  "name" : "t after s",
  "input_space" : "in",
  "output_space" : "out"
}
```

A concern here is that for the `List`, it's unclear how to specify the input and output spaces to be both
unambiguous and consistent. For example, for the above List example, it is clear that the input space is "in"
and the output space is "out". Likewise, for the `sequence` example since the outermost sequence object defines
the spaces.

The list example is awkward, because the transform sequence is "s followed by t", so one would expect 
the `output_space` of s to match the `input_space` of t, but that is not the case.  We could instead 
introduce some arbitrary space like this:

```json
[
  {
    "type" : "scale", 
    "scale": [ 2, 3 ],
    "name" : "s",
    "input_space" : "in",
    "output_space" : "tmp"
  },
  {
    "type" : "translation", 
    "translation": [ -0.6, 1.2 ],
    "name" : "t",
    "input_space" : "tmp",
    "output_space" : "out"
  }
]
```

or just omit the intermediate spaces:

```json
[
  {
    "type" : "scale", 
    "scale": [ 2, 3 ],
    "name" : "s",
    "input_space" : "in",
  },
  {
    "type" : "translation", 
    "translation": [ -0.6, 1.2 ],
    "name" : "t",
    "output_space" : "out"
  }
]
```

the downside of this is that it becomes a little trickier to find the input and output of the sequence. in pseudocode:

```python
(in_space,out_space) = (transforms[0]["input_space"], transforms[-1]["output_space"])
```

compare to this pseudocode if using the `sequence` type:

```python
(in_space,out_space) = (transform["input_space"], transform["output_space"])
```
### referencing

Another potential benefit of the `sequence` type is that it enables referencing a list / sequence of transformations by a single name. 

## Registration, transforms, and graphs

Aside from simple array-to-physical and image-to-world coordinate transforms, image registration may be the next most common and important
use case for coordinate transformations. See [User stories #11](https://github.com/ome/ngff/issues/84).

Transformations that result from image registration are directional relationships between images, or more precisely, between coordinate systems. Metadata should track these relationships. Users / developers **SHOULD NOT** have to track those relationships.

As a user, I want to be able to easily show / analyze a volume an any relevant coordinate system.
* as a "raw" array
* in it's own physical coordinate system
* in some "world" coordinate system
* in some other image's coordinate system (after registration)

As a developer, I want to make the above easy to implement i.e. to have a nice API.

### What is a nice API?

I like this api:

```
# load points
emPts = ngff.loadPoints( "/em/points" );
rawPts = ngff.loadPoints( "/raw/points" );

# load images
rawImage = ngff.loadImage( "/volumes/raw" )
emImage = ngff.loadImage( "/volumes/em" )

transformations = omeZarr.loadTransformations( "/registration" );

emPtsOnRawImage = transformations.transformPoints( emPts, destination_space="raw" );
rawPtsOnEmImage = transformations.transformPoints( rawPts, destination_space="em" );

rawImageToEm = transformations.transformImage( rawImage, destination_space="em" )
emImageToRaw = transformations.transformImage( emImage, destination_space="raw" )
```

This is nice, because I, the developer need to know:
1) The thing I'm transforming 
2) The coordinate system I want to transform it to
3) Where the set of transformations are stored

### This API is reasonable but worse

```
atlasPts = ngff.loadPoints( "/atlas/points" );
rawPts = ngff.loadPoints( "/raw/points" );

rawImage = ngff.loadImage( "/volumes/raw" )
emImage = ngff.loadImage( "/volumes/em" )

# load four different transformations and name them
em2atlas = omeZarr.loadTransformations( "/registration/em-to-atlas", inverse = False );
atlas2em = omeZarr.loadTransformations( "/registration/atlas-to-em", inverse = True );
raw2atlas = omeZarr.loadTransformations( "/registration/raw-to-atlas", inverse = False );
atlas2raw = omeZarr.loadTransformations( "/registration/atlas-to-raw", inverse = True );

# transform the points with the appropriate sequence of transformations
rawPtsOnEmImage = omeZarr.transformPoints( rawPts, [ raw2atlas, atlas2em ]);
emPtsOnRawImage = omeZarr.transformPoints( atlasPts, [ em2atlas, atlas2raw ]);

# transform the images with the appropriate sequence of transformations
# the below is not a typo, the inverse transformation is usually / almost always used to transform images
rawImageToEm = omeZarr.transformImage( rawImage, [em2atlas, atlas2raw]);
emImageToRaw = omeZarr.transformImage( emImage, [raw2atlas, atlas2em]);
```

This is worse, because I, the developer need to know:

1) The thing I'm transforming 
2) The coordinate system I want to transform it to
3) The coordinate system of the thing I'm transforming (images or points)
4) Which transformation or transformations move points between those coordinate systems
5) where that transformation is stored
6) the direction of each transform in the sequence
7) that transforming images vs points requires different directions of transformations

Here, I need to keep track of six things vs two for the above, better API.


### Registration Graph

A very useful feature is the ability to know whether a coordinateTransformation can be composed (applied before
or after) another. I can think of two reasonable definitions of composability:
Transform B can be applied after transform A if 

1) the number of input dimensions of B equals the number of output dimensions of A.
2) the input coordinate system of B equals the output coordinate system of A.

Definition 2 is clearly more restrictive than definition 1, though I find the constraints of definition 2 very
useful, and will explain why below. My suggestions are that implementations

* Throw an error when (1) is violated.
* Throw a warning when (2) is violated.

#### be less restrictive?

**I feel the downsides outweigh the benefits at time, and therefore prefer being explicit and more restrictive.**

There are less restrictive definitions of composability we should consider.
Transform B can be applied after transform A if:

3) the number of input dimensions of B is less than or equal the number of output dimensions of A.
4) the input coordinate system of B is a subset of the output coordinate system of A.

Being less restrictive has the benefit of expressing some kinds of transformations more concisely - 
specifically transformations on subsets of axes. It comes with the downside of being less explicit,
and of requiring some assumptions to work consistently. These assumptions would need to be implemented,
making software more complex. They would also need to be known to and understood by the community,
making the readability of the specification potentially more complex.

If there is disagreement, I can outline the assumptions and behavior I would expect from a less
restrictive specification and implementation.


#### what keeps track?

In the current specification, `coordinateTransformation` objects themselves know their input and output spaces.
An alternative would be for some other parent (graph?) object to track input and output spaces rather than for
the transformations. 

A benefit of that approach would be that transformations could be more easily "reused"
with different sets of inputs / outputs. A possible downside is that it would require using
and implementing a new kind of object.

This is something I'll have to investigate.

Below are three examples in the context of lens correction.  Idea 1 is
bad. Idea 2 is explicit, but verbose - it repeats itself. Idea 3 uses
a separate graph object to separate what the transform does from its
start and end points.

<details>

<summary><b>Idea 1: duplicate use of spaces, I don't like this</b></summary>

```json
{
  "conclusion" : "I don't like this because of the 'collision' of spaces",
  "comments" : "one lens-corrected space, that every dataset goes into, and every dataset comes out of",

  "spaces": [
    { "name": "tile-0", "comment" : "default axes" },
    { "name": "tile-1", "comment" : "default axes" },
    { "name": "tile-2", "comment" : "default axes" },
    { "name": "tile-3", "comment" : "default axes" },
    {
      "name": "lens-corrected",
      "axes": [
        { "type": "space", "label": "corrected.x", "unit": "pixel", "discrete": false },
        { "type": "space", "label": "corrected.y", "unit": "pixel", "discrete": false },
        { "type": "space", "label": "corrected.z", "unit": "pixel", "discrete": false }
      ]
    },
    {
      "name": "stitched",
      "axes": [
        { "type": "space", "label": "stitched.x", "unit": "pixel", "discrete": false },
        { "type": "space", "label": "stitched.y", "unit": "pixel", "discrete": false },
        { "type": "space", "label": "stitched.z", "unit": "pixel", "discrete": false }
      ]
    }
  ],
  "transformations" : [
    {
      "comments" : "note the empty input space - important because it will be applied to all tiles",

      "name": "lens-correction",
      "transform": { "path": "/lensStitchPipeline/lenscorrected/transform", "type": "displacement_field" },
      "type": "inverse_of",
      "input_space": "",
      "input_space": "lens-corrected"
    },
    {
      "name": "tile-0-stitch",
      "type": "translation",
      "translation": [ -48.5, -48.5, 0.5 ],
      "input_space": "lens-corrected",
      "output_space": "stitched"
    },
    {
      "name": "tile-1-stitch",
      "type": "translation",
      "translation": [ -48.5, 49.5, 0.5 ],
      "input_space": "lens-corrected",
      "output_space": "stitched"
    },
    {
      "name": "tile-2-stitch",
      "type": "translation",
      "translation": [ 49.5, -48.5, 0.5 ],
      "input_space": "lens-corrected",
      "output_space": "stitched"
    },
    {
      "name": "tile-3-stitch",
      "type": "translation",
      "translation": [ 49.5, 49.5, 0.5 ],
      "input_space": "lens-corrected",
      "output_space": "stitched"
    }
  ]
}
```
</details>


<details>

<summary><b>Idea 2: explicit and verbose</b></summary>

```json
{
  "conclusion" : "This is better than idea 1, is the most explicit, but very verbose",
  "comments" : "four lens-corrected spaces, four (duplicate) lens correction transforms",

  "spaces": [
    { "name": "tile-0", "comment" : "default axes" },
    { "name": "tile-1", "comment" : "default axes" },
    { "name": "tile-2", "comment" : "default axes" },
    { "name": "tile-3", "comment" : "default axes" },
    {
      "name": "lens-corrected-0",
      "axes": [
        { "type": "space", "label": "x", "unit": "pixel", "discrete": false },
        { "type": "space", "label": "y", "unit": "pixel", "discrete": false },
        { "type": "space", "label": "z", "unit": "pixel", "discrete": false }
      ]
    },
    {
      "name": "lens-corrected-1",
      "axes": [
        { "type": "space", "label": "x", "unit": "pixel", "discrete": false },
        { "type": "space", "label": "y", "unit": "pixel", "discrete": false },
        { "type": "space", "label": "z", "unit": "pixel", "discrete": false }
      ]
    },
    {
      "name": "lens-corrected-2",
      "axes": [
        { "type": "space", "label": "x", "unit": "pixel", "discrete": false },
        { "type": "space", "label": "y", "unit": "pixel", "discrete": false },
        { "type": "space", "label": "z", "unit": "pixel", "discrete": false }
      ]
    },
    {
      "name": "lens-corrected-3",
      "axes": [
        { "type": "space", "label": "x", "unit": "pixel", "discrete": false },
        { "type": "space", "label": "y", "unit": "pixel", "discrete": false },
        { "type": "space", "label": "z", "unit": "pixel", "discrete": false }
      ]
    },
    {
      "name": "stitched",
      "axes": [
        { "type": "space", "label": "x", "unit": "pixel", "discrete": false },
        { "type": "space", "label": "y", "unit": "pixel", "discrete": false },
        { "type": "space", "label": "z", "unit": "pixel", "discrete": false }
      ]
    }
  ],
  "transformations" : [
    {
      "comments" : "note this is repeated 4x with different input spaces",

      "name": "lens-correction-0",
      "transform": { "path": "/lensStitchPipeline/lenscorrected/transform", "type": "displacement_field" },
      "type": "inverse_of",
      "input_space": "/raw/tile-0",
      "output_space": "lens-corrected-0"
    },
    {
      "comments" : "note this is repeated 4x with different input spaces",

      "name": "lens-correction-1",
      "transform": { "path": "/lensStitchPipeline/lenscorrected/transform", "type": "displacement_field" },
      "type": "inverse_of",
      "input_space": "/raw/tile-1",
      "output_space": "lens-corrected-1"
    },
    {
      "comments" : "note this is repeated 4x with different input spaces",

      "name": "lens-correction-2",
      "transform": { "path": "/lensStitchPipeline/lenscorrected/transform", "type": "displacement_field" },
      "type": "inverse_of",
      "input_space": "/raw/tile-2",
      "output_space": "lens-corrected-2"
    },
    {
      "comments" : "note this is repeated 4x with different input spaces",

      "name": "lens-correction-3",
      "transform": { "path": "/lensStitchPipeline/lenscorrected/transform", "type": "displacement_field" },
      "type": "inverse_of",
      "input_space": "/raw/tile-3",
      "output_space": "lens-corrected-3"
    },
    {
      "name": "tile-0-stitch",
      "type": "translation",
      "translation": [ -50, -50, 0 ],
      "input_space": "lens-corrected-0",
      "output_space": "stitched"
    },
    {
      "name": "tile-1-stitch",
      "type": "translation",
      "translation": [ -50, 50, 0],
      "input_space": "lens-corrected-1",
      "output_space": "stitched"
    },
    {
      "name": "tile-2-stitch",
      "type": "translation",
      "translation": [ 50, -50, 0 ],
      "input_space": "lens-corrected-2",
      "output_space": "stitched"
    },
    {
      "name": "tile-3-stitch",
      "type": "translation",
      "translation": [ 50, 50, 0 ],
      "input_space": "lens-corrected-3",
      "output_space": "stitched"
    }
  ]
}

```

</details>

<details>

<summary><b>Idea 3: separate transformations and graph</b></summary>

```json
{
  "conclusion" : "This is interesting. Is adding a new type of object worth not repeating yourself?",
  "comments" : "reuse transform objects in a separate graph structure",

  "transformations" : [
    {
      "comments" : "all of these are referenced below"
    },
    {
      "name": "lens-correction",
      "transform": { "path": "/lensStitchPipeline/lenscorrected/transform", "type": "displacement_field" },
      "type": "inverse_of"
    },
    { "name": "tile-0-stitch", "type": "translation", "translation": [ -50, -50, 0 ] },
    { "name": "tile-1-stitch", "type": "translation", "translation": [ -50,  50, 0 ] },
    { "name": "tile-2-stitch", "type": "translation", "translation": [  50, -50, 0 ] },
    { "name": "tile-3-stitch", "type": "translation", "translation": [  50,  50, 0 ] }
  ],
  "graph" : {

      "comment" : "notice the first four edges all reference the same transform, but use it for different input / output spaces",

      "edges" : [
        { "name": "lens-correct", "input_space" : "/raw/tile-0", "output_space": "lens-corrected-0" },
        { "name": "lens-correct", "input_space" : "/raw/tile-1", "output_space": "lens-corrected-1" },
        { "name": "lens-correct", "input_space" : "/raw/tile-2", "output_space": "lens-corrected-2" },
        { "name": "lens-correct", "input_space" : "/raw/tile-3", "output_space": "lens-corrected-3" },
        { "name": "tile-0-stitch", "input_space": "lens-corrected-0", "output_space": "stitched" },
        { "name": "tile-1-stitch", "input_space": "lens-corrected-1", "output_space": "stitched" },
        { "name": "tile-2-stitch", "input_space": "lens-corrected-2", "output_space": "stitched" },
        { "name": "tile-3-stitch", "input_space": "lens-corrected-3", "output_space": "stitched" }
      ],

      "spaces": [
        { "name": "/raw/tile-0", "comment" : "default axes, won't usually be explicitly defined" },
        { "name": "/raw/tile-1", "comment" : "default axes, won't usually be explicitly defined" },
        { "name": "/raw/tile-2", "comment" : "default axes, won't usually be explicitly defined" },
        { "name": "/raw/tile-3", "comment" : "default axes, won't usually be explicitly defined" },
        {
          "name": "lens-corrected-0",
          "axes": [
            { "type": "space", "label": "x", "unit": "pixel", "discrete": false },
            { "type": "space", "label": "y", "unit": "pixel", "discrete": false },
            { "type": "space", "label": "z", "unit": "pixel", "discrete": false }
          ]
        },
        {
          "name": "lens-corrected-1",
          "axes": [
            { "type": "space", "label": "x", "unit": "pixel", "discrete": false },
            { "type": "space", "label": "y", "unit": "pixel", "discrete": false },
            { "type": "space", "label": "z", "unit": "pixel", "discrete": false }
          ]
        },
        {
          "name": "lens-corrected-2",
          "axes": [
            { "type": "space", "label": "x", "unit": "pixel", "discrete": false },
            { "type": "space", "label": "y", "unit": "pixel", "discrete": false },
            { "type": "space", "label": "z", "unit": "pixel", "discrete": false }
          ]
        },
        {
          "name": "lens-corrected-3",
          "axes": [
            { "type": "space", "label": "x", "unit": "pixel", "discrete": false },
            { "type": "space", "label": "y", "unit": "pixel", "discrete": false },
            { "type": "space", "label": "z", "unit": "pixel", "discrete": false }
          ]
        },
        {
          "name": "stitched",
          "axes": [
            { "type": "space", "label": "x", "unit": "pixel", "discrete": false },
            { "type": "space", "label": "y", "unit": "pixel", "discrete": false },
            { "type": "space", "label": "z", "unit": "pixel", "discrete": false }
          ]
        }
      ]
  }
}
```

</details>

## Expectations for implementations 

"ct" : "coordinate transformation"
"pt" : a point

### Point

A point is a collection of numeric coordinates, where a coordinate is a position of that point along a
particular dimension.

An array can define a point p:

```json
[39.1, -77.4]
```

In this case we refer to the dimensions of the point by their index. Using zero-based indexing, we say:
"for point p, the coordinate of dimension 0 is 39.1".

An axis is a dimension with additional information (type, unit, discrete).
And a space is a collection of axes with a name:

```json
{
    "name" : "surface of the earth",
    "axes" : {
        {"name" : "lat", "type" : "space", "unit" : "radian" },
        {"name" : "lon", "type" : "space", "unit" : "radian" }
    }
}
```

Given an ordered set of axes (which a space has), we associate indexes of each dimension with an axis, and each
axis has a name. In this case, dimension 0 corresponds to the "lat" axis, and dimension 1 corresponds to the
"lon" axis. These names allow us to define the same point as above using those names:

```json
{ "lat" : 39.1, "lon" : -77.4 }
```

and order that the names

```json
{ "lon" : -77.4, "lat" : 39.1 }
```

This useful idea is a main motivation behind [xarray](https://docs.xarray.dev/en/stable/getting-started-guide/why-xarray.html#what-labels-enable).

Implementations of transformations should accept as input points represented as ordered lists or as structured objects.
Implementations SHOULD be able to provide outputs as either lists or as objects.

### Valid inputs and outputs

Desiderata:

* (1) Transformations with input dimension N may be applied to points with dimension >= N
  * (1a) Any dimensions an input point that is transformed and are not passed  MUST be returned, unchaged in the output.

These will be useful for applying transforms to subsets using sequences, for example.

#### List point 

If the input coordinates are ordered (list point):
* The transformation definition no not need input space or axes

If a ct has input dimensionality N, implementations should apply it to any list-point with dimension N or
larger. If `dim(pt) > N`, then the first N dimensions of pt MUST be used as the inputs to ct.

Implementations should be able to provide transformation outputs as list points.
If the ct has output dimensionality M, the transformations output MUST appear the first M dimensions of its
outputs MUST contain the outputs.

<details>

<summary>example 1 (valid)</summary>

```
ct = {"scale":[ 3, 4 ], "type":"scale"} // no input or output axes need be specified
pt = [5, 6] 
ct( pt ) // MUST return [15, 24]
```

</details>

<details>

<summary>example 2 (valid)</summary>

```
ct = {"scale":[ 3, 4 ], "input": ["i", "j"], "type":"scale"}
pt = [ 5, 6 ]
ct( pt ) // MUST return [15,24] 
```

valid, assumes coordinates in list appear in the same order as inputs

</details>


<details>

<summary>example 3 (valid)</summary>

```
ct = {"scale":[ 3, 4 ], "input": ["i","j"], "output":["x", "y"], "type":"scale"}
pt = [5, 6]
ct(pt) // MUST return {"x":15, "y":24} or [15, 24] depending on API
```

</details>


<details>

<summary>example 4 (invalid)</summary>

```
ct = {"scale":[ 3, 4 ], "type":"scale"}
pt = [ 5 ]
ct( pt ) // error
```

error because the point is 1D, but the scale requires 2D inputs.

</details>


#### Structured points

If the input coordinates are structured (object point):
* Transforms can be applied to points whose axes are a super-set of the transforms axes.

<details>

<summary>example 1 (valid)</summary>

```
ct = {"scale":[ 3, 4 ], "input" : ["0", "1"], "output" : ["x", "y"], "type":"scale"}
pt = { "0":5, "1":6 }
ct( pt ) // MUST return {"x":15, "y":24} or [15,24] depending on API
```

</details>

<details>

<summary>example 2 (valid)</summary>

```
ct = {"scale":[ 3, 4 ], "input" : ["0", "1"], "output" : ["x", "y"], "type":"scale"}
pt = { "0":5, "1":6, "2":7, "3":8, "4":9 }
ct( pt ) // MUST return { "x":15, "y":24, "2":7, "3":8, "4":9 } or [15,24] as API requests
```

</details>



<details>

<summary>example 3 (invalid)</summary>

```
ct = {"scale":[ 3, 4 ], "input" : ["a", "1"], "output" : ["x", "y"], "type":"scale"}
pt = { "0":5, "1":6 }
ct( pt ) // error
```

error, because ct requires input axis "a". pt does not define a position for "a".

</details>


<details>

<summary>example 4 (invalid)</summary>

```
ct = {"scale":[ 3, 4 ], "output" : ["x", "y"], "type":"scale"}
pt = { "0":5, "1":6, "2":7, "3":8, "4":9 }
ct( pt ) // invalid
```

This is invalid because it is unclear which axes of the point object should be used as inputs to ct

</details>


### Permutations

A permutation is a transformations that changes the order of dimensions,
and as such are only relevant for the list representations of
coordinates. It is important to be able to represent them.

To represent a permutation, an `identity` transformation should be used with 
input and output lists that contain the same array names, but permuted in the desired way.
This effectively defines a "new" space, which contains the same axis, but orders them differently.


<details>

<summary>example</summary>

```
ct = {"type" : "identity", "input" : ["x", "y"], "output" : ["y", "x"]}
pt = [0,1]
ct( pt ) // returns [1,0] if api requests a list
```

</details>

<details>

<summary>example 2</summary>

one can explicitly define the permuted spaces if they need to be referenced.

```
[
{
    "name" : "xySpace",
    "axes" : [
        {"name":"x", "type":"space"},
        {"name":"y", "type":"space"},
    ]
},
{
    "name" : "permutedSpace",
    "axes" : [
        {"name":"y", "type":"space"},
        {"name":"x", "type":"space"},
    ]
},
]
```

```
ct = {"type" : "identity", "input" : "xySpace", "output" : "permutedSpace"}
pt = [0,1]
ct( pt ) // returns [1,0] if api requests a list
```

</details>



### Sequences

#### Desiratum 1 : omit inner inputs / outputs

Inputs / outputs for transforms in a sequence may be omitted in simple cases.

For input or output to be omittied:
* The first transformation in the sequence MUST have as many inputs as the total transformation
* or the first transformation MUST have input dim N and affects only the first N dimensions


<details>

<summary>example 1</summary>

```json
{
    "transformations" : [
        { "scale": [ 2, 3, 4 ], "type" : "scale" },
        { "translation": [ 10, 20, 30 ], "type" : "translation" }
    ],
    "type" : "sequence",
    "input" : ["i", "j", "k"],
    "output" : ["x", "y", "z"]
}
```

describes the functions:

```
x = (2*i) + 10
y = (3*j) + 20
z = (4*k) + 30
```

</details>


<details>

<summary>example 2</summary>

```json
{
    "name" : "ct",
    "transformations" : [
        { "name":"s", "scale": [ 2, 3 ], "type" : "scale" },
        { "name":"t",  "translation": [ 0, 20, 30 ], "type" : "translation" }
    ],
    "type" : "sequence",
    "input" : ["i", "j", "k"],
    "output" : ["x", "y", "z"]
}
```

describes the functions:

```
x = (2 * i)
y = (3 * j) + 20
z = k + 30
```

This is made possible by desideratum (1) because:

```
s([i,j,k]) = [2*i, 3*j, k]
```

</details>


#### Desiratum 2 : handling of axes with the same name

Axes in two different spaces may have the same name.

* There's nothing to think about if no transformation (or path of transformations) connects the spaces.
* If a transformation connects the spaces, in simple cases (i.e. not sequences) it's easy too
* If a transformation connects the spaces using a sequence then:
  * the sequence MUST refer to the spaces by name (not as axis lists)
  * inner transforms' inputs refer to the axis of the sequences input space
  * inner transforms' outputs refer to the axis of the sequences output space
  * if an axis whose name exists in both input and output space is BOTH not listed among the `inputs` of the transformations AND
    not listed among the `outputs` of the transformatios, then it it understood to be mapped through the identity.


<details>

<summary>shared axis name, easy case </summary>

```json
{
"spaces" : [
    {
        "name" : "xy1",
        "axes" : [ {"name":"x", "type":"space"}, {"name":"y", "type":"space"}, ]
    },
    {
        "name" : "xy2",
        "axes" : [ {"name":"x", "type":"space"}, {"name":"y", "type":"space"}, ]
    }
],
"transformations" : [
    { "name":"s", "scale": [ 2, 3 ], "type" : "scale",
      "input" : "xy1",
      "output" : "xy2"
    },
]
}
```

describes the functions:

```
x_{xy2} = 2 * x_{xy1}
y_{xy2} = 3 * y_{xy1}
```

</details>


<details>

<summary>shared axis name, inferred case </summary>

```json
{
"spaces" : [
    {
        "name" : "xy1",
        "axes" : [ {"name":"x", "type":"space"}, {"name":"y", "type":"space"}, ]
    },
    {
        "name" : "xy2",
        "axes" : [ {"name":"x", "type":"space"}, {"name":"y", "type":"space"}, ]
    }
],
"transformations" : [
    {
        "name" : "ct",
        "transformations" : [
            { "scale": [ 3 ], "type" : "scale", "input": ["y"], "output":["y"] },
        ],
        "type" : "sequence",
        "input" : "xy1",
        "output" : "xy2"
    }
]
}
```

describes the functions:

```
x_{xy2} = x_{xy1}
y_{xy2} = 3 * y_{xy1}
```

In this case its clear thte the scale's input `"y"` refers to `"xy1"` space
and its output `"y"` refers to `"xy2"` space because the scale
is part of a sequence with input `"xy1"` and output `"xy2"`.

Note, if the scale applied to "x" only, then the sequence would not 
be needed, due to Desiratum 1.

</details>


<details>

<summary>shared axis name, invalid</summary>

```json
{
"spaces" : [
    {
        "name" : "xy1",
        "axes" : [ {"name":"x", "type":"space"}, {"name":"y", "type":"space"}, ]
    },
    {
        "name" : "xy2",
        "axes" : [ {"name":"x", "type":"space"}, {"name":"y", "type":"space"}, ]
    }
],
"transformations" : [
    {
        "name" : "ct",
        "transformations" : [
            { "scale": [ 3 ], "type" : "scale", "input": ["x"], "output":["y"] },
        ],
        "type" : "sequence",
        "input" : "xy1",
        "output" : "xy2"
    }
]
}
```

Invalid, because every the axis x for the output space is undefined,
and we can't infer that it comes from axis x of the input, because that
axis appears in the transformation list.


</details>


#### Desiratum 3 : subspaces 

We want to be able to define transformations that work on subsets of the
axes. This is possible with a sequence given the rules above.

See the [Subspaces ](https://github.com/bogovicj/ngff/wiki/Subspaces)
for brainstorming related to this point.

<details>

<summary>asssuming existence of these spaces</summary>

```json
"spaces" : [
  { 
    "name" : "ijk",
    "axes" : [
      {"name" : "i", "type" : "space" },
      {"name" : "j", "type" : "space" },
      {"name" : "k", "type" : "space" }
    ]
  },
  { 
    "name" : "xyz",
    "axes" : [
      {"name" : "x", "type" : "space" },
      {"name" : "y", "type" : "space" },
      {"name" : "z", "type" : "space" }
    ]
  }
]
```


</details>

<details>

<summary>all axes defined valid</summary>

```json
{
"type" : "sequence",
"transformations" : [
  { "inputAxes" : ["i"], "outputAxes" : ["x"], "scale" : [2] },
  { "inputAxes" : ["j"], "outputAxes" : ["y"], "scale" : [3] },
  { "inputAxes" : ["k"], "outputAxes" : ["z"], "scale" : [4] },
],
"inputSpace" : "ijk",
"outputSpace" : "xyz"
}
```

describes

```
x = 2*i
y = 3*j
z = 4*k
```

</details>

<details>

<summary>using identity valid</summary>

```json
{
"type" : "sequence",
"transformations" : [
  { "inputAxes" : ["i", "j"], "outputAxes" : ["x", "y"], "type" : "identity" },
  { "inputAxes" : ["k"], "outputAxes" : ["z"], "scale" : [4] },
],
"inputSpace" : "ijk",
"outputSpace" : "xyz"
}
```

describes

```
x =   i
y =   j
z = 4*k
```

</details>

<details>

<summary>using identity valid</summary>

```json
{
"type" : "sequence",
"transformations" : [
  { "inputAxes" : ["i", "j"], "outputAxes" : ["x", "y"], "type" : "identity" },
  { "inputAxes" : ["k"], "outputAxes" : ["z"], "scale" : [4] },
],
"inputSpace" : "ijk",
"outputSpace" : "xyz"
}
```

describes

```
x =   i
y =   j
z = 4*k
```

</details>

## Links

* [Stories / use cases](https://github.com/ome/ngff/issues/84)
* [Examples](https://github.com/bogovicj/ngff/wiki/Transform-Examples)
* [Hackathon meeting notes 2022-Feb-01](https://hackmd.io/EUK0y-WnQmWl7K14QMzpVg?view)
* https://github.com/saalfeldlab/n5-ij/wiki/Named-Spaces-for-Transformations
* https://github.com/saalfeldlab/n5-ij/wiki/OME-Zarr-hackathon-2022
* https://github.com/ome/ngff/pull/63#discussion_r729998007

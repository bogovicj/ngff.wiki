# Coordinate transforms

## Spaces

[Details here](https://github.com/bogovicj/ngff/blob/coord-transforms/latest/index.bs#L212-L250), in summary:

* A named space is set of named axes
* There is a default space for array data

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


## Links
* [Stories / use cases](https://github.com/ome/ngff/issues/84)
* [Examples](https://github.com/bogovicj/ngff/wiki/Transform-Examples)
* [Hackathon meeting notes 2022-Feb-01](https://hackmd.io/EUK0y-WnQmWl7K14QMzpVg?view)
* https://github.com/saalfeldlab/n5-ij/wiki/Named-Spaces-for-Transformations
* https://github.com/saalfeldlab/n5-ij/wiki/OME-Zarr-hackathon-2022
* https://github.com/ome/ngff/pull/63#discussion_r729998007
# Coordinate transforms

## Spaces

* A named space is set of named axes
* There is a default named space for array data

### Discrete vs continuous

The spec should include some notion of discrete (indexable by integers) vs continuous (indexable by float/double).  This property should correspond to an axis, not a space.

### Examples


```json
{
"name": "array", 
"axes": [{"name": "dim_0"}, {"name": "dim_1"}, {"name": "dim_2"}]
}
```

```json
{
"name": "physical", 
"axes": [
  {"name": "z", "type": "space", "unit": "micrometer"}, 
  {"name": "y", "type": "space", "unit": "micrometer"},
  {"name": "x", "type": "space", "unit": "micrometer"}]
}
```

```json
{
"name": "template", 
"axes": [
  {"name": "template_z", "type": "space", "unit": "micrometer"}, 
  {"name": "template_y", "type": "space", "unit": "micrometer"},
  {"name": "template_x", "type": "space", "unit": "micrometer"}]
}
```

## Transforms

* A transformation's inputs are points in one named space, and its outputs are points in another
  * a transform specifies its input and output spaces
  * dimensionality must match of course
* Transforms must have a unique name

### Dictionary keys

At at this time, I like `input_space` and `output_space`.  It is nice to emphasize that the value corresponding to that key must 
be the name of a space. `input` and `output` feel general, and unambiguous.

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


### Examples

```json
{
"type": "scale",
"scale" : [1.1, 1.1, 2.2],
"name": "to_physical",
"source_space" : "raw",
"destination_space" : "physical"
}
```

```json
{
"type": "displacement_field",
"path" : "registration/transform",
"name": "to_template",
"source_space" : "physical",
"destination_space" : "template"
}
```

## Links
* [Stories / use cases](https://github.com/ome/ngff/issues/84)
* https://github.com/saalfeldlab/n5-ij/wiki/Named-Spaces-for-Transformations
* https://github.com/saalfeldlab/n5-ij/wiki/OME-Zarr-hackathon-2022
* https://github.com/ome/ngff/pull/63#discussion_r729998007
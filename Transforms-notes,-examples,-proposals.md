# Coordinate transforms

## Spaces

* A named space is set of named axes
* There is a default named space for array data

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

## Links
* [Stories / use cases](https://github.com/ome/ngff/issues/84)
* https://github.com/saalfeldlab/n5-ij/wiki/Named-Spaces-for-Transformations
* https://github.com/saalfeldlab/n5-ij/wiki/OME-Zarr-hackathon-2022
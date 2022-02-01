# Transform examples

These examples correspond to those stories / use cases [here](https://github.com/ome/ngff/issues/84).

## Native resolution

A transformation that describes pixel spacing / offset in physical units

### Example 

This transform specification would be appropriate in the metadata for a 3D dataset called "volume".

```json
"space" : {
  "name" : "volume_micrometers",
  "axes" : [
    {"name": "z", "type": "space", "unit": "micrometer"},
    {"name": "y", "type": "space", "unit": "micrometer"},
    {"name": "x", "type": "space", "unit": "micrometer"}
  ]
},
"transformations": [{
  "name": "to_micrometers",
  "type": "scale",
  "scale" : [3.3, 2.2, 1.1],
  "input_space" : "",
  "output_space" : "physical_micrometers"
}]
```

## Crop / cutout

A transformation that describes the relationship of a crop or cutout to a whole.

### Example 1

Assume two 3D datasets exist, one called "volume" (the whole image) and "crop", a subset of volume.
Also assumes "volume_micrometers" space exists.

```json
"space" : {
  "name" : "crop_micrometers",
  "axes" : [
    {"name": "crop-x", "type": "space", "unit": "micrometer"},
    {"name": "crop-y", "type": "space", "unit": "micrometer"},
    {"name": "crop-z", "type": "space", "unit": "micrometer"}
  ]
},
"transformations": [
{
  "name": "to_crop_micrometers",
  "type": "scale",
  "scale" : [3.3, 2.2, 1.1],
  "input_space" : "",
  "output_space" : "crop_micrometers"
},
{
  "name": "crop_um",
  "type": "translation",
  "scale" : [33, 22, 11],
  "input_space" : "crop_micrometers",
  "output_space" : "volume"
}
]
```

To correctly display the crop in the original "volume" space, we need a sequence transforms that take the dataset from "array space" to "volume" space.  In this case, that path is `"" -> crop_micrometers -> volume`, so the the sequence of transforms is would be `["to_crop_micrometers", "crop_um"]`

### Example 2

In example 1 above, the crop translation is given in physical units. It is possible specify the offset in pixel units, like this:

```json
"space" : {
  "name" : "crop_pixels",
  "axes" : [
    {"name": "crop-i", "discrete" : true },
    {"name": "crop-j", "discrete" : true },
    {"name": "crop-k", "discrete" : true },
  ]
},
"transformations": [
{
  "name": "crop_to_micrometers",
  "type": "scale",
  "scale" : [3.3, 2.2, 1.1],
  "input_space" : "crop_px",
  "output_space" : "volume"
},
{
  "name": "crop_offset",
  "type": "translation",
  "scale" : [10, 10, 10],
  "input_space" : "",
  "output_space" : "crop_px"
}
]
```
Just as above, we want a sequence transforms that take the dataset from "array space" to "volume" space.  In this case, that path is `"" -> crop_px -> volume`, so the the sequence of transforms is would be `["crop_offset", "crop_to_micrometers"]`

## Affine registration

In this use case, assume "volume" dataset as in [native-resolution](#native-resolution)
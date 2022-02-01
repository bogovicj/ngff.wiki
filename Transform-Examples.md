# Transform examples

These examples correspond to those stories / use cases [here](https://github.com/ome/ngff/issues/84).

## Basic / "native resolution"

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

### Examples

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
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
  "type": "scale",
  "scale" : [3.3, 2.2, 1.1],
  "name": "to_micrometers",
  "input_space" : "",
  "output_space" : "physical_micrometers"
}]
```
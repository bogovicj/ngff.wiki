A list of transform types.

### Transformation types

| type | fields | description |
|-|-|-|
| `identity` |  | identity transformation, is the default transformation, and may accept inputs of any dimension. |
| `translation` | one of:<br>`number[]:translation`<br>`String`:`path` | translation vector, stored either as a `number[]` (`translation`) or as binary data at a location in this container (`path`). If both are present, `path` is preferred.  length of vector defines number of dimensions |
| `scale` | one of:<br>`number[]:scale`<br>`String`:`path` | scale vector, stored either as a `number[]` (`scale`) or as binary data at a location in this container (`path`). If both are present, `path` is preferred. length of vector defines number of dimensions |
| `affine` | one of:<br>`number[]:affine`<br>`String`:`path` | affine transformation matrix defined as list consisting of n sets of n + 1 scalar numbers, stored either as a `number[]` (`affine`) or as binary data at a location in this container (`path`). If both are present, `path` is preferred. n is number of dimensions |
| `displacement_field` | `String:url`<br>`String:path(null)`<br>`boolean:interleaved(true)` | deformation / displacement field storing one offset for each grid coordinate, `url` points to the data container (e.g. "/field.hdf5" or "/field.tif" and `path` points to the dataset if the container can hold multiple datasets or is empty for single dataset containers |
| `position_field` | `String:url`<br>`String:path(null)`<br>`boolean:interleaved(true)` | position field storing one absolute position for each grid coordinate, `url` points to the data container (e.g. "/field.hdf5" or "/field.tif" and `path` points to the dataset if the container can hold multiple datasets or is empty for single dataset containers |
| `inverse_of` | `Transformation:transformation` | inverse of a transformation |
| `sequence` | `Transformation[]:transformations` | sequence of transformations, an empty sequence is the `identity` |
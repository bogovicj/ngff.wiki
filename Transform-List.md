A list of transform types.

### Must have transformation types

Types of transformations that are essential to support.

| type | fields | description |
|-|-|-|
| `identity` |  | identity transformation, is the default transformation, and may accept inputs of any dimension. |
| `translation` | one of:<br>`number[]:translation`<br>`String`:`path` | translation vector, stored either as a `number[]` (`translation`) or as binary data at a location in this container (`path`). If both are present, `path` is preferred.  length of vector defines number of dimensions |
| `scale` | one of:<br>`number[]:scale`<br>`String`:`path` | scale vector, stored either as a `number[]` (`scale`) or as binary data at a location in this container (`path`). If both are present, `path` is preferred. length of vector defines number of dimensions |
| `affine` | one of:<br>`number[]:affine`<br>`String`:`path` | affine transformation matrix defined as list consisting of n sets of n + 1 scalar numbers, stored either as a `number[]` (`affine`) or as binary data at a location in this container (`path`). If both are present, `path` is preferred. n is number of dimensions |
| `rigid` | one of:<br>`number[]:angles`<br>`String`:`path` | rigid transformation or as binary data at a location in this container (`path`). If both are present, `path` is preferred. n is number of dimensions |
| `displacement_field` | `String:url`<br>`String:path(null)`<br>`boolean:interleaved(true)` | deformation / displacement field storing one offset for each grid coordinate, `url` points to the data container (e.g. "/field.hdf5" or "/field.tif" and `path` points to the dataset if the container can hold multiple datasets or is empty for single dataset containers |
| `position_field` | `String:url`<br>`String:path(null)`<br>`boolean:interleaved(true)` | position field storing one absolute position for each grid coordinate, `url` points to the data container (e.g. "/field.hdf5" or "/field.tif" and `path` points to the dataset if the container can hold multiple datasets or is empty for single dataset containers |
| `inverse_of` | `Transformation:transformation` | inverse of a transformation |
| `coordinates` | `number[]:list` | A list of coordinates. Length of the list must equal |
| `sequence` | `Transformation[]:transformations` | sequence of transformations, an empty sequence is the `identity` |



### Maybe have transformation types

Types of transformations that may be useful to support.

| type | fields | description |
|-|-|-|
| `bijection` | `Transformation:forward` <br> `Transformation:inverse` | two transformations that are each others' inverses |
| `cartesian_to_polar` |  | cartesian to polar coordinates, 2D inputs, 2D outputs |
| `polar_to_cartesian` |  | polar to cartesian coordinates, 2D inputs, 2D outputs |
| `cartesian_to_spherical` |  | cartesian to polar coordinates, 3D inputs, 3D outputs |
| `polar_to_spherical` |  | polar to cartesian coordinates, 3D inputs, 3D outputs |
| `cartesian_to_cylindrical` |  | cartesian to cylindrical coordinates, 3D inputs, 3D outputs |
| `polar_to_cylindrical` |  | cylindrical to cartesian coordinates, 3D inputs, 3D outputs |
| `exp` | `number:base`| exponential |
| `log` | `number:base`| logarithm |
| `gamma` | `number:A` <br> `number:gamma` | the 1d transformation `y = a*x^gamma`  |
| `permutation` | `number[]:permutation` | the value of `permutation` must be an array of integers |


### Details

Some specific considerations for particular transformation types.

#### Rigid

What parametrization should we used?  Sensible choices
* Quaternions
* Rodrigues vector
* axis + angle
* Euler angles
* Tait–Bryan angles

#### Permutation

`permutation` may not be necessary if this construct 

Given the space: 
```json
{ "name" : "orig",
  "axes" : [
    { "name" : "x" },
    { "name" : "y" },
    { "name" : "z" },
  ]
```

a permutation might be achievable by creating a new space with permuted axes:

```json
{ "name" : "permuted",
  "axes" : [
    { "name" : "z" },
    { "name" : "x" },
    { "name" : "y" },
  ]
```
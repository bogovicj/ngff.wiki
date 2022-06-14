A set of functions that can describe transformations in the ome-ngff spec.

Note: these functions are intended to serve as a good implementation of the specification,but rather to describe its functionality

## coordinate systems and points 

A coordinate system is an ordered list of named axes. An axis MUST have a name, but MAY have other properties (e.g. type, unit).
In this document, a coordinate system (cs) will be a list of strings, for example:

```
cs = [ "x", "f(Hz)", "saltiness" ]
```

`cs` is a three-dimensional coordinate system.

Points may be described in two different, but related ways. As lists (1d arrays) of coordinates, or as maps
(dictionaries) from axis names to coordinates. Points can be converted from one representation to another,
given a coordinate system. In this document, the elements of the list and the values of the map MUST be numeric,
but this can be generalized.



## general transformations

A transformation is a function whose input is an list of dimension N and whose output is a list of dimension M.

```
out[M] = f( in[N] )
```

## representation conversion

### `point_list_to_map`

`point_list_to_map` is a function whose inputs are a list and a coordinate system, 
and whose output is the map representation of that point in the given coordinate system.


<details>

<summary>example 1</summary>

```
poist_list_to_map( [1, 2, 3], ['x', 'y', 'z'])
```
returns
```
{x:1, y:2, z:3}
```

</details>

<details>

<summary>example 2</summary>

```

poist_list_to_map( [1, 2, 3], ['z', 'x', 'y'])
```
returns
```
{z:1, x:2, y:3}
```

</details>


### `point_map_to_list`

`point_map_to_list` is a function whose inputs are a map and a coordinate system, 
and whose output is the list representation of that point in the given coordinate system.

<details>

<summary>example 1</summary>

```
poist_map_to_list( {x:1, y:2, z:3}, ['x', 'y', 'z'])
```
returns
```
[1, 2, 3], 
```

</details>

<details>

<summary>example 2</summary>

```
poist_map_to_list( {x:1, y:2, z:3}, ['z', 'x', 'y'])
```
returns
```
[3, 1, 2], 
```

</details>

## basic functions


### `map_by_index`

A function whose inputs is a list, and whose output is the same list.
`my_by_index` is the identity function for lists.

<details>

<summary>example 1</summary>

```
map_by_index( [1, 2, 3] )
```
returns
```
[1, 2]
```

</details>

## relating to the spec

Assume that the *implementations* of transformations operate on lists.



```json
{
    "coordinateSystems" : [
        { "name": "ijk", "axes" : [ "i", "j", "k" ]},
        { "name": "xyz", "axes" : [ "x", "y", "z" ]}
    ],
    "coordinateTransformations" : [
    {
        "input" : "ijk",
        "output" : "xyz",
        "inputAxes" : ["i", "k"],
        "outputAxes" : ["x", "y"],
    } 
    ],
}

```

### Notes

Add a map from axis name to axis name that can implement permutations, like:

```
{ "type" : "map", "map" : { "x" : "i", "y":"j", "z":"k" } }
```

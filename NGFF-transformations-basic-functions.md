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


## basic functions

### `map_by_index`

Is a function whose inputs is a list, and whose output is a list. 


### Notes

Add a map from axis name to axis name that can implement permutations, like:

```
{ "type" : "map", "map" : { "x" : "i", "y":"j", "z":"k" } }
```

A set of functions that can describe transformations in the ome-ngff spec.

Note: these functions are intended to serve as a good implementation of the specification,but rather to describe its functionality

## general transformations

A transformation is a function whose input is an array of dimension N and whose output is an array of dimension M.

```
out[M] = f( in[N] )
```
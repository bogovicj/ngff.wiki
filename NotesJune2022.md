Notes for an in-person discussion at the Janelia Cell Map hackathon June 2022


## Need for `inverseOf`

* Some transformations are not closed-form invertible
* Transformations applied to images need to be "inverse" transformations

`inverseOf` indicates to implementations that this is the situation.

<details>

<summary>for example</summary>

```json
{
  "type" : "inverseOf",
  "transform" : { "type" : "displacementField", "path" : "/dfield" },
  "input" : "src",
  "output" : "tgt"
}
```

indicates that the displacement field moves *points* from "tgt" to "src" space and therefore may be used to transform images from "src" to "tgt" space

</details>


### The alternative

Don't wrap in an `inverseOf`, but flip the input and output space names.  Implementations need to find "inverse" transformations when applying transformations to images. 

<details>

<summary>like this</summary>

```json
{
  "type" : "displacementField",
  "path" : "/dfield",
  "input" : "tgt",
  "output" : "src"
}
```

</details>
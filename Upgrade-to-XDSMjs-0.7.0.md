* No more difference between <code>function</code> and <code>analysis</code> types, use of <code>function</code> is recommended and <code>analysis</code> type is deprecated.
* No difference between <code>mdo</code> and <code>sub-optimization</code> types, use of <code>sub-optimization</code> is recommended as <code>mdo</code> type is deprecated.
* Use of _scn-<id> pattern in the name of an <code>mdo</code> node to specify <code>scn-<id></code> sub XDSM is deprecated, specify the sub XDSM id with the property <code>subxdsm</code>. Example:

``` json
      {
        "type": "sub-optimization_multi",
        "id": "Mdo",
        "name": "DisciplineOptimization_i",
        "subxdsm": "subopt-i"
      }
```
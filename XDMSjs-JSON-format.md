XDSM diagrams are described as follows:

```javascript
{
  <xdsm-id> :
    {
      "nodes": [<node>, ...]
      "edges": [<edge>, ...]
      "workflow": <workflow-struct>
      "optpb": <string>
    },
  ...
}
```
`xdsm-id` : XDSM reference `string`
* It can be used in a node of type `mdo` to reference a sub-xdsm diagram.
* If there is just one xdsm, the structure level `{ xdsm-id:  }` can be omitted.
* If there is an `xdsm-id` key, one named 'root' key must exist as the entry point of the possible nested XDSMs
* If an `xdsm-id` is not referenced in a another xdsm structure the corresponding diagram will not be drawn. 

## Nodes
A node is described with:
```javascript
{
  "id": <string>
  "type": <type>
  "name": <string>
}
```
## Edges
```javascript
{
  "from": <node-id>
  "to": <node-id>
  "name": <string>
}
```
`node-id` has to correspond to a node identifier `string`

## Workflow
The `workflow` structure is a nested structure where
* [A, B, C] corresponds to the serial execution of A, B and C
* [A, [B,C]] corresponds to a loop controlled by A containing the serial execution of B and C
* [A, {"parallel": [B, C]}] corresponds to a loop controlled by A containing the parallel execution of B and C

```javascript
[
  <>, ...
  [node-id, node-id, ...]
  {"parallel"}
]
```
## Optimization Problem description
The `optpb` key exists to pass a description of the optimization problem to be used to be displayed in tooltip-like window when optimization node is clicked (Note: a fixed-width font is used to allow basic formatting).


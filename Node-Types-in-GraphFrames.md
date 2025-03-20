The purpose of this document is to reason through the addition of node types to GraphFrames.

## GraphFrames without Types

As of version 0.8.4 there is no distinction between types of node in GraphFrames. There is support for different edge types using the `relationship` field.

* Node required columns: `id`
* Edge required columns: `src`, `dst`, `relationship`

## GraphFrames with Types

The addition of a [required or optional] `type` field to vertices would work much like `relationships` for edges. 
# Construct Functions
Contain functions for preparing dataset into a graph format.

## construct.get_connection_table
`get_connection_table(dfCorr: pd.core.frame.DataFrame, source: str, target: str, relationship_type: str = None)` -> DataFrame <br/>
> Return connection DataFrame table. <br/>

**Examples:** 

```python
>>> get_connection_table(user_item_df, source='user', target='item', relationship_type='HAS_BOUGHT')
```
|user|item|relationship_type|
|----|----|-----------------|
|user_A|item_A|HAS_BOUGHT|
|user_A|item_C|HAS_BOUGHT|
|user_B|item_A|HAS_BOUGHT|

**Parameters:**
|Parameter|Type|Description|
|---------|----|-----------|
|`dfCorr`|`DataFrame`|DataFrame that contain dataset we want to constructed.|
|`source`|`String`|Source node column title|
|`target`|`String`|Target node column title|
|`relationship_type`|`String`|Relationship type title which will return in `relationship_type` column. Default is `None`<br>(will not return `relationship_type` column.)|

**Output:** DataFrame with `source`, `target`, and `relationship_type` (if specified) columns.

---
## construct.node_indices
`node_indices(dfConn: pd.core.frame.DataFrame, source: str, target: str)`<br/>
> Return 4 dictionaries that map the associated item to index. <br/>

**ℹ️ Note:** This function will be called by `map_to_idx` function.

**Parameters:**
|Parameter|Type|Description|
|---------|----|-----------|
|`dfConn`|`DataFrame`|DataFrame that contain connection between nodes.<br>(Can be constructed from [`get_connection_table`](https://github.com/p4zaa/GraphPrepKit/wiki/_new#get_connection_tabledfcorr-source-str-target-str-relationship_type-str--none))|
|`source`|`String`|Source node column title|
|`target`|`String`|Target node column title|

**Output:**
|Parameter|Type|Description|Example|
|---------|----|-----------|-------|
|`source_to_idx`|`Dictionary`|Map source to associated index.|```{'user_A': 0, 'user_B': 1, 'user_C': 2,}```|
|`target_to_idx`|`Dictionary`|Map target to associated index.|```{'item_A': 0, 'item_B': 1, 'item_C': 2,}```|
|`idx_to_source`|`Dictionary`|Map source index to associated title.|```{0: 'user_A', 1: 'user_B', 2: 'user_C',}```|
|`idx_to_target`|`Dictionary`|Map target index to associated title.|```{0: 'item_A', 1: 'item_B', 2: 'item_C',}```|

---
## construct.map_to_idx
`map_to_idx(dfConn: pd.core.frame.DataFrame, source: str, target: str, graph_type='homo', inplace=False, dropna=True)` -> DataFrame <br/>
> Return Connection table DataFrame that maps `source` and `target` to its associated index.

**Parameters:**
|Parameter|Type|Description|
|---------|----|-----------|
|`dfConn`|`DataFrame`|DataFrame that contain connection between nodes.<br>(Can be constructed from [`get_connection_table`](https://github.com/p4zaa/GraphPrepKit/wiki/_new#get_connection_tabledfcorr-source-str-target-str-relationship_type-str--none))|
|`source`|`String`|Source node column title|
|`target`|`String`|Target node column title|
|`graph_type`|`'homo'`/`'hetero'`|`'homo'`: for a **homogenous graph** in which `source` nodes and `target` nodes are the same type and share the same index numbers.<br>`'hetero'`: for a **heterogeneous graph** in which `source` nodes and `target` nodes are different type and index numbers will count separately.|
|`inplace`|bool: `True`/`False`|If `True` this will apply on the input `dfConn` DataFrame, otherwise will return a copy of it. Default is `False`.|
|`dropna`|bool: `True`/`False`|If `True` this will drop `None` value rows. Default is `True`.|

**Output:** Connection table DataFrame that maps `source` nodes and `target` nodes to associated indexes.
## Umbraco 7.4
```sql
select umbracoNode.text, CmsDataTypePreValues.alias, CmsDataTypePreValues.value 
from CmsDataType
inner join umbracoNode on umbracoNode.Id = cmsDataType.nodeId
inner join CmsDataTypePreValues on CmsDataType.NodeId = CmsDataTypePreValues.dataTypeNodeId
where propertyEditorAlias = 'Umbraco.MultiNodeTreePicker'
order by umbracoNode.text
```
### Content with start item
```json
{
  "type": "content",
  "id": 1462
}
```

### Content with filter
```json
{
  "type": "content",
  "query": "$parent/newsArticle"
}
```
### Media with start node
```json
{
  "type": "media",
  "id": 1471
}
```
## Umbraco 7.6 / 7.13
```sql
select umbracoNode.text, CmsDataTypePreValues.alias, CmsDataTypePreValues.value  
from CmsDataType
inner join umbracoNode on umbracoNode.Id = cmsDataType.nodeId
inner join CmsDataTypePreValues on CmsDataType.NodeId = CmsDataTypePreValues.dataTypeNodeId
where propertyEditorAlias = 'Umbraco.MultiNodeTreePicker2'
order by umbracoNode.text
```
### Content with start item
```json
{
  "type": "content",
  "id": "umb://document/a91f6fead9024d78b422cf2290b18edd"
}
```

### Content with filter
```json
{
  "type": "content",
  "query": "$parent/newsArticle"
}
```
### Media with start node
```json
{
  "type": "media",
  "id": "umb://media/14fde3c7c1794bb9ac4469feca3ad6ce"
}
```
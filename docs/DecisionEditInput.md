# DecisionEditInput

One change a person made to a decision a tool made. For kind study, item is {stub_id, pmid} and before/after are the record\'s place on the curation board ({column_id, column, exclusion_tag_id, exclusion}). For kind analysis, item is {analysis_id, study_id, column, analysis_name, pmid} (the name and the study\'s PMID find the analysis again after its study is cloned) and before/after are {included}. item, before and after are at most 2 KB each.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **string** |  | [default to undefined]
**item** | **{ [key: string]: any; }** |  | [default to undefined]
**before** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**after** | **{ [key: string]: any; }** |  | [default to undefined]
**decided_by** | **string** | the tool whose decision this changes, as provenance.managed.by names it | [optional] [default to undefined]
**note** | **string** | the person\&#39;s reason, if they gave one | [optional] [default to undefined]

## Example

```typescript
import { DecisionEditInput } from './api';

const instance: DecisionEditInput = {
    kind,
    item,
    before,
    after,
    decided_by,
    note,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

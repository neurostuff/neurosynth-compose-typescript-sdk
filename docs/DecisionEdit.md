# DecisionEdit


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **string** |  | [default to undefined]
**item** | **{ [key: string]: any; }** |  | [default to undefined]
**before** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**after** | **{ [key: string]: any; }** |  | [default to undefined]
**decided_by** | **string** | the tool whose decision this changes, as provenance.managed.by names it | [optional] [default to undefined]
**note** | **string** | the person\&#39;s reason, if they gave one | [optional] [default to undefined]
**id** | **number** |  | [optional] [default to undefined]
**project_id** | **string** |  | [optional] [default to undefined]
**user_id** | **string** | who made the edit; served only to that person | [optional] [default to undefined]
**created_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { DecisionEdit } from './api';

const instance: DecisionEdit = {
    kind,
    item,
    before,
    after,
    decided_by,
    note,
    id,
    project_id,
    user_id,
    created_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

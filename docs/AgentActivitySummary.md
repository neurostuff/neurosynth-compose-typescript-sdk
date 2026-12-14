# AgentActivitySummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**record_type** | **string** |  | [optional] [default to undefined]
**record_id** | **string** |  | [optional] [default to undefined]
**writes** | **number** |  | [optional] [default to undefined]
**pushes** | **number** |  | [optional] [default to undefined]
**first** | [**AgentActivityEntry**](AgentActivityEntry.md) |  | [optional] [default to undefined]
**last** | [**AgentActivityEntry**](AgentActivityEntry.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AgentActivitySummary } from './api';

const instance: AgentActivitySummary = {
    record_type,
    record_id,
    writes,
    pushes,
    first,
    last,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

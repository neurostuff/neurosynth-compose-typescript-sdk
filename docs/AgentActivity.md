# AgentActivity


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**at** | **string** |  | [optional] [default to undefined]
**channel** | **string** |  | [optional] [default to undefined]
**agent** | [**AgentDeclared**](AgentDeclared.md) |  | [optional] [default to undefined]
**tool** | [**AgentDeclared**](AgentDeclared.md) |  | [optional] [default to undefined]
**push_id** | **string** |  | [optional] [default to undefined]
**id** | **number** |  | [optional] [default to undefined]
**user_id** | **string** |  | [optional] [default to undefined]
**method** | **string** |  | [optional] [default to undefined]
**path** | **string** |  | [optional] [default to undefined]
**status** | **number** |  | [optional] [default to undefined]
**record_type** | **string** |  | [optional] [default to undefined]
**record_id** | **string** |  | [optional] [default to undefined]
**client_id** | **string** | the Auth0 application of the token (azp) | [optional] [default to undefined]
**actor** | **string** | the on-behalf-of actor (act.sub), e.g. the MCP server | [optional] [default to undefined]
**api_key_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AgentActivity } from './api';

const instance: AgentActivity = {
    at,
    channel,
    agent,
    tool,
    push_id,
    id,
    user_id,
    method,
    path,
    status,
    record_type,
    record_id,
    client_id,
    actor,
    api_key_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

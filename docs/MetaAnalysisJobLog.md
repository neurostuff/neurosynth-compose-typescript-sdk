# MetaAnalysisJobLog


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**timestamp** | **number** | Epoch timestamp, in milliseconds, of the log event. | [optional] [default to undefined]
**message** | **string** | The log event, as a JSON-encoded object: &#x60;message&#x60; is the event name (for example &#x60;workflow.start&#x60;), and the object may also carry &#x60;meta_analysis_id&#x60;, &#x60;result_url&#x60; and &#x60;error&#x60;. No other details of the runner\&#39;s log line are returned. A log line that is only an event name is returned as that name. | [optional] [default to undefined]

## Example

```typescript
import { MetaAnalysisJobLog } from './api';

const instance: MetaAnalysisJobLog = {
    timestamp,
    message,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

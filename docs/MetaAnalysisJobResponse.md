# MetaAnalysisJobResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**job_id** | **string** | Opaque identifier of the job, used to poll &#x60;/meta-analysis-jobs/{job_id}&#x60;. Treat it as an opaque string: its format is not part of the API. | [optional] [default to undefined]
**meta_analysis_id** | **string** | Identifier of the meta-analysis that was submitted. | [optional] [default to undefined]
**status** | **string** | Latest known status of the job, such as SUBMITTED, RUNNING, SUCCEEDED, FAILED, TIMED_OUT or ABORTED. | [optional] [default to undefined]
**status_url** | **string** | Path for polling this job\&#39;s status. | [optional] [default to undefined]
**start_time** | **string** | When the run started. | [optional] [default to undefined]
**stop_time** | **string** | When the run stopped, once it has finished. | [optional] [default to undefined]
**error** | **string** | A message saying why the job did not succeed, when its status is FAILED, TIMED_OUT or ABORTED; null otherwise. | [optional] [default to undefined]
**logs** | [**Array&lt;MetaAnalysisJobLog&gt;**](MetaAnalysisJobLog.md) | Log events of the run, reduced to their event names and the details listed in meta-analysis-job-log. | [optional] [default to undefined]
**created_at** | **string** | When the job was submitted. | [optional] [default to undefined]
**updated_at** | **string** | When the job\&#39;s status was last refreshed. | [optional] [default to undefined]
**stale** | **boolean** | Present and true when the latest status or logs could not be fetched and the last known state is returned instead. | [optional] [default to undefined]

## Example

```typescript
import { MetaAnalysisJobResponse } from './api';

const instance: MetaAnalysisJobResponse = {
    job_id,
    meta_analysis_id,
    status,
    status_url,
    start_time,
    stop_time,
    error,
    logs,
    created_at,
    updated_at,
    stale,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

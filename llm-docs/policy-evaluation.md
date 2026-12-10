# Policy Evaluation

> RUCKUS One API Reference

---


## Criteria Evaluation

*Evaluates criteria against the policies in a policy set and returns the first matching policy.*


*1 endpoint*


### `POST` `/policySets/{policySetId}/evaluationReports`

**Evaluate Criteria**

Evaluates the provided criteria and returns the response of the first matching policy in the specified policy set, or indicates that no match was found. If a policy requires criteria that are not provided in the request, that policy does not match. Criteria that are provided but are not required by a policy are ignored and do not cause a match failure.

operationId: `evaluateReport`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `policySetId` | path | ✓ | `string` | The unique identifier of the policy set to evaluate. |


**Request Body:** `Policy_Evaluation_Evaluation Report V2`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `Session-Timeout` | `integer` |  | The remaining session duration in seconds for an allowed policy. Set by the service; ignored if provided in a request. |
| `_links` | `Policy_Evaluation_Links` |  | Hypermedia links to related resources. Set by the service. |
| `evaluationCriteria` | `array` | ✓ | The complete list of criteria to evaluate against this policy set. |
| `expiresAt` | `string` |  | The expiration time of a blocked policy in ISO 8601 format. Set by the service; ignored if provided in a request. |
| `onMatchResponse` | `string` |  | The response value defined in the matched policy. Set by the service; ignored if provided in a request. |
| `permission` | `string` |  | The permission returned by the policy evaluation. Set by the service; ignored if provided in a request. |
| `policyId` | `string` |  | The unique identifier of the matched policy. Set by the service; ignored if provided in a request, and not set when no policy matched. |
| `policyName` | `string` |  | The name of the matched policy. Set by the service; ignored if provided in a request, and not set when no policy matched. |
| `policyOverrideEnabled` | `boolean` |  | Indicates whether policy override is enabled on the matched policy set. Set by the service; ignored if provided in a request. |
| `policySetId` | `string` |  | The unique identifier of the policy set to evaluate. Ignored when the policy set is specified in the request path. |
| `policyType` | `string` |  | The policy type. In a request, this optional value limits evaluation to policies of this type. In a response, this is the type of the matched policy. RADIUS and DPSK identify RADIUS and DPSK policies. Policies of type UNMATCHED are evaluated regardle |
| `wasMatched` | `boolean` |  | Indicates whether a matching policy was found. Set by the service; ignored if provided in a request. |


**Responses:**

- `200` The policy set was evaluated and the results are returned. → `Policy_Evaluation_Evaluation Report V2`
- `400` The evaluation criteria are invalid. → `Policy_Evaluation_ErrorResource`
- `404` The policy set to evaluate was not found. → `Policy_Evaluation_ErrorResource`
- `409` The date range criteria could not be parsed. → `Policy_Evaluation_ErrorResource`


---



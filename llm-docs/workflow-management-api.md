# Workflow Management API

> RUCKUS One API Reference

---


## Workflow UI

*Manages the UI configuration for the workflow.*


*4 endpoints*


### `DELETE` `/workflows/{workflowId}/uiConfigurations`

**Delete UI Configuration**

Deletes the custom settings on the UI configuration.

operationId: `resetUiConfig`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow whose UI configuration is reset to the defaults. |


**Responses:**

- `202` The request was accepted. The response contains the request ID and the ID of the workflow. → `Workflow_Management_API_AsyncRequestResponse`
- `400` The workflow ID is not a valid UUID. → `Workflow_Management_API_ErrorResource`
- `404` The workflow was not found. → `Workflow_Management_API_ErrorResource`
- `409` The UI configuration cannot be changed because the workflow is not a work in progress. → `Workflow_Management_API_ErrorResource`


---

### `GET` `/workflows/{workflowId}/uiConfigurations`

**Get Workflow's UI Configuration**

Retrieves the UI configuration for the specified workflow.

operationId: `getUiConfiguration`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow whose UI configuration is returned. |


**Responses:**

- `200` The UI configuration of the workflow. Settings that were never set have their default values. → `Workflow_Management_API_UiConfiguration_v1_0`
- `400` The workflow ID is not a valid UUID. → `Workflow_Management_API_ErrorResource`
- `404` The workflow was not found. → `Workflow_Management_API_ErrorResource`


---

### `POST` `/workflows/{workflowId}/uiConfigurations`

**Update Workflows UI Configuration**

Initiates a request that will update the UI configuration of the workflow. Send the settings in the uiConfiguration part, and optionally a background, logo, or icon image file in its own part.

operationId: `createUiConfig`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow whose UI configuration is updated. |


**Request Body:** Yes

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `backgroundImage` | `string` |  | An optional image file of up to 30 MB whose name ends in the lowercase extension jpg, jpeg, or png. The image is used as the page background. |
| `iconImage` | `string` |  | An optional image file of up to 30 MB whose name ends in the lowercase extension jpg, jpeg, or png. The image is shown as the browser icon. |
| `logoImage` | `string` |  | An optional image file of up to 30 MB whose name ends in the lowercase extension jpg, jpeg, or png. The image is shown as the logo. |
| `uiConfiguration` | `Workflow_Management_API_UiConfiguration_v1_0` | ✓ |  |


**Responses:**

- `202` The request was accepted. The response contains the request ID and the ID of the workflow. → `Workflow_Management_API_AsyncRequestResponse`
- `400` The workflow ID is not a valid UUID, the UI configuration is not valid, or an image file does not have a supported extension. → `Workflow_Management_API_ErrorResource`
- `404` The workflow was not found. → `Workflow_Management_API_ErrorResource`
- `409` The UI configuration cannot be changed because the workflow is not a work in progress. → `Workflow_Management_API_ErrorResource`


---

### `GET` `/workflows/{workflowId}/uiConfigurations/{imageType}`

**Get UI Configuration's Image**

Returns the URL of one image of the UI configuration of the workflow, selected by the image type.

operationId: `getImageFile`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow that owns the image. |
| `imageType` | path | ✓ | `string` | The image to return. The first listed value selects the page background, the second selects the logo, and the third selects the browser icon. Send one of the listed values exactly as shown. |


**Responses:**

- `200` The URL of the requested image file. → `Workflow_Management_API_UiConfigImage_v1_0`
- `400` The workflow ID is not a valid UUID, or the image type is not one of the accepted values. → `Workflow_Management_API_ErrorResource`
- `404` The workflow was not found, or it has no image of this type. → `Workflow_Management_API_ErrorResource`


---



## Workflows

*Creates, retrieves, updates, deletes, clones, and references workflows, and publishes them.*


*11 endpoints*


### `POST` `/workflows`

**Create Workflow**

Creates a new workflow with the specified configuration and automatically initializes it with start and end steps. This operation accepts a workflow data object containing the workflow name, description, network restrictions (allowedIps/disAllowedIps), and publication details. The workflow is created in 'WORK_IN_PROGRESS' status by default, and start/end steps are automatically generated. The operation is asynchronous and returns a request ID for tracking the creation process. Required fields in

operationId: `createWorkflow`


**Request Body:** `Workflow_Management_API_Workflow_v1_0`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `_links` | `Workflow_Management_API_Links` |  | Hypermedia links to related resources. Set by the service. |
| `allowedIps` | `array` |  | The IPv4 or IPv6 addresses that are permitted to access this workflow. A query filter on allowedIps accepts only one address. |
| `description` | `string` |  | The description of a workflow. |
| `disAllowedIps` | `array` |  | The IPv4 or IPv6 addresses that are not permitted to access this workflow. A query filter on disAllowedIps accepts only one address. |
| `id` | `string` |  | The unique ID for this workflow. |
| `name` | `string` | ✓ | The name of the workflow. |
| `publishedChildren` | `boolean` |  | Indicates that there is a published workflow that is a child of this workflow. |
| `publishedDetails` | `Workflow_Management_API_PublishedDetails_v1_0` |  | The publication details of the workflow. A response shows the version and the publication status. A create request may leave this property out, or set the status to WORK_IN_PROGRESS; a status of PUBLISHED or RETIRED is rejected with a 409 error. In a |
| `startStepId` | `string` |  | The ID of the start step for this workflow. The service creates the start step with the workflow. |
| `status` | `string` |  | The validation status of the workflow. |
| `statusReasons` | `array` |  | The set of reasons for an invalid status. This will be empty if the workflow is valid. |


**Responses:**

- `202` The request was accepted. The response contains the request ID and the ID of the new workflow. → `Workflow_Management_API_AsyncRequestResponse`
- `400` The request body is not valid: for example, the name is empty or an IP address is not valid. → `Workflow_Management_API_ErrorResource`
- `409` The workflow cannot be created: the account has reached the maximum number of workflows, another workflow already has the name, or publishedDetails.status is PUBLISHED or RETIRED. → `Workflow_Management_API_ErrorResource`


---

### `POST` `/workflows/query`

**Get Current Workflows**

Retrieves the workflows that are a work in progress and match the query.

operationId: `queryForWorkflows`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `excludeContent` | query |  | `boolean` | When true, the response has an empty content list, and its paging holds only the total count of matching workflows. |


**Request Body:** `Workflow_Management_API_WorkflowQueryData_v1_0`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `filters` | `object` |  | The filters to apply to the workflows, as an object with one property per filter. A result must match every filter. When filters is omitted or empty, no filter is applied and the operation returns everything in its scope. Only these keys are supporte |
| `page` | `integer` |  | The page number to return. Page numbers start at 0. |
| `pageSize` | `integer` |  | The number of items to return on the page, from 1 to 2000. A value outside that range is rejected with a 400 error. |
| `sortField` | `string` |  | The field to sort the workflows by. It is required when sortOrder is set: a request with sortOrder and no sortField is rejected with a 400 error. It is ignored when sortOrder is not set. |
| `sortOrder` | `string` |  | The sort order of the applied query. When omitted, the results are not sorted and sortField is ignored. When set, sortField is required. |


**Responses:**

- `200` The requested page of matching workflows, with the paging details. When excludeContent is true, the content list is empty and paging.totalCount holds the number of matching workflows. → `Workflow_Management_API_PagedResponseResourceWorkflow_v1_0`
- `400` The query is not valid: the page or page size is out of range, the sort field does not exist, or sortOrder is set without a sortField. → `Workflow_Management_API_ErrorResource`


---

### `DELETE` `/workflows/{workflowId}`

**Delete Workflow**

Starts the deletion of the workflow. If the workflow is a work in progress, the service also deletes all of its published and retired versions.

operationId: `deleteWorkflow`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow to delete. |


**Responses:**

- `202` The request was accepted. The response contains the request ID and the ID of the deleted workflow. → `Workflow_Management_API_AsyncRequestResponse`
- `204` The workflow does not exist, so nothing was deleted.
- `400` An ID in the path is not a valid UUID. → `Workflow_Management_API_ErrorResource`
- `409` The workflow cannot be deleted because it has assignments or another workflow references it. → `Workflow_Management_API_ErrorResource`


---

### `GET` `/workflows/{workflowId}`

**Get Workflow**

Retrieves the requested workflow by ID.

operationId: `getWorkflowById`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow to retrieve. |


**Responses:**

- `200` The requested workflow. → `Workflow_Management_API_Workflow_v1_0`
- `400` The workflow ID is not a valid UUID. → `Workflow_Management_API_ErrorResource`
- `404` The workflow was not found. → `Workflow_Management_API_ErrorResource`


---

### `PATCH` `/workflows/{workflowId}`

**Update a Workflow**

Updates an existing workflow with new configuration values including name, description, network restrictions (allowedIps/disAllowedIps), and publication status. This operation supports partial updates where only provided fields are modified. The workflow can be updated in 'WORK_IN_PROGRESS' status, and publication status can be changed to 'VALIDATE' (for validation only) or 'PUBLISHED' (to publish the workflow). Once published, a workflow cannot be modified except for publication status changes.

operationId: `updateWorkflow`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow to update. |


**Request Body:** `Workflow_Management_API_Workflow_v1_0`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `_links` | `Workflow_Management_API_Links` |  | Hypermedia links to related resources. Set by the service. |
| `allowedIps` | `array` |  | The IPv4 or IPv6 addresses that are permitted to access this workflow. A query filter on allowedIps accepts only one address. |
| `description` | `string` |  | The description of a workflow. |
| `disAllowedIps` | `array` |  | The IPv4 or IPv6 addresses that are not permitted to access this workflow. A query filter on disAllowedIps accepts only one address. |
| `id` | `string` |  | The unique ID for this workflow. |
| `name` | `string` | ✓ | The name of the workflow. |
| `publishedChildren` | `boolean` |  | Indicates that there is a published workflow that is a child of this workflow. |
| `publishedDetails` | `Workflow_Management_API_PublishedDetails_v1_0` |  | The publication details of the workflow. A response shows the version and the publication status. A create request may leave this property out, or set the status to WORK_IN_PROGRESS; a status of PUBLISHED or RETIRED is rejected with a 409 error. In a |
| `startStepId` | `string` |  | The ID of the start step for this workflow. The service creates the start step with the workflow. |
| `status` | `string` |  | The validation status of the workflow. |
| `statusReasons` | `array` |  | The set of reasons for an invalid status. This will be empty if the workflow is valid. |


**Responses:**

- `200` The request set publishedDetails.status to VALIDATE and the workflow can be published. Nothing was changed, and the response has no body.
- `202` The request was accepted. The response contains the request ID and the ID of the affected workflow. When the request publishes a workflow that is a work in progress, this is the ID of the new published version. → `Workflow_Management_API_AsyncRequestResponse`
- `204` The workflow is already published, so nothing was changed.
- `400` The workflow ID is not a valid UUID, or the request body is not valid: for example, an IP address is not valid. → `Workflow_Management_API_ErrorResource`
- `404` The workflow was not found. → `Workflow_Management_API_ErrorResource`
- `409` The workflow cannot be updated: it is not a work in progress, another workflow already has the new name, or publishedDetails.status is VALIDATE or PUBLISHED and the workflow is not valid, for example because it has only the default steps. → `Workflow_Management_API_ErrorResource`


---

### `POST` `/workflows/{workflowId}/referencedWorkflows/query`

**Get Referencing Workflows**

Retrieves workflows that reference the specified workflow as an external workflow reference.

operationId: `queryForReferencingWorkflows`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the referenced workflow whose referencing workflows are returned. |
| `excludeContent` | query |  | `boolean` | When true, the response has an empty content list, and its paging holds only the total count of matching workflows. |


**Request Body:** `Workflow_Management_API_WorkflowQueryData_v1_0`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `filters` | `object` |  | The filters to apply to the workflows, as an object with one property per filter. A result must match every filter. When filters is omitted or empty, no filter is applied and the operation returns everything in its scope. Only these keys are supporte |
| `page` | `integer` |  | The page number to return. Page numbers start at 0. |
| `pageSize` | `integer` |  | The number of items to return on the page, from 1 to 2000. A value outside that range is rejected with a 400 error. |
| `sortField` | `string` |  | The field to sort the workflows by. It is required when sortOrder is set: a request with sortOrder and no sortField is rejected with a 400 error. It is ignored when sortOrder is not set. |
| `sortOrder` | `string` |  | The sort order of the applied query. When omitted, the results are not sorted and sortField is ignored. When set, sortField is required. |


**Responses:**

- `200` The requested page of matching workflows, with the paging details. When excludeContent is true, the content list is empty and paging.totalCount holds the number of matching workflows. → `Workflow_Management_API_PagedResponseResourceWorkflow_v1_0`
- `400` The workflow ID is not a valid UUID, or the query is not valid: the page or page size is out of range, the sort field does not exist, or sortOrder is set without a sortField. → `Workflow_Management_API_ErrorResource`
- `401` The account does not have the workflow reference feature. → `Workflow_Management_API_ErrorResource`
- `404` The workflow was not found. → `Workflow_Management_API_ErrorResource`


---

### `POST` `/workflows/{workflowId}/steps/{stepId}/nextSteps/workflows/{referencedWorkflowId}`

**Clone Workflow Steps Into Workflow**

Copies the steps of another workflow into this workflow, after the specified step. The copies become ordinary steps of this workflow, so the workflow does not keep a link to the workflow they were copied from. To link to another workflow instead of copying its steps, use the operation that adds a workflow reference step. The two workflows must be different, the specified step cannot be a split step, and the workflow to copy must have more than the default start and end steps. The operation is as

operationId: `nestedCloneWorkflow`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow that receives the copied steps. |
| `stepId` | path | ✓ | `string` | The ID of the step that the copied steps follow. |
| `referencedWorkflowId` | path | ✓ | `string` | The ID of the workflow whose steps are copied. |


**Responses:**

- `202` The request was accepted. The response contains the request ID and the ID of the parent workflow. → `Workflow_Management_API_AsyncRequestResponse`
- `400` An ID in the path is not a valid UUID, or the step is a split step, which cannot receive copied steps. → `Workflow_Management_API_ErrorResource`
- `401` The account does not have the workflow template feature. → `Workflow_Management_API_ErrorResource`
- `404` The workflow or the workflow to copy was not found. → `Workflow_Management_API_ErrorResource`
- `409` The steps cannot be copied: the two workflows are the same, the workflow to copy has only the default start and end steps, or the combined workflows would have more steps, split steps, or split options than the maximum. → `Workflow_Management_API_ErrorResource`


---

### `PUT` `/workflows/{workflowId}/steps/{stepId}/nextSteps/workflows/{referencedWorkflowId}`

**Reference Step to Another Workflow**

Creates an external workflow reference step after the specified step in a workflow. The referenced workflow is linked by reference only; its steps are not copied into the parent workflow. The workflow cannot reference itself and the referenced workflow must exist, contain more than the default start/end steps, and must not have disconnected steps; only one level of references is supported (the parent cannot already be referenced by another workflow, and the referenced workflow cannot contain its

operationId: `referenceStepToWorkflow`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the parent workflow being edited. |
| `stepId` | path | ✓ | `string` | The ID of the step that the reference step follows. |
| `referencedWorkflowId` | path | ✓ | `string` | The ID of the workflow to reference. |


**Responses:**

- `202` The request was accepted. The response contains the request ID and the ID of the parent workflow. → `Workflow_Management_API_AsyncRequestResponse`
- `400` An ID in the path is not a valid UUID, or the step is a split step, which cannot have a workflow reference. → `Workflow_Management_API_ErrorResource`
- `401` The account does not have the workflow reference feature. → `Workflow_Management_API_ErrorResource`
- `404` The workflow or the referenced workflow was not found. → `Workflow_Management_API_ErrorResource`
- `409` The reference cannot be added: the parent workflow is not a work in progress, a workflow cannot reference itself, the referenced workflow has only the default start and end steps, has disconnected steps, or has references of its own, another workflow references the parent workflow, the parent workflow already references the referenced workflow, or the combined workflows would have more steps, split steps, or split options than the maximum. → `Workflow_Management_API_ErrorResource`


---

### `PUT` `/workflows/{workflowId}/steps/{stepId}/splitOptions/{optionId}/nextSteps/workflows/{referencedWorkflowId}`

**Reference Split Option to Another Workflow**

Creates an external workflow reference step after the specified split option in a workflow. This links a branch path to another workflow by reference without cloning its steps. The workflow cannot reference itself and the referenced workflow must exist, contain more than the default start/end steps, and must not have disconnected steps; only one level of references is supported (the parent cannot already be referenced by another workflow, and the referenced workflow cannot contain its own refere

operationId: `referenceSplitOptionToWorkflow`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the parent workflow being edited. |
| `stepId` | path | ✓ | `string` | The ID of the split step that owns the split option. |
| `optionId` | path | ✓ | `string` | The ID of the split option that the reference step follows. |
| `referencedWorkflowId` | path | ✓ | `string` | The ID of the workflow to reference. |


**Responses:**

- `202` The request was accepted. The response contains the request ID and the ID of the parent workflow. → `Workflow_Management_API_AsyncRequestResponse`
- `400` An ID in the path is not a valid UUID. → `Workflow_Management_API_ErrorResource`
- `401` The account does not have the workflow reference feature or the split steps feature. → `Workflow_Management_API_ErrorResource`
- `404` The workflow, the referenced workflow, or the split option was not found. → `Workflow_Management_API_ErrorResource`
- `409` The reference cannot be added: the parent workflow is not a work in progress, a workflow cannot reference itself, the referenced workflow has only the default start and end steps, has disconnected steps, or has references of its own, another workflow references the parent workflow, the parent workflow already references the referenced workflow, or the combined workflows would have more steps, split steps, or split options than the maximum. → `Workflow_Management_API_ErrorResource`


---

### `POST` `/workflows/{workflowId}/versions/query`

**Get Versioned Workflows**

Retrieves the versions that were published from the workflow, one page at a time. The workflow itself is not in the list; each version has this workflow as its parent. Each version includes its publication details, such as the version number, publication status, and publication date. Use the request body to filter, sort, and page through the versions. Set excludeContent to true to get only the number of matching versions.

operationId: `queryForVersionedWorkflows`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow, which must be a work in progress, whose versions are returned. |
| `excludeContent` | query |  | `boolean` | When true, the response has an empty content list, and its paging holds only the total count of matching workflows. |


**Request Body:** `Workflow_Management_API_WorkflowQueryData_v1_0`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `filters` | `object` |  | The filters to apply to the workflows, as an object with one property per filter. A result must match every filter. When filters is omitted or empty, no filter is applied and the operation returns everything in its scope. Only these keys are supporte |
| `page` | `integer` |  | The page number to return. Page numbers start at 0. |
| `pageSize` | `integer` |  | The number of items to return on the page, from 1 to 2000. A value outside that range is rejected with a 400 error. |
| `sortField` | `string` |  | The field to sort the workflows by. It is required when sortOrder is set: a request with sortOrder and no sortField is rejected with a 400 error. It is ignored when sortOrder is not set. |
| `sortOrder` | `string` |  | The sort order of the applied query. When omitted, the results are not sorted and sortField is ignored. When set, sortField is required. |


**Responses:**

- `200` The requested page of matching workflows, with the paging details. When excludeContent is true, the content list is empty and paging.totalCount holds the number of matching workflows. → `Workflow_Management_API_PagedResponseResourceWorkflow_v1_0`
- `400` The workflow ID is not a valid UUID, or the query is not valid: the page or page size is out of range, the sort field does not exist, or sortOrder is set without a sortField. → `Workflow_Management_API_ErrorResource`
- `404` The workflow was not found. → `Workflow_Management_API_ErrorResource`


---

### `POST` `/workflows/{workflowId}/workflows`

**Clone Workflow**

Creates a complete copy of an existing workflow including all its steps, split options, and configuration. The cloned workflow will have a new unique ID and a name generated by appending 'Clone' to the original workflow name (with incremental numbering if duplicates exist). The cloned workflow is created in 'WORK_IN_PROGRESS' status regardless of the source workflow's status. This operation requires the source workflow to have more than just the default start/end steps. The operation is asynchro

operationId: `cloneWorkflow`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow to clone. |


**Responses:**

- `202` The request was accepted. The response contains the request ID and the ID of the new workflow. → `Workflow_Management_API_AsyncRequestResponse`
- `400` An ID in the path is not a valid UUID. → `Workflow_Management_API_ErrorResource`
- `401` The account does not have the workflow template feature. → `Workflow_Management_API_ErrorResource`
- `404` The workflow was not found. → `Workflow_Management_API_ErrorResource`
- `409` The workflow cannot be cloned because it has only the default start and end steps. → `Workflow_Management_API_ErrorResource`


---



## Workflow steps

*Manages workflow steps, split options, and the action definitions used by those steps.*


*19 endpoints*


### `GET` `/workflowActionDefinitions`

**Get All Action Definitions**

Retrieves the action definitions that steps can use, one page at a time. The results are not sorted.

operationId: `getAllActions`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `page` | query |  | `integer` | The page number to return. Page numbers start at 0. |
| `size` | query |  | `integer` | The number of action definitions to return on each page, from 1 to 2000. Larger values are reduced to 2000. |


**Responses:**

- `200` The requested page of action definitions, with the paging details. → `Workflow_Management_API_PagedResponseResourceActionDefinition_v1_0`
- `400` The request has a sort parameter, which this operation does not accept. → `Workflow_Management_API_ErrorResource`


---

### `POST` `/workflowActionDefinitions/query`

**Query Action Definitions**

Returns the action definitions that match the specified query.

operationId: `queryForActionDefinitions`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `excludeContent` | query |  | `boolean` | When true, the response has an empty content list, and its paging holds only the total count of matching action definitions. |


**Request Body:** `Workflow_Management_API_ActionDefinitionQueryData_v1_0`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `filters` | `object` |  | The filters to apply to the action definitions, as an object with one property per filter. A result must match every filter. When filters is omitted or empty, no filter is applied and the operation returns everything in its scope. Only these keys are |
| `page` | `integer` |  | The page number to return. Page numbers start at 0. |
| `pageSize` | `integer` |  | The number of items to return on the page, from 1 to 2000. A value outside that range is rejected with a 400 error. |
| `sortField` | `string` |  | The field to sort the action definitions by. It is required when sortOrder is set: a request with sortOrder and no sortField is rejected with a 400 error. It is ignored when sortOrder is not set. |
| `sortOrder` | `string` |  | The sort order of the applied query. When omitted, the results are not sorted and sortField is ignored. When set, sortField is required. |


**Responses:**

- `200` The requested page of matching action definitions, with the paging details. When excludeContent is true, the content list is empty and paging.totalCount holds the number of matching action definitions. → `Workflow_Management_API_PagedResponseResourceActionDefinition_v1_0`
- `400` The query is not valid: the page or page size is out of range, the sort field does not exist, or sortOrder is set without a sortField. → `Workflow_Management_API_ErrorResource`


---

### `GET` `/workflowActionDefinitions/{definitionId}`

**Get Action Definition**

Retrieves the requested action definition by ID.

operationId: `getByDefinitionId`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `definitionId` | path | ✓ | `string` | The ID of the action definition to retrieve. |


**Responses:**

- `200` The requested action definition. → `Workflow_Management_API_ActionDefinition_v1_0`
- `404` The action definition was not found. → `Workflow_Management_API_ErrorResource`


---

### `GET` `/workflowActionDefinitions/{definitionId}/requiredPriorDefinitions`

**Get Prior Required Actions**

Retrieves the action definitions that must be used by an earlier step before a step can use this action definition. The results are returned one page at a time.

operationId: `getRequiredPriorDefinitions`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `page` | query |  | `integer` | The page number to return. Page numbers start at 0. |
| `size` | query |  | `integer` | The number of action definitions to return on each page, from 1 to 2000. The default of 2000 returns every required action definition on one page. |
| `definitionId` | path | ✓ | `string` | The ID of the action definition whose required prior action definitions are returned. |


**Responses:**

- `200` The requested page of required prior action definitions, with the paging details. → `Workflow_Management_API_PagedResponseResourceActionDefinition_v1_0`
- `404` The action definition was not found. → `Workflow_Management_API_ErrorResource`


---

### `GET` `/workflows/{workflowId}/steps`

**Get All Steps**

Retrieves the steps of the workflow, one page at a time.

operationId: `getAllStepsForWorkflow`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `page` | query |  | `integer` | The page number to return. Page numbers start at 0. |
| `size` | query |  | `integer` | The number of steps to return on each page, from 1 to 2000. Larger values are reduced to 2000. |
| `sort` | query |  | `string` | The sort order, as a field name and an optional direction of asc or desc, separated by a comma. The supported field is id. When omitted, the order is not defined. |
| `workflowId` | path | ✓ | `string` | The ID of the workflow whose steps are returned. |


**Responses:**

- `200` The requested page of steps, with the paging details. → `Workflow_Management_API_PagedResponseResourceAbstractBaseStepDto`
- `400` The workflow ID is not a valid UUID, or the sort parameter names a field that is not supported. → `Workflow_Management_API_ErrorResource`
- `404` The workflow was not found. → `Workflow_Management_API_ErrorResource`


---

### `POST` `/workflows/{workflowId}/steps/query`

**Search and Filter Workflow Steps**

Retrieves the steps of the workflow that match the query, one page at a time. The request body can filter by step ID, action type, or step type, sort by step ID, and select the page. Set excludeContent to true to get only the number of matching steps.

operationId: `queryForStepsAssignedToThisWorkflow`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow whose steps are searched. |
| `excludeContent` | query |  | `boolean` | When true, the response has an empty content list, and its paging holds only the total count of matching steps. |


**Request Body:** `Workflow_Management_API_StepQueryData_v1_0`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `filters` | `object` |  | The filters to apply to the steps, as an object with one property per filter. A result must match every filter. When filters is omitted or empty, no filter is applied and the operation returns everything in its scope. Only these keys are supported. |
| `page` | `integer` |  | The page number to return. Page numbers start at 0. |
| `pageSize` | `integer` |  | The number of items to return on the page, from 1 to 2000. A value outside that range is rejected with a 400 error. |
| `sortField` | `string` |  | The field to sort the steps by. It is required when sortOrder is set: a request with sortOrder and no sortField is rejected with a 400 error. It is ignored when sortOrder is not set. |
| `sortOrder` | `string` |  | The sort order of the applied query. When omitted, the results are not sorted and sortField is ignored. When set, sortField is required. |


**Responses:**

- `200` The requested page of matching steps, with the paging details. When excludeContent is true, the content list is empty and paging.totalCount holds the number of matching steps. → `Workflow_Management_API_PagedResponseResourceAbstractBaseStepDto`
- `400` The workflow ID is not a valid UUID, or the query is not valid: the page or page size is out of range, the sort field does not exist, or sortOrder is set without a sortField. → `Workflow_Management_API_ErrorResource`
- `404` The workflow was not found. → `Workflow_Management_API_ErrorResource`


---

### `DELETE` `/workflows/{workflowId}/steps/{stepId}`

**Delete Step**

Deletes the requested step. The response media type that the request asks for selects what happens to the steps around it. With application/vnd.ruckus.v1+json, the step before the deleted step is connected to the step after it. With application/json or application/vnd.ruckus.v2+json, those steps are left disconnected. These two media types return 404 when the account does not have enhanced validation. If the step is a split step, all options except the first are removed, and the steps under the

operationId: `deleteStepV2`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow that contains the step. |
| `stepId` | path | ✓ | `string` | The ID of the step to delete. |


**Responses:**

- `202` The request was accepted. The response contains the request ID and the ID of the deleted step. → `Workflow_Management_API_AsyncRequestResponse`
- `204` The step does not exist in this workflow, so nothing was deleted.
- `400` An ID in the path is not a valid UUID. → `Workflow_Management_API_ErrorResource`
- `404` The workflow was not found, or the request asks for a media type that needs enhanced validation and the account does not have it. → `Workflow_Management_API_ErrorResource`
- `409` The step cannot be deleted: the workflow is not a work in progress, the step is a start step or an end step, or a later step depends on the action of this step. → `Workflow_Management_API_ErrorResource`


---

### `GET` `/workflows/{workflowId}/steps/{stepId}`

**Retrieve Workflow Step by ID**

Retrieves the requested step of the workflow. The type property of the response tells which kind of step it is: an action step, a split step with its split options, the start step, an end step, or a step that references another workflow. Each kind has the properties of its own schema, such as the prior or next step and the enrollment action.

operationId: `getStepById`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow that contains the step. |
| `stepId` | path | ✓ | `string` | The ID of the step to retrieve. |


**Responses:**

- `200` The requested step. → `Workflow_Management_API_AbstractBaseStepDto`
- `400` An ID in the path is not a valid UUID. → `Workflow_Management_API_ErrorResource`
- `404` The workflow or step was not found. → `Workflow_Management_API_ErrorResource`


---

### `DELETE` `/workflows/{workflowId}/steps/{stepId}/descendantSteps`

**Delete Descendant Step**

Deletes all steps that are descendants of the specified step, effectively truncating the workflow at that point. This operation removes all steps that follow the specified step in the workflow sequence, making the specified step the final step in the workflow flow. The operation supports an optional parameter to also delete the selected step itself. This is useful for removing entire branches of a workflow or cleaning up workflow sections. The operation cannot be performed on end steps (as they

operationId: `deleteDescendantSteps`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow that contains the step. |
| `stepId` | path | ✓ | `string` | The ID of the step whose descendant steps are deleted. |
| `deleteSelectedStep` | query |  | `boolean` | When true, also deletes the selected step. When false, only the steps after it are deleted. |


**Responses:**

- `202` The request was accepted. The response contains the request ID and the ID of the selected step. → `Workflow_Management_API_AsyncRequestResponse`
- `204` The step does not exist in this workflow, so nothing was deleted.
- `400` An ID in the path is not a valid UUID. → `Workflow_Management_API_ErrorResource`
- `404` The workflow was not found, or the account does not have enhanced validation, so the endpoint is not available. → `Workflow_Management_API_ErrorResource`
- `409` The descendant steps cannot be deleted: the workflow is not a work in progress, the selected step is an end step, or the selected step is a start step and deleteSelectedStep is true. → `Workflow_Management_API_ErrorResource`


---

### `POST` `/workflows/{workflowId}/steps/{stepId}/nextSteps`

**Create Step**

Creates a new step in the workflow that will be executed after the specified parent step. This operation allows you to add sequential steps to the workflow flow, including regular steps, split steps, or other step types. The new step requires a valid action definition that matches the step type being created, and will be automatically connected to the parent step in the workflow sequence. The operation validates that the parent step exists and is not an end step, and ensures the action type matc

operationId: `createChildStep`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow that contains the step. |
| `stepId` | path | ✓ | `string` | The ID of the step that the new step follows. |


**Request Body:** `Workflow_Management_API_AbstractActionStepDto`


**Responses:**

- `202` The request was accepted. The response contains the request ID and the ID of the new step. → `Workflow_Management_API_AsyncRequestResponse`
- `400` An ID in the path is not a valid UUID, or the step in the request body is not valid. → `Workflow_Management_API_ErrorResource`
- `401` The step is a split step and the account does not have the split steps feature. → `Workflow_Management_API_ErrorResource`
- `404` The workflow or step was not found. → `Workflow_Management_API_ErrorResource`
- `409` The step cannot be created: the workflow is not a work in progress, the workflow has reached the maximum number of steps or split steps, the prior step is an end step, the requested action cannot be found, is not a work in progress, or does not match the type of step, a split step has no first option, or the steps before the new step do not include an action that the requested action depends on. → `Workflow_Management_API_ErrorResource`


---

### `PUT` `/workflows/{workflowId}/steps/{stepId}/nextSteps/{detachedStepId}`

**Attach Step**

Connects a detached step to an existing step in the workflow. This operation takes a step that is currently disconnected from the workflow flow and connects it as the next step after the specified parent step. The detached step must not already have a prior step, cannot be a start or end step, and cannot create circular dependencies. This operation is asynchronous and returns a request ID for tracking the attachment process. No request body is sent.

operationId: `attachSteps`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow that contains both steps. |
| `stepId` | path | ✓ | `string` | The ID of the step that the detached step is attached after. |
| `detachedStepId` | path | ✓ | `string` | The ID of the detached step to attach. |


**Responses:**

- `202` The request was accepted. The response contains the request ID and the ID of the step that the detached step now follows. → `Workflow_Management_API_AsyncRequestResponse`
- `400` An ID in the path is not a valid UUID. → `Workflow_Management_API_ErrorResource`
- `404` The workflow, the step, or the detached step was not found, or the account does not have enhanced validation, so the endpoint is not available. → `Workflow_Management_API_ErrorResource`
- `409` The step cannot be attached: the workflow is not a work in progress, the step is a split step, the detached step is a start step or an end step or already has a prior step, or attaching it would create a loop. → `Workflow_Management_API_ErrorResource`


---

### `GET` `/workflows/{workflowId}/steps/{stepId}/splitOptions`

**Get All Split Options**

Retrieves the split options of the split step, in the order they are evaluated, one page at a time.

operationId: `getAllSplitStepOptionsForStep`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `page` | query |  | `integer` | The page number to return. Page numbers start at 0. |
| `size` | query |  | `integer` | The number of split options to return on each page, from 1 to 2000. The default of 2000 returns every split option on one page. |
| `workflowId` | path | ✓ | `string` | The ID of the workflow that contains the split step. |
| `stepId` | path | ✓ | `string` | The ID of the split step that owns the split options. |


**Responses:**

- `200` The requested page of split options, with the paging details. → `Workflow_Management_API_PagedResponseResourceSplitStepOption_v1_0`
- `400` An ID in the path is not a valid UUID. → `Workflow_Management_API_ErrorResource`
- `401` The account does not have the split steps feature. → `Workflow_Management_API_ErrorResource`
- `404` The workflow or the step was not found. → `Workflow_Management_API_ErrorResource`
- `409` The step is not a split step. → `Workflow_Management_API_ErrorResource`


---

### `POST` `/workflows/{workflowId}/steps/{stepId}/splitOptions`

**Creates Split Option**

Creates a new split option for a split step, defining a branching path in the workflow. A split option represents a conditional branch that users can take based on the evaluation of an enrollment action. The new option is automatically added to the end of the existing options list and will be processed in the order they were created. Each split option requires a unique name within the split step and must reference a valid enrollment action that matches the split step's action type. The operation

operationId: `createOption`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow that contains the split step. |
| `stepId` | path | ✓ | `string` | The ID of the split step to add the option to. |


**Request Body:** `Workflow_Management_API_SplitStepOption_v1_0`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `_links` | `Workflow_Management_API_Links` |  | Hypermedia links to related resources. Set by the service. |
| `actionDefinitionId` | `string` |  | The ID of the action definition for this option. The service sets it from the enrollment action when it creates the option, and ignores any value in a request. |
| `actionType` | `string` |  | The action type assigned to this step. |
| `enrollmentActionId` | `string` | ✓ | The ID of the enrollment action to be followed in this step. |
| `id` | `string` |  | The unique ID for this option on the workflow. |
| `nextStepId` | `string` |  | The next step for this option. The service sets this property. |
| `optionName` | `string` | ✓ | The name of the option for this step. |
| `status` | `string` |  | The validation status of the split option. |
| `statusReasons` | `array` |  | The set of reasons for an invalid status. This will be empty if the split option is valid. |


**Responses:**

- `202` The request was accepted. The response contains the request ID and the ID of the new split option. → `Workflow_Management_API_AsyncRequestResponse`
- `400` An ID in the path is not a valid UUID, or the split option in the request body is not valid. → `Workflow_Management_API_ErrorResource`
- `401` The account does not have the split steps feature. → `Workflow_Management_API_ErrorResource`
- `404` The workflow or the step was not found. → `Workflow_Management_API_ErrorResource`
- `409` The split option cannot be created: the workflow is not a work in progress, the step is not a split step, the step or the workflow has reached the maximum number of split options, the requested action cannot be found or does not match the action of the split step, or another option of the split step has the same name. → `Workflow_Management_API_ErrorResource`


---

### `DELETE` `/workflows/{workflowId}/steps/{stepId}/splitOptions/{optionId}`

**Delete Split Option**

Deletes the requested split option. When includeChildren is true, the steps under the option are also deleted. Otherwise those steps stay in the workflow as detached steps.

operationId: `deleteSplitOption`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow that contains the split step. |
| `stepId` | path | ✓ | `string` | The ID of the split step that owns the split options. |
| `optionId` | path | ✓ | `string` | The ID of the split option to delete. |
| `includeChildren` | query |  | `boolean` | When true, also deletes the children of the split option, which are the steps under it. When false, those steps stay in the workflow as detached steps. |


**Responses:**

- `202` The request was accepted. The response contains the request ID and the ID of the deleted split option. → `Workflow_Management_API_AsyncRequestResponse`
- `204` The split option does not exist in this split step, so nothing was deleted.
- `400` An ID in the path is not a valid UUID. → `Workflow_Management_API_ErrorResource`
- `401` The account does not have the split steps feature. → `Workflow_Management_API_ErrorResource`
- `404` The workflow or the step was not found. → `Workflow_Management_API_ErrorResource`
- `409` The split option cannot be deleted because the workflow is not a work in progress, or the step is not a split step. → `Workflow_Management_API_ErrorResource`


---

### `GET` `/workflows/{workflowId}/steps/{stepId}/splitOptions/{optionId}`

**Get Split Option**

Retrieves the split option by ID.

operationId: `getSplitStepOptionById`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow that contains the split step. |
| `stepId` | path | ✓ | `string` | The ID of the split step that owns the split options. |
| `optionId` | path | ✓ | `string` | The ID of the split option. |


**Responses:**

- `200` The requested split option. → `Workflow_Management_API_SplitStepOption_v1_0`
- `400` An ID in the path is not a valid UUID. → `Workflow_Management_API_ErrorResource`
- `401` The account does not have the split steps feature. → `Workflow_Management_API_ErrorResource`
- `404` The workflow, step, or split option was not found. → `Workflow_Management_API_ErrorResource`
- `409` The step is not a split step. → `Workflow_Management_API_ErrorResource`


---

### `POST` `/workflows/{workflowId}/steps/{stepId}/splitOptions/{optionId}/nextSteps`

**Creates Step Under Split Option**

Creates a new step that will be executed when a specific split option is selected by the user. This operation allows you to define the workflow path that follows a particular split option. If no step is currently assigned to the option, the new step becomes the immediate next step for that option. If a step already exists for the option, the new step is inserted before the existing step, creating a sequential flow. The operation requires a valid action definition that matches the step type being

operationId: `createNextStepForOption`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the workflow that contains the split step. |
| `stepId` | path | ✓ | `string` | The ID of the split step that owns the split options. |
| `optionId` | path | ✓ | `string` | The ID of the split option that the new step follows. |


**Request Body:** `Workflow_Management_API_AbstractActionStepDto`


**Responses:**

- `202` The request was accepted. The response contains the request ID and the ID of the new step. → `Workflow_Management_API_AsyncRequestResponse`
- `400` An ID in the path is not a valid UUID, or the step in the request body is not valid. → `Workflow_Management_API_ErrorResource`
- `401` The account does not have the split steps feature. → `Workflow_Management_API_ErrorResource`
- `404` The workflow, step, or split option was not found. → `Workflow_Management_API_ErrorResource`
- `409` The step cannot be created: the workflow is not a work in progress, the workflow has reached the maximum number of steps or split steps, or the requested action cannot be found, is not a work in progress, or does not match the type of step. → `Workflow_Management_API_ErrorResource`


---

### `PUT` `/workflows/{workflowId}/steps/{stepId}/splitOptions/{optionId}/nextSteps/workflows/{referencedWorkflowId}`

**Reference Split Option to Another Workflow**

Creates an external workflow reference step after the specified split option in a workflow. This links a branch path to another workflow by reference without cloning its steps. The workflow cannot reference itself and the referenced workflow must exist, contain more than the default start/end steps, and must not have disconnected steps; only one level of references is supported (the parent cannot already be referenced by another workflow, and the referenced workflow cannot contain its own refere

operationId: `referenceSplitOptionToWorkflow`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the parent workflow being edited. |
| `stepId` | path | ✓ | `string` | The ID of the split step that owns the split option. |
| `optionId` | path | ✓ | `string` | The ID of the split option that the reference step follows. |
| `referencedWorkflowId` | path | ✓ | `string` | The ID of the workflow to reference. |


**Responses:**

- `202` The request was accepted. The response contains the request ID and the ID of the parent workflow. → `Workflow_Management_API_AsyncRequestResponse`
- `400` An ID in the path is not a valid UUID. → `Workflow_Management_API_ErrorResource`
- `401` The account does not have the workflow reference feature or the split steps feature. → `Workflow_Management_API_ErrorResource`
- `404` The workflow, the referenced workflow, or the split option was not found. → `Workflow_Management_API_ErrorResource`
- `409` The reference cannot be added: the parent workflow is not a work in progress, a workflow cannot reference itself, the referenced workflow has only the default start and end steps, has disconnected steps, or has references of its own, another workflow references the parent workflow, the parent workflow already references the referenced workflow, or the combined workflows would have more steps, split steps, or split options than the maximum. → `Workflow_Management_API_ErrorResource`


---

### `POST` `/workflows/{workflowId}/workflows/{referencedWorkflowId}/endSteps/{refWorkflowEndStep}/nextSteps`

**Create Step To Referenced Workflow**

Creates a new step that continues the flow after the end step of a referenced workflow within a parent workflow. Use workflowId to identify the parent workflow being edited and referencedWorkflowId to identify the nested referenced workflow whose branch is being extended. The refWorkflowEndStep must be an end step that belongs to the referenced workflow; only end steps of a referenced workflow may have following steps. The request body defines the new step type and action definition, which must

operationId: `createChildStepToReferencedWorkflow`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the parent workflow being edited. |
| `referencedWorkflowId` | path | ✓ | `string` | The ID of the referenced workflow whose end step the new step follows. |
| `refWorkflowEndStep` | path | ✓ | `string` | The ID of the end step in the referenced workflow that the new step follows. |


**Request Body:** `Workflow_Management_API_AbstractActionStepDto`


**Responses:**

- `202` The request was accepted. The response contains the request ID and the ID of the new step. → `Workflow_Management_API_AsyncRequestResponse`
- `400` An ID in the path is not a valid UUID, or the step in the request body is not valid. → `Workflow_Management_API_ErrorResource`
- `401` The account does not have the workflow reference feature, or the step is a split step and the account does not have the split steps feature. → `Workflow_Management_API_ErrorResource`
- `404` The workflow, referenced workflow, or end step was not found. → `Workflow_Management_API_ErrorResource`
- `409` The step cannot be created: the workflow is not a work in progress, the workflow has reached the maximum number of steps or split steps, the step in the path is not an end step of the referenced workflow, or the requested action cannot be found, is not a work in progress, or does not match the type of step. → `Workflow_Management_API_ErrorResource`


---

### `PUT` `/workflows/{workflowId}/workflows/{referencedWorkflowId}/endSteps/{refWorkflowEndStep}/nextSteps/{detachedStepId}`

**Attach Step To Referenced Workflow**

Connects an existing detached step after the end step of a referenced workflow. Use workflowId for the parent workflow, referencedWorkflowId for the nested referenced workflow, refWorkflowEndStep for the referenced workflow end step anchor, and detachedStepId for the step to connect. The detached step must not already have a prior step, cannot be a start or end step, and cannot create circular dependencies. The refWorkflowEndStep must belong to the referenced workflow. This operation is asynchro

operationId: `attachStepsToReferenceWorkflow`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `workflowId` | path | ✓ | `string` | The ID of the parent workflow that contains the detached step. |
| `referencedWorkflowId` | path | ✓ | `string` | The ID of the referenced workflow that owns the end step. |
| `refWorkflowEndStep` | path | ✓ | `string` | The ID of the end step of the referenced workflow that the detached step is attached after. |
| `detachedStepId` | path | ✓ | `string` | The ID of the detached step to attach. |


**Responses:**

- `202` The request was accepted. The response contains the request ID and the ID of the attached step. → `Workflow_Management_API_AsyncRequestResponse`
- `400` An ID in the path is not a valid UUID. → `Workflow_Management_API_ErrorResource`
- `401` The account does not have the workflow reference feature. → `Workflow_Management_API_ErrorResource`
- `404` The referenced workflow, the end step, or the detached step was not found, or the account does not have enhanced validation, so the endpoint is not available. → `Workflow_Management_API_ErrorResource`
- `409` The step cannot be attached: the referenced workflow is not a work in progress, the workflow does not reference it, the step is not an end step, the detached step is a start step or an end step or already has a prior step, or attaching it would create a loop. → `Workflow_Management_API_ErrorResource`


---



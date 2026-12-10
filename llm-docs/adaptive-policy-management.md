# Adaptive Policy Management

> RUCKUS One API Reference

---


## Policy sets

*These operations manage policy sets and the assignments of policy sets to identities.*


*8 endpoints*


### `POST` `/policySets`

**Create Policy Set**

The service creates an empty policy set. The name must be unique within the tenant, and both the name and the description are required. After the policy set is created, add policies to it at /policySets/{policySetId}/prioritizedPolicies/{policyId}.

operationId: `createPolicySet`


**Request Body:** `Adaptive_Policy_Management_Policy Set`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `_links` | `Adaptive_Policy_Management_Links` |  | The links point to related resources and are set by the service. |
| `assignmentCount` | `integer` |  | The assignment count is the number of assignments of the policy set. |
| `description` | `string` | ✓ | The description of the policy set is required. |
| `externalAssignments` | `array` |  | The external assignments list the assignments of the policy set, grouped by identity name. |
| `id` | `string` |  | The identifier of the policy set is set by the server. |
| `mappedPolicyCount` | `integer` |  | The mapped policy count is the number of policies in the policy set. |
| `name` | `string` | ✓ | The name of the policy set must be unique within the tenant. |
| `policyNames` | `array` |  | The policy names are the names of the policies in the policy set. |
| `policyOverrideEnabled` | `boolean` |  | When true, the RADIUS attributes of the matched policy override the attributes configured on the service that uses the policy set. The policy evaluator returns this value with each evaluation result. The default is false. |


**Responses:**

- `201` The response contains the new policy set. → `Adaptive_Policy_Management_Policy Set`
- `400` The name or the description is missing or empty. → `Adaptive_Policy_Management_ErrorResource`
- `409` A policy set with the same name already exists. → `Adaptive_Policy_Management_ErrorResource`


---

### `POST` `/policySets/query`

**Query Policy Sets**

The service returns a page of the policy sets that match the query.

operationId: `getAllPolicySetsByQuery`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `excludeContent` | query |  | `boolean` | When true, the response contains only the paging data, with the total number of matching items and an empty content list. The default is false. |


**Request Body:** `Adaptive_Policy_Management_Policy Set Query Data`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `filters` | `object` |  | The filters apply to the policy sets, as an object with one property for each filter. A result is returned only when it matches every filter. When the filters are omitted or empty, no filter is applied. Only these keys are supported. |
| `page` | `integer` |  | The page number selects the page to return. Page numbers start at 0, and the default is 0. |
| `pageSize` | `integer` |  | The page size is the number of items to return on each page. The default is 20. |
| `sortField` | `string` |  | The sort field is the name of the field to sort the policy sets by, and only the listed fields can be sorted. The sort field takes effect only together with sortOrder, and it is ignored when sortOrder is omitted. |
| `sortOrder` | `string` |  | The sort order is ASC for ascending order or DESC for descending order, in upper case. When the sort order is omitted, the results are not sorted and sortField is ignored. A sort order without a sortField is rejected with status 400, and so is any va |


**Responses:**

- `200` The response contains a page of the policy sets that match the query. → `Adaptive_Policy_Management_PagedResponseResourcePolicy Set`
- `400` The query is not valid, for example, because page is negative or pageSize is not from 1 through 2000. → `Adaptive_Policy_Management_ErrorResource`


---

### `DELETE` `/policySets/{policySetId}`

**Delete Policy Set**

The service deletes an empty policy set that has no assignments. Before deleting a policy set, remove its policies at /policySets/{policySetId}/prioritizedPolicies/{policyId} and remove its assignments from the services that made them.

operationId: `deletePolicySet`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `policySetId` | path | ✓ | `string` | The policy set identifier selects the policy set. |


**Responses:**

- `200` The policy set was deleted. The response has no body.
- `204` Nothing was deleted because the policy set does not exist. The response has no body.
- `400` The policy set identifier is not a valid UUID. → `Adaptive_Policy_Management_ErrorResource`
- `409` The policy set still contains policies or has assignments. → `Adaptive_Policy_Management_ErrorResource`


---

### `GET` `/policySets/{policySetId}`

**Get Policy Set**

The service retrieves the requested policy set. When includeNetworks is true, each externalAssignments group also lists the Wi-Fi networks of each assigned identity.

operationId: `getPolicySetById`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `policySetId` | path | ✓ | `string` | The policy set identifier selects the policy set. |
| `includeNetworks` | query |  | `boolean` | When true, each externalAssignments group also lists the Wi-Fi networks of each assigned identity. The default is false. |


**Responses:**

- `200` The response contains the requested policy set. → `Adaptive_Policy_Management_Policy Set`
- `400` The policy set identifier is not a valid UUID, or includeNetworks is not true or false. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy set does not exist. → `Adaptive_Policy_Management_ErrorResource`


---

### `PATCH` `/policySets/{policySetId}`

**Update Policy Set**

The service updates the name, description, or policyOverrideEnabled of a policy set. Only the fields included in the request are changed. A new name must be unique within the tenant. The policies in the set and their priorities are managed with the prioritizedPolicies operations.

operationId: `updatePolicySet`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `policySetId` | path | ✓ | `string` | The policy set identifier selects the policy set. |


**Request Body:** `Adaptive_Policy_Management_Policy Set Update`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `description` | `string` |  | The new description of the policy set replaces the current description. |
| `name` | `string` |  | The new name of the policy set must be unique within the tenant. |
| `policyOverrideEnabled` | `boolean` |  | When true, the RADIUS attributes of the matched policy override the attributes configured on the service that uses the policy set. |


**Responses:**

- `200` The response contains the updated policy set. → `Adaptive_Policy_Management_Policy Set`
- `400` The policy set identifier is not a valid UUID, or the request contains no changes, includes id, or sets the name or the description to an empty value. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy set does not exist. → `Adaptive_Policy_Management_ErrorResource`
- `409` A policy set with the new name already exists. → `Adaptive_Policy_Management_ErrorResource`


---

### `GET` `/policySets/{policySetId}/assignments`

**Get Policy Set Assignments**

The service returns a page of the identities that the specified policy set is assigned to. Assignments are made by the services that use the policy set. Unlike the other list operations, the page number in the response paging data starts at 0.

operationId: `getAllPolicySetAssignments`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `page` | query |  | `integer` | The page parameter selects the page to return. Page numbers start at 0, and the default is 0. |
| `size` | query |  | `integer` | The size parameter sets the number of items on each page, from 1 through 2000. The default is 10. |
| `sort` | query |  | `array` | The sort parameter names the field to sort by, optionally followed by a comma and the direction asc or desc, for example, name,desc. The direction defaults to asc. The pattern lists the fields that ca |
| `policySetId` | path | ✓ | `string` | The policy set identifier selects the policy set. |


**Responses:**

- `200` The response contains a page of the assignments of the policy set. → `Adaptive_Policy_Management_PagedResponseResourcePolicy Set Assignment`
- `400` The policy set identifier is not a valid UUID, or the sort is not valid. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy set does not exist. → `Adaptive_Policy_Management_ErrorResource`


---

### `POST` `/policySets/{policySetId}/assignments/query`

**Query Policy Set Assignments**

The service returns a page of the assignments of the specified policy set that match the query. When the policy set does not exist, the service returns an empty page, whereas a request to /policySets/{policySetId}/assignments returns status 404.

operationId: `getAllPolicySetsAssignmentsByQuery`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `policySetId` | path | ✓ | `string` | The policy set identifier selects the policy set. |
| `excludeContent` | query |  | `boolean` | When true, the response contains only the paging data, with the total number of matching items and an empty content list. The default is false. |


**Request Body:** `Adaptive_Policy_Management_Policy Set Assignment Query Data`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `filters` | `object` |  | The filters apply to the assignments of the policy set, as an object with one property for each filter. A result is returned only when it matches every filter. When the filters are omitted or empty, no filter is applied. Only these keys are supported |
| `page` | `integer` |  | The page number selects the page to return. Page numbers start at 0, and the default is 0. |
| `pageSize` | `integer` |  | The page size is the number of items to return on each page. The default is 20. |
| `sortField` | `string` |  | The sort field is the name of the field to sort the assignments of the policy set by, and only the listed fields can be sorted. The sort field takes effect only together with sortOrder, and it is ignored when sortOrder is omitted. |
| `sortOrder` | `string` |  | The sort order is ASC for ascending order or DESC for descending order, in upper case. When the sort order is omitted, the results are not sorted and sortField is ignored. A sort order without a sortField is rejected with status 400, and so is any va |


**Responses:**

- `200` The response contains a page of the assignments that match the query. → `Adaptive_Policy_Management_PagedResponseResourcePolicy Set Assignment`
- `400` The policy set identifier is not a valid UUID, or the query is not valid, for example, because page is negative or pageSize is not from 1 through 2000. → `Adaptive_Policy_Management_ErrorResource`


---

### `GET` `/policySets/{policySetId}/assignments/{assignmentId}`

**Get Policy Set Assignment**

The service retrieves one assignment of the specified policy set, including the identifier and the name of the assigned identity.

operationId: `getAssignmentById`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `policySetId` | path | ✓ | `string` | The policy set identifier selects the policy set. |
| `assignmentId` | path | ✓ | `string` | The assignment identifier selects the policy set assignment. |


**Responses:**

- `200` The response contains the requested assignment. → `Adaptive_Policy_Management_Policy Set Assignment`
- `400` The policy set or assignment identifier is not a valid UUID. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy set or the assignment does not exist. → `Adaptive_Policy_Management_ErrorResource`


---



## Policies

*These operations manage policy templates, policies, and policy conditions, and they set the priority of each policy in a policy set.*


*21 endpoints*


### `GET` `/policySets/{policySetId}/prioritizedPolicies`

**Get Prioritized Policies**

The service returns the policies in the specified policy set, ordered by priority. By default, the response contains every policy in the set; use page and size to retrieve the list in smaller pages.

operationId: `getAllPrioritizedPolicies`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `policySetId` | path | ✓ | `string` | The policy set identifier selects the policy set. |
| `page` | query |  | `integer` | The page parameter selects the page to return. Page numbers start at 0, and the default is 0. A value that is not a number is rejected with status 400. |
| `size` | query |  | `integer` | The size parameter sets the number of policies on each page, from 1 through 2000. The default and the maximum are both 2000, so by default every policy in the set is returned. A value that is not a nu |


**Responses:**

- `200` The response contains a page of the policies in the policy set and their priorities. → `Adaptive_Policy_Management_PagedResponseResourcePrioritized Policy`
- `400` The policy set identifier is not a valid UUID, or page or size is not a number. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy set does not exist. → `Adaptive_Policy_Management_ErrorResource`


---

### `DELETE` `/policySets/{policySetId}/prioritizedPolicies/{policyId}`

**Remove Policy from Policy Set**

The service removes a policy from a policy set. The policies after it in the set move up one priority. The policy itself is not deleted.

operationId: `removeMappedPolicySet`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `policySetId` | path | ✓ | `string` | The policy set identifier selects the policy set. |
| `policyId` | path | ✓ | `string` | The policy identifier selects the policy. |


**Responses:**

- `200` The policy is no longer in the policy set, either because it was removed or because it was not in the set. The response has no body.
- `204` Nothing was removed because the policy set does not exist. The response has no body.
- `400` The policy set or policy identifier is not a valid UUID. → `Adaptive_Policy_Management_ErrorResource`


---

### `GET` `/policySets/{policySetId}/prioritizedPolicies/{policyId}`

**Get Prioritized Policy**

The service retrieves the priority of a policy in the specified policy set. The service returns status 404 if the policy is not in the set.

operationId: `getPrioritizedRuleById`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `policySetId` | path | ✓ | `string` | The policy set identifier selects the policy set. |
| `policyId` | path | ✓ | `string` | The policy identifier selects the policy. |


**Responses:**

- `200` The response contains the policy and its priority in the policy set. → `Adaptive_Policy_Management_Prioritized Policy`
- `400` The policy set or policy identifier is not a valid UUID. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy set does not exist, or the policy is not in it. → `Adaptive_Policy_Management_ErrorResource`


---

### `PUT` `/policySets/{policySetId}/prioritizedPolicies/{policyId}`

**Assign Policy to Policy Set**

The service adds a policy to a policy set with the specified priority, or changes the priority of a policy that is already in the set. Other policies in the set move to keep the order.

operationId: `assignPolicyToPolicySetWithPriority`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `policySetId` | path | ✓ | `string` | The policy set identifier selects the policy set. |
| `policyId` | path | ✓ | `string` | The policy identifier selects the policy. |


**Request Body:** `Adaptive_Policy_Management_Prioritized Policy`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `_links` | `Adaptive_Policy_Management_Links` |  | The links point to related resources and are set by the service. |
| `policyId` | `string` |  | The identifier of the policy is set by the server from the URL. |
| `priority` | `integer` | ✓ | The priority sets the position of the policy in the policy set. Policies are evaluated in ascending order of priority, so 0 is the highest priority, and the first policy that matches is applied. Assigning a priority that is already used moves the oth |


**Responses:**

- `200` The response contains the policy and its priority in the policy set. → `Adaptive_Policy_Management_Prioritized Policy`
- `400` The policy set or policy identifier is not a valid UUID, or the request body is not valid, for example, because priority is below 0. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy set or the policy does not exist. → `Adaptive_Policy_Management_ErrorResource`


---

### `POST` `/policyTemplates/policies/query`

**Query Policies Across Templates**

The service returns a page of the policies of all templates that match the query.

operationId: `getAllPoliciesAcrossTemplatesByQuery`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `excludeContent` | query |  | `boolean` | When true, the response contains only the paging data, with the total number of matching items and an empty content list. The default is false. |


**Request Body:** `Adaptive_Policy_Management_Policy Query Data`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `filters` | `object` |  | The filters apply to the policies, as an object with one property for each filter. A result is returned only when it matches every filter. When the filters are omitted or empty, no filter is applied. Only these keys are supported. |
| `page` | `integer` |  | The page number selects the page to return. Page numbers start at 0, and the default is 0. |
| `pageSize` | `integer` |  | The page size is the number of items to return on each page. The default is 20. |
| `sortField` | `string` |  | The sort field is the name of the field to sort the policies by, and only the listed fields can be sorted. The sort field takes effect only together with sortOrder, and it is ignored when sortOrder is omitted. |
| `sortOrder` | `string` |  | The sort order is ASC for ascending order or DESC for descending order, in upper case. When the sort order is omitted, the results are not sorted and sortField is ignored. A sort order without a sortField is rejected with status 400, and so is any va |


**Responses:**

- `200` The response contains a page of the policies that match the query. → `Adaptive_Policy_Management_PagedResponseResourcePolicy`
- `400` The query is not valid, for example, because page is negative or pageSize is not from 1 through 2000. → `Adaptive_Policy_Management_ErrorResource`
- `422` The policyType filter is not a valid policy type. → `Adaptive_Policy_Management_ErrorResource`


---

### `POST` `/policyTemplates/query`

**Query Policy Templates**

The service returns a page of the policy templates that match the query.

operationId: `getAllTemplatesByQuery`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `excludeContent` | query |  | `boolean` | When true, the response contains only the paging data, with the total number of matching items and an empty content list. The default is false. |


**Request Body:** `Adaptive_Policy_Management_Policy Template Query Data`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `filters` | `object` |  | The filters apply to the policy templates, as an object with one property for each filter. A result is returned only when it matches every filter. When the filters are omitted or empty, no filter is applied. Only these keys are supported. |
| `page` | `integer` |  | The page number selects the page to return. Page numbers start at 0, and the default is 0. |
| `pageSize` | `integer` |  | The page size is the number of items to return on each page. The default is 20. |
| `sortField` | `string` |  | The sort field is the name of the field to sort the policy templates by, and only the listed fields can be sorted. The sort field takes effect only together with sortOrder, and it is ignored when sortOrder is omitted. |
| `sortOrder` | `string` |  | The sort order is ASC for ascending order or DESC for descending order, in upper case. When the sort order is omitted, the results are not sorted and sortField is ignored. A sort order without a sortField is rejected with status 400, and so is any va |


**Responses:**

- `200` The response contains a page of the policy templates that match the query. → `Adaptive_Policy_Management_PagedResponseResourceDynamic Policy Template`
- `400` The query is not valid, for example, because page is negative or pageSize is not from 1 through 2000. → `Adaptive_Policy_Management_ErrorResource`


---

### `GET` `/policyTemplates/{templateId}`

**Get Policy Template**

The service retrieves a policy template, including its name, its rule type, and the type of value that its policies return on a match.

operationId: `getPolicyTemplateById`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `templateId` | path | ✓ | `integer` | The template identifier selects the policy template. The standard templates are 100 for DPSK policies and 200 for RADIUS policies. |


**Responses:**

- `200` The response contains the requested policy template. → `Adaptive_Policy_Management_Dynamic Policy Template`
- `400` The template identifier is not a number. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy template does not exist. → `Adaptive_Policy_Management_ErrorResource`


---

### `GET` `/policyTemplates/{templateId}/attributes`

**Get Template Attributes**

The service returns a page of the attributes that the conditions of policies created from the template can evaluate. The attributeType of each attribute determines the criteriaType that a condition on it must use.

operationId: `getAttributesForTemplate`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `page` | query |  | `integer` | The page parameter selects the page to return. Page numbers start at 0, and the default is 0. |
| `size` | query |  | `integer` | The size parameter sets the number of items on each page, from 1 through 2000. The default is 10. |
| `sort` | query |  | `array` | The sort parameter names the field to sort by, optionally followed by a comma and the direction asc or desc, for example, name,desc. The direction defaults to asc. The pattern lists the fields that ca |
| `templateId` | path | ✓ | `integer` | The template identifier selects the policy template. The standard templates are 100 for DPSK policies and 200 for RADIUS policies. |


**Responses:**

- `200` The response contains a page of the attributes of the template. → `Adaptive_Policy_Management_PagedResponseResourceDynamic Policy Template Attribute`
- `400` The template identifier is not a number, or the sort is not valid. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy template does not exist. → `Adaptive_Policy_Management_ErrorResource`


---

### `POST` `/policyTemplates/{templateId}/attributes/query`

**Query Template Attributes**

The service returns a page of the attributes of the specified template that match the query.

operationId: `queryAttributeForTemplate`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `templateId` | path | ✓ | `integer` | The template identifier selects the policy template. The standard templates are 100 for DPSK policies and 200 for RADIUS policies. |
| `excludeContent` | query |  | `boolean` | When true, the response contains only the paging data, with the total number of matching items and an empty content list. The default is false. |


**Request Body:** `Adaptive_Policy_Management_Policy Template Attribute Query Data`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `filters` | `object` |  | The filters apply to the attributes of the policy template, as an object with one property for each filter. A result is returned only when it matches every filter. When the filters are omitted or empty, no filter is applied. Only these keys are suppo |
| `page` | `integer` |  | The page number selects the page to return. Page numbers start at 0, and the default is 0. |
| `pageSize` | `integer` |  | The page size is the number of items to return on each page. The default is 20. |
| `sortField` | `string` |  | The sort field is the name of the field to sort the attributes of the policy template by, and only the listed fields can be sorted. The sort field takes effect only together with sortOrder, and it is ignored when sortOrder is omitted. |
| `sortOrder` | `string` |  | The sort order is ASC for ascending order or DESC for descending order, in upper case. When the sort order is omitted, the results are not sorted and sortField is ignored. A sort order without a sortField is rejected with status 400, and so is any va |


**Responses:**

- `200` The response contains a page of the template attributes that match the query. → `Adaptive_Policy_Management_PagedResponseResourceDynamic Policy Template Attribute`
- `400` The template identifier is not a number, or the query is not valid, for example, because page is negative or pageSize is not from 1 through 2000. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy template does not exist. → `Adaptive_Policy_Management_ErrorResource`


---

### `GET` `/policyTemplates/{templateId}/attributes/{attributeId}`

**Get Template Attribute**

The service retrieves one attribute of a policy template, including its name, its category, and its attributeType, which determines the criteriaType that a condition on the attribute must use.

operationId: `getAttributesByIdForTemplate`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `templateId` | path | ✓ | `integer` | The template identifier selects the policy template. The standard templates are 100 for DPSK policies and 200 for RADIUS policies. |
| `attributeId` | path | ✓ | `integer` | The attribute identifier selects the policy template attribute. |


**Responses:**

- `200` The response contains the requested template attribute. → `Adaptive_Policy_Management_Dynamic Policy Template Attribute`
- `400` The template or attribute identifier is not a number. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy template or the attribute does not exist. → `Adaptive_Policy_Management_ErrorResource`


---

### `GET` `/policyTemplates/{templateId}/policies`

**Get Policies for Template**

The service returns a page of the policies that were created from the specified policy template. Each policy includes its number of conditions and the names of the policy sets that use it.

operationId: `getAllPoliciesUnderTemplate`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `page` | query |  | `integer` | The page parameter selects the page to return. Page numbers start at 0, and the default is 0. |
| `size` | query |  | `integer` | The size parameter sets the number of items on each page, from 1 through 2000. The default is 10. |
| `sort` | query |  | `array` | The sort parameter names the field to sort by, optionally followed by a comma and the direction asc or desc, for example, name,desc. The direction defaults to asc. The pattern lists the fields that ca |
| `templateId` | path | ✓ | `integer` | The template identifier selects the policy template. The standard templates are 100 for DPSK policies and 200 for RADIUS policies. |


**Responses:**

- `200` The response contains a page of the policies created from the template. → `Adaptive_Policy_Management_PagedResponseResourcePolicy`
- `400` The template identifier is not a number, or the sort is not valid. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy template does not exist. → `Adaptive_Policy_Management_ErrorResource`


---

### `POST` `/policyTemplates/{templateId}/policies`

**Create Policy**

The service creates a policy from the specified policy template. The name must be unique within the tenant. The onMatchResponse is required and must be the identifier of an existing RADIUS attribute group, which is returned when the policy matches. The policy type is taken from the template. The policy is created asynchronously: the response contains the identifier of the new policy and the requestId of the activity that tracks the creation, and the location header points to that activity. After

operationId: `createPolicy`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `templateId` | path | ✓ | `integer` | The template identifier selects the policy template. The standard templates are 100 for DPSK policies and 200 for RADIUS policies. |


**Request Body:** `Adaptive_Policy_Management_Policy`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `_links` | `Adaptive_Policy_Management_Links` |  | The links point to related resources and are set by the service. |
| `conditionsCount` | `integer` |  | The conditions count is the number of conditions of the policy. |
| `description` | `string` |  | The description of the policy is optional. |
| `id` | `string` |  | The identifier of the policy is set by the server. |
| `name` | `string` | ✓ | The name of the policy must be unique within the tenant. |
| `onMatchResponse` | `string` | ✓ | The onMatchResponse is the identifier of the RADIUS attribute group that the policy returns when it matches. It must identify an existing RADIUS attribute group. |
| `policySetCount` | `integer` |  | The policy set count is the number of policy sets that contain the policy. |
| `policySetNames` | `array` |  | The policy set names are the names of the policy sets that contain the policy. |
| `policyType` | `string` |  | The type of the policy is the rule type of its policy template and is set by the server. |


**Responses:**

- `202` The policy creation was accepted. The body contains the identifier of the new policy and the requestId of the activity that tracks the creation. → `Adaptive_Policy_Management_PolicyCreate`
- `400` The template identifier is not a number, or the request body is not valid, for example, because onMatchResponse is missing. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy template does not exist. → `Adaptive_Policy_Management_ErrorResource`
- `409` The name is already in use, or onMatchResponse does not identify an existing RADIUS attribute group. → `Adaptive_Policy_Management_ErrorResource`


---

### `POST` `/policyTemplates/{templateId}/policies/query`

**Query Policies for Template**

The service returns a page of the policies of the specified template that match the query. The filters can select policies by fields such as name, description, and policyType. Set excludeContent to true to get only the number of matching policies.

operationId: `getAllPoliciesForTemplateByQuery`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `templateId` | path | ✓ | `integer` | The template identifier selects the policy template. The standard templates are 100 for DPSK policies and 200 for RADIUS policies. |
| `excludeContent` | query |  | `boolean` | When true, the response contains only the paging data, with the total number of matching items and an empty content list. The default is false. |


**Request Body:** `Adaptive_Policy_Management_Policy Query Data`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `filters` | `object` |  | The filters apply to the policies, as an object with one property for each filter. A result is returned only when it matches every filter. When the filters are omitted or empty, no filter is applied. Only these keys are supported. |
| `page` | `integer` |  | The page number selects the page to return. Page numbers start at 0, and the default is 0. |
| `pageSize` | `integer` |  | The page size is the number of items to return on each page. The default is 20. |
| `sortField` | `string` |  | The sort field is the name of the field to sort the policies by, and only the listed fields can be sorted. The sort field takes effect only together with sortOrder, and it is ignored when sortOrder is omitted. |
| `sortOrder` | `string` |  | The sort order is ASC for ascending order or DESC for descending order, in upper case. When the sort order is omitted, the results are not sorted and sortField is ignored. A sort order without a sortField is rejected with status 400, and so is any va |


**Responses:**

- `200` The response contains a page of the policies that match the query. → `Adaptive_Policy_Management_PagedResponseResourcePolicy`
- `400` The template identifier or the query is not valid. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy template does not exist. → `Adaptive_Policy_Management_ErrorResource`
- `422` The policyType filter is not a valid policy type. → `Adaptive_Policy_Management_ErrorResource`


---

### `DELETE` `/policyTemplates/{templateId}/policies/{policyId}`

**Delete Policy**

The service deletes a policy and its conditions. A policy that is used in a policy set cannot be deleted; remove it from every policy set first. Deleting a policy that does not exist succeeds with no content.

operationId: `deletePolicy`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `templateId` | path | ✓ | `integer` | The template identifier selects the policy template. The standard templates are 100 for DPSK policies and 200 for RADIUS policies. |
| `policyId` | path | ✓ | `string` | The policy identifier selects the policy. |


**Responses:**

- `200` The policy and its conditions were deleted. The response has no body.
- `204` Nothing was deleted because the policy template or the policy does not exist. The response has no body.
- `400` The template identifier is not a number, or the policy identifier is not a valid UUID. → `Adaptive_Policy_Management_ErrorResource`
- `409` The policy is used in at least one policy set. → `Adaptive_Policy_Management_ErrorResource`


---

### `GET` `/policyTemplates/{templateId}/policies/{policyId}`

**Get Policy**

The service retrieves a policy created from the specified template, including its policy type, the RADIUS attribute group returned on a match, its number of conditions, and the names of the policy sets that use it.

operationId: `getPolicyById`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `templateId` | path | ✓ | `integer` | The template identifier selects the policy template. The standard templates are 100 for DPSK policies and 200 for RADIUS policies. |
| `policyId` | path | ✓ | `string` | The policy identifier selects the policy. |


**Responses:**

- `200` The response contains the requested policy. → `Adaptive_Policy_Management_Policy`
- `400` The template identifier is not a number, or the policy identifier is not a valid UUID. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy template or the policy does not exist. → `Adaptive_Policy_Management_ErrorResource`


---

### `PATCH` `/policyTemplates/{templateId}/policies/{policyId}`

**Update Policy**

The service updates the name, description, or onMatchResponse of a policy. Only the fields included in the request are changed. The policy type and the policy template cannot be changed. A new name must be unique within the tenant.

operationId: `updatePolicy`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `templateId` | path | ✓ | `integer` | The template identifier selects the policy template. The standard templates are 100 for DPSK policies and 200 for RADIUS policies. |
| `policyId` | path | ✓ | `string` | The policy identifier selects the policy. |


**Request Body:** `Adaptive_Policy_Management_Policy Update`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `description` | `string` |  | The new description of the policy replaces the current description. |
| `name` | `string` |  | The new name of the policy must be unique within the tenant. |
| `onMatchResponse` | `string` |  | The new onMatchResponse is the identifier of the RADIUS attribute group to return when the policy matches. |


**Responses:**

- `200` The response contains the updated policy. → `Adaptive_Policy_Management_Policy`
- `400` The template identifier is not a number, the policy identifier is not a valid UUID, or the request contains no changes or a value that is not valid. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy template or the policy does not exist. → `Adaptive_Policy_Management_ErrorResource`
- `409` The name is already in use, or the RADIUS attribute group of the policy cannot be changed. → `Adaptive_Policy_Management_ErrorResource`


---

### `GET` `/policyTemplates/{templateId}/policies/{policyId}/conditions`

**Get Conditions**

The service returns a page of the conditions of the specified policy. A request matches the policy only when it matches every condition.

operationId: `getAllConditionForPolicy`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `page` | query |  | `integer` | The page parameter selects the page to return. Page numbers start at 0, and the default is 0. |
| `size` | query |  | `integer` | The size parameter sets the number of items on each page, from 1 through 2000. The default is 10. |
| `sort` | query |  | `array` | The sort parameter names the field to sort by, optionally followed by a comma and the direction asc or desc, for example, name,desc. The direction defaults to asc. The pattern lists the fields that ca |
| `templateId` | path | ✓ | `integer` | The template identifier selects the policy template. The standard templates are 100 for DPSK policies and 200 for RADIUS policies. |
| `policyId` | path | ✓ | `string` | The policy identifier selects the policy. |


**Responses:**

- `200` The response contains a page of the conditions of the policy. → `Adaptive_Policy_Management_PagedResponseResourcePolicy Condition`
- `400` The template identifier is not a number, the policy identifier is not a valid UUID, or the sort is not valid. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy template or the policy does not exist. → `Adaptive_Policy_Management_ErrorResource`


---

### `POST` `/policyTemplates/{templateId}/policies/{policyId}/conditions`

**Create Condition**

The service adds a condition to the specified policy. The condition evaluates one attribute of the policy template, identified by templateAttributeId, and each attribute can be used only once in a policy. The criteriaType of evaluationRule must match the attributeType of the attribute.

operationId: `createPolicyCondition`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `templateId` | path | ✓ | `integer` | The template identifier selects the policy template. The standard templates are 100 for DPSK policies and 200 for RADIUS policies. |
| `policyId` | path | ✓ | `string` | The policy identifier selects the policy. |


**Request Body:** `Adaptive_Policy_Management_Policy Condition`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `_links` | `Adaptive_Policy_Management_Links` |  | The links point to related resources and are set by the service. |
| `evaluationRule` | `Adaptive_Policy_Management_Evaluation Criteria` | ✓ | The evaluation rule is the criterion that the attribute value must meet. The criteriaType must match the attributeType of the template attribute: StringCriteria for STRING, NumberCriteria for NUMBER, BooleanCriteria for BOOLEAN, and DateRangeCriteria |
| `id` | `string` |  | The identifier of the condition is set by the server. |
| `policyId` | `string` |  | The policy identifier is the identifier of the policy that the condition belongs to. The service sets it from the policy in the URL and ignores any value in a request. |
| `templateAttribute` | `Adaptive_Policy_Management_Dynamic Policy Template Attribute` |  | The template attribute is the attribute that the condition evaluates, as set by the server. |
| `templateAttributeId` | `integer` | ✓ | The template attribute identifier selects the attribute that the condition evaluates. The attribute must belong to the template of the policy and cannot be changed after the condition is created. |


**Responses:**

- `201` The condition was added to the policy. → `Adaptive_Policy_Management_Policy Condition`
- `400` The template identifier is not a number, the policy identifier is not a valid UUID, or the request body is not valid. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy template or the policy does not exist. → `Adaptive_Policy_Management_ErrorResource`
- `409` The attribute does not belong to the template or is already used in the policy, or the criteria do not match the attribute type. → `Adaptive_Policy_Management_ErrorResource`


---

### `DELETE` `/policyTemplates/{templateId}/policies/{policyId}/conditions/{conditionId}`

**Delete Condition**

The service deletes a condition from the specified policy. A policy must keep at least one condition, so its last condition cannot be deleted.

operationId: `deletePolicyConditions`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `templateId` | path | ✓ | `integer` | The template identifier selects the policy template. The standard templates are 100 for DPSK policies and 200 for RADIUS policies. |
| `policyId` | path | ✓ | `string` | The policy identifier selects the policy. |
| `conditionId` | path | ✓ | `string` | The condition identifier selects the policy condition. |


**Responses:**

- `200` The condition no longer exists, either because it was deleted or because it did not exist. The response has no body.
- `204` Nothing was deleted because the policy template does not exist. The response has no body.
- `400` The template identifier is not a number, or the policy or condition identifier is not a valid UUID. → `Adaptive_Policy_Management_ErrorResource`
- `409` The policy has fewer than two conditions, or it does not exist. → `Adaptive_Policy_Management_ErrorResource`


---

### `GET` `/policyTemplates/{templateId}/policies/{policyId}/conditions/{conditionId}`

**Get Condition**

The service retrieves a condition of the specified policy, including the template attribute it evaluates and the criteria that the attribute value must match.

operationId: `getConditionById`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `templateId` | path | ✓ | `integer` | The template identifier selects the policy template. The standard templates are 100 for DPSK policies and 200 for RADIUS policies. |
| `policyId` | path | ✓ | `string` | The policy identifier selects the policy. |
| `conditionId` | path | ✓ | `string` | The condition identifier selects the policy condition. |


**Responses:**

- `200` The response contains the requested condition. → `Adaptive_Policy_Management_Policy Condition`
- `400` The template identifier is not a number, or the policy or condition identifier is not a valid UUID. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy template, the policy, or the condition does not exist. → `Adaptive_Policy_Management_ErrorResource`


---

### `PATCH` `/policyTemplates/{templateId}/policies/{policyId}/conditions/{conditionId}`

**Update Policy Condition**

The service replaces the evaluation rule of a policy condition. The template attribute of a condition cannot be changed; to evaluate a different attribute, add a new condition.

operationId: `updateCondition`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `templateId` | path | ✓ | `integer` | The template identifier selects the policy template. The standard templates are 100 for DPSK policies and 200 for RADIUS policies. |
| `policyId` | path | ✓ | `string` | The policy identifier selects the policy. |
| `conditionId` | path | ✓ | `string` | The condition identifier selects the policy condition. |


**Request Body:** `Adaptive_Policy_Management_Policy Condition Update`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `evaluationRule` | `Adaptive_Policy_Management_Evaluation Criteria` |  | The evaluation rule is the criterion that the attribute value must meet. The criteriaType must match the attributeType of the template attribute: StringCriteria for STRING, NumberCriteria for NUMBER, BooleanCriteria for BOOLEAN, and DateRangeCriteria |


**Responses:**

- `200` The response contains the updated condition. → `Adaptive_Policy_Management_Policy Condition`
- `400` The template identifier is not a number, the policy or condition identifier is not a valid UUID, or the evaluation rule is not valid or does not match the attribute type. → `Adaptive_Policy_Management_ErrorResource`
- `404` The policy template, the policy, or the condition does not exist. → `Adaptive_Policy_Management_ErrorResource`
- `409` The regular expression in the evaluation rule is not valid. → `Adaptive_Policy_Management_ErrorResource`


---



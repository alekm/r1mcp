# Activities

> RUCKUS One API Reference

---


## Activities

*View platform information. Note: this group of endpoints is used to view activities data. They don't provide the means to manage configuration.*


*4 endpoints*


### `POST` `/activities/query`

**Query Activities**

Get activities by query criteria.

operationId: `findActivityList`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `rks-scopes` | header |  | `string` |  |


**Request Body:** `Activities_QueryData`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `fields` | `array` |  | List of fields to include in response. |
| `filters` | `object` |  | Filters to apply to query results as name and value pairs. |
| `page` | `integer` |  |  |
| `pageSize` | `integer` |  | Number of items per page for pagination. |
| `searchString` | `string` |  | The search string to match against target fields. |
| `searchTargetFields` | `array` |  | List of field names to search within. |
| `sortField` | `string` |  | Field name to use for sorting results. |
| `sortOrder` | `string` |  | Sort order direction for query results. |


**Responses:**

- `200` Successful operation → `Activities_QueryResponseActivityDto`
- `400` Invalid payload supplied → `Activities_ActivityErrorResponse`
- `404` Tenant ID not found → `Activities_ActivityErrorResponse`
- `501` Not implemented → `Activities_ActivityErrorResponse`


---

### `GET` `/activities/{activityId}`

**Access Activity by ID**

Retrieve detailed activity information by ID.

operationId: `getDetails`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `activityId` | path | ✓ | `string` |  |
| `rks-scopes` | header |  | `string` |  |
| `childrenDepth` | query |  | `integer` | Maximum depth of descendant activities to include in the children counts (1 = direct children only, 2 = children + grandchildren, …). Defaults to 1 (direct children only). Pass a higher value or omit  |


**Responses:**

- `200` Successful operation → `Activities_ActivityDto`
- `400` Invalid payload supplied → `Activities_ActivityErrorResponse`
- `404` Tenant ID not found → `Activities_ActivityErrorResponse`
- `501` Not implemented → `Activities_ActivityErrorResponse`


---

### `POST` `/activities/{activityId}/devices/query`

**Query Device Activities**

Get device activities by query criteria.

operationId: `findActivityDevices`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `activityId` | path | ✓ | `string` |  |


**Request Body:** `Activities_QueryData`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `fields` | `array` |  | List of fields to include in response. |
| `filters` | `object` |  | Filters to apply to query results as name and value pairs. |
| `page` | `integer` |  |  |
| `pageSize` | `integer` |  | Number of items per page for pagination. |
| `searchString` | `string` |  | The search string to match against target fields. |
| `searchTargetFields` | `array` |  | List of field names to search within. |
| `sortField` | `string` |  | Field name to use for sorting results. |
| `sortOrder` | `string` |  | Sort order direction for query results. |


**Responses:**

- `200` Successful operation → `Activities_QueryResponseDeviceDto`
- `400` Invalid payload supplied → `Activities_ActivityErrorResponse`
- `404` Tenant ID not found → `Activities_ActivityErrorResponse`
- `501` Not implemented → `Activities_ActivityErrorResponse`


---

### `PUT` `/activities/{activityId}/notifications`

**Replace Activity Notification**

Update activity notification options.

operationId: `updateActivityNotification`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `activityId` | path | ✓ | `string` |  |


**Request Body:** `Activities_NotificationData`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `enabled` | `boolean` |  | Indicates whether notifications are enabled for this activity. |
| `endpoint` | `string` |  | The endpoint URL where notifications will be sent. |
| `type` | `string` |  |  |


**Responses:**

- `200` Successful operation → `Activities_ActivityDto`
- `400` Invalid payload supplied → `Activities_ActivityErrorResponse`
- `404` Tenant ID not found → `Activities_ActivityErrorResponse`
- `501` Not implemented → `Activities_ActivityErrorResponse`


---



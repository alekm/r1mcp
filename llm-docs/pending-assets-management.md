# Pending Assets Management

> RUCKUS One API Reference

---


## Pending assets management

*Device provisioning and management APIs for access points and switches.*


*13 endpoints*


### `PATCH` `/deviceProvisions/aps`

**Update Access Points Status**

Updates the operational status of access points. This method will be removed no sooner than 03/30/2027. The following URL /pendingDevices/aps can be used for this content.

operationId: `addHiddenAccessPoints`


**Request Body:** `Pending_Assets_Management_DeviceManagementRequest`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `serials` | `array` | ✓ | List of device serial numbers to perform the action on. |
| `status` | `string` | ✓ | Management action to perform on the specified devices. |


**Responses:**

- `200` Access Points status updated successfully → `Pending_Assets_Management_DeviceManagementResponse`
- `400` Bad/malformed request. → `Pending_Assets_Management_ErrorResponse`
- `401` Unauthorized → `Pending_Assets_Management_ErrorResponse`
- `403` Forbidden → `Pending_Assets_Management_ErrorResponse`
- `404` Requested resource or related entity not found. → `Pending_Assets_Management_ErrorResponse`
- `500` Internal Server Error → `Pending_Assets_Management_ErrorResponse`


---

### `GET` `/deviceProvisions/aps/statusReports`

**Get AP Refresh Status**

Retrieve latest refresh status for access points. Returns filtered status report based on requested fields. This method will be removed no sooner than 03/30/2027. The following URL /pendingDevices/aps/statusReports can be used for this content.

operationId: `getApRefreshJob`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `fields` | query |  | `array` | Fields to include in response. Only refreshedTime is currently supported. If omitted, refreshedTime will be returned by default. |


**Responses:**

- `200` Successfully retrieved latest refresh status → `Pending_Assets_Management_FilteredRefreshJobResponse`
- `400` Bad/malformed request. → `Pending_Assets_Management_ErrorResponse`
- `401` Unauthorized → `Pending_Assets_Management_ErrorResponse`
- `403` Forbidden → `Pending_Assets_Management_ErrorResponse`
- `404` Requested resource or related entity not found. → `Pending_Assets_Management_ErrorResponse`
- `500` Internal Server Error → `Pending_Assets_Management_ErrorResponse`


---

### `PATCH` `/deviceProvisions/aps/statusReports`

**Refresh Access Points**

Initiates a refresh operation for access points and synchronizes the latest access point data to the database.  This method will be removed no sooner than 03/30/2027. The following URL /pendingDevices/aps/statusReports can be used for this content.

operationId: `triggerApRefreshAction`


**Request Body:** `Pending_Assets_Management_ActionStatusRequest`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `status` | `string` | ✓ |  |


**Responses:**

- `200` Refresh action triggered successfully → `Pending_Assets_Management_RefreshStatusReportResponse`
- `400` Bad/malformed request. → `Pending_Assets_Management_ErrorResponse`
- `401` Unauthorized → `Pending_Assets_Management_ErrorResponse`
- `403` Forbidden → `Pending_Assets_Management_ErrorResponse`
- `404` Requested resource or related entity not found. → `Pending_Assets_Management_ErrorResponse`
- `500` Internal Server Error → `Pending_Assets_Management_ErrorResponse`


---

### `PATCH` `/deviceProvisions/switches`

**Update Switch Status**

Updates the operational status of switches.

operationId: `addHiddenSwitches`


**Request Body:** `Pending_Assets_Management_DeviceManagementRequest`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `serials` | `array` | ✓ | List of device serial numbers to perform the action on. |
| `status` | `string` | ✓ | Management action to perform on the specified devices. |


**Responses:**

- `200` Switch status updated successfully → `Pending_Assets_Management_DeviceManagementResponse`
- `400` Bad/malformed request. → `Pending_Assets_Management_ErrorResponse`
- `401` Unauthorized → `Pending_Assets_Management_ErrorResponse`
- `403` Forbidden → `Pending_Assets_Management_ErrorResponse`
- `404` Requested resource or related entity not found. → `Pending_Assets_Management_ErrorResponse`
- `500` Internal Server Error → `Pending_Assets_Management_ErrorResponse`


---

### `GET` `/deviceProvisions/switches/statusReports`

**Get Switch Refresh Status**

Retrieve latest refresh status for switches. Returns filtered status report based on requested fields.

operationId: `getSwitchRefreshJob`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `fields` | query |  | `array` | Fields to include in response. Only refreshedTime is currently supported. If omitted, refreshedTime will be returned by default. |


**Responses:**

- `200` Successfully retrieved latest refresh status → `Pending_Assets_Management_FilteredRefreshJobResponse`
- `400` Bad/malformed request. → `Pending_Assets_Management_ErrorResponse`
- `401` Unauthorized → `Pending_Assets_Management_ErrorResponse`
- `403` Forbidden → `Pending_Assets_Management_ErrorResponse`
- `404` Requested resource or related entity not found. → `Pending_Assets_Management_ErrorResponse`
- `500` Internal Server Error → `Pending_Assets_Management_ErrorResponse`


---

### `PATCH` `/deviceProvisions/switches/statusReports`

**Refresh Switches**

Initiates a refresh operation for switches and synchronizes the latest switches data to the database.

operationId: `triggerSwitchRefreshAction`


**Request Body:** `Pending_Assets_Management_ActionStatusRequest`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `status` | `string` | ✓ |  |


**Responses:**

- `200` Refresh action triggered successfully → `Pending_Assets_Management_RefreshStatusReportResponse`
- `400` Bad/malformed request. → `Pending_Assets_Management_ErrorResponse`
- `401` Unauthorized → `Pending_Assets_Management_ErrorResponse`
- `403` Forbidden → `Pending_Assets_Management_ErrorResponse`
- `404` Requested resource or related entity not found. → `Pending_Assets_Management_ErrorResponse`
- `500` Internal Server Error → `Pending_Assets_Management_ErrorResponse`


---

### `PATCH` `/pendingDevices/aps`

**Update Pending AP Device State**

Updates the access state and/or visibility state of a pending AP device. accessState controls device restriction, visibilityState controls whether the device is hidden.

operationId: `updatePendingApState`


**Request Body:** `Pending_Assets_Management_UpdatePendingApStateRequest`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `accessState` | `string` |  | Specifies the access state for the device. |
| `serial` | `string` | ✓ | Unique serial number that identifies the device. |
| `visibilityState` | `string` |  | Specifies the visibility state for the device. |


**Responses:**

- `200` Request accepted. Returns the request ID for tracking. → `Pending_Assets_Management_RequestIdResponse`
- `400` Bad/malformed request. → `Pending_Assets_Management_ErrorResponse`
- `401` Unauthorized → `Pending_Assets_Management_ErrorResponse`
- `403` Forbidden → `Pending_Assets_Management_ErrorResponse`
- `404` Requested resource or related entity not found. → `Pending_Assets_Management_ErrorResponse`
- `500` Internal Server Error → `Pending_Assets_Management_ErrorResponse`


---

### `POST` `/pendingDevices/aps/csvFile`

**Import APs to the Pending Assets from CSV**

Import access points to the pending assets from CSV. The file must follow the CSV template from the R1 website and use UTF-8 encoding. When isRestrict is true, imported access points are restricted.

operationId: `importPendingApsFromCsv`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `isRestrict` | query |  | `string` | Restrict the imported access points (true) or not (false). |


**Request Body:** Yes

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `file` | `string` | ✓ | CSV file |


**Responses:**

- `200` Request accepted. Returns the request ID for tracking. → `Pending_Assets_Management_RequestIdResponse`
- `400` Bad/malformed request. → `Pending_Assets_Management_ErrorResponse`
- `401` Unauthorized → `Pending_Assets_Management_ErrorResponse`
- `403` Forbidden → `Pending_Assets_Management_ErrorResponse`
- `404` Requested resource or related entity not found. → `Pending_Assets_Management_ErrorResponse`
- `500` Internal Server Error → `Pending_Assets_Management_ErrorResponse`


---

### `GET` `/pendingDevices/aps/statusReports`

**Get AP Refresh Status**

Retrieve latest refresh status for access points. Returns filtered status report based on requested fields.

operationId: `getApRefreshJobForMspTenant`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `fields` | query |  | `array` | Fields to include in response. Only refreshedTime is currently supported. If omitted, refreshedTime will be returned by default. |


**Responses:**

- `200` Successfully retrieved latest refresh status → `Pending_Assets_Management_FilteredRefreshJobResponse`
- `400` Bad/malformed request. → `Pending_Assets_Management_ErrorResponse`
- `401` Unauthorized → `Pending_Assets_Management_ErrorResponse`
- `403` Forbidden → `Pending_Assets_Management_ErrorResponse`
- `404` Requested resource or related entity not found. → `Pending_Assets_Management_ErrorResponse`
- `500` Internal Server Error → `Pending_Assets_Management_ErrorResponse`


---

### `PATCH` `/pendingDevices/aps/statusReports`

**Refresh Access Points**

Initiates a refresh operation for access points and synchronizes the latest access point data to the database.

operationId: `triggerApRefreshActionForMspTenant`


**Request Body:** `Pending_Assets_Management_ActionStatusRequest`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `status` | `string` | ✓ |  |


**Responses:**

- `200` Refresh action triggered successfully → `Pending_Assets_Management_RefreshStatusReportResponse`
- `400` Bad/malformed request. → `Pending_Assets_Management_ErrorResponse`
- `401` Unauthorized → `Pending_Assets_Management_ErrorResponse`
- `403` Forbidden → `Pending_Assets_Management_ErrorResponse`
- `404` Requested resource or related entity not found. → `Pending_Assets_Management_ErrorResponse`
- `500` Internal Server Error → `Pending_Assets_Management_ErrorResponse`


---

### `POST` `/pendingDevices/customers/{customerId}/venues/{venueId}/apGroups/{apGroupId}/aps`

**Claim AP Asset to Associated MSP-EC Tenant**

Claims a pending access point asset from the MSP tenant to an associated MSP-EC tenant's venue and AP group. If the access point is restricted, it will be unrestricted before claiming.

operationId: `claimPendingApToAssociatedTenant`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `customerId` | path | ✓ | `string` | ID of the MSP-EC tenant to claim the AP to |
| `venueId` | path | ✓ | `string` | ID of the target venue within the MSP-EC tenant |
| `apGroupId` | path | ✓ | `string` | ID of the target AP group within the venue |


**Request Body:** `Pending_Assets_Management_ClaimApRequest`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `name` | `string` | ✓ | Device name |
| `serial` | `string` | ✓ | Unique serial number that identifies the device. |
| `tags` | `array` |  | Optional tags to associate with the AP. |


**Responses:**

- `200` Request accepted. Returns the request ID for tracking. → `Pending_Assets_Management_RequestIdResponse`
- `400` Bad/malformed request. → `Pending_Assets_Management_ErrorResponse`
- `401` Unauthorized → `Pending_Assets_Management_ErrorResponse`
- `403` Forbidden → `Pending_Assets_Management_ErrorResponse`
- `404` Requested resource or related entity not found. → `Pending_Assets_Management_ErrorResponse`
- `500` Internal Server Error → `Pending_Assets_Management_ErrorResponse`


---

### `GET` `/pendingDevices/settings`

**Get Pending Assets Settings**

Retrieve pending assets settings for the tenant.

operationId: `getPendingDeviceTenantRestrictSettings`


**Responses:**

- `200` Successfully retrieved pending assets settings → `Pending_Assets_Management_RestrictSettingsDto`
- `400` Bad/malformed request. → `Pending_Assets_Management_ErrorResponse`
- `401` Unauthorized → `Pending_Assets_Management_ErrorResponse`
- `403` Forbidden → `Pending_Assets_Management_ErrorResponse`
- `404` Requested resource or related entity not found. → `Pending_Assets_Management_ErrorResponse`
- `500` Internal Server Error → `Pending_Assets_Management_ErrorResponse`


---

### `PUT` `/pendingDevices/settings`

**Update Pending Assets Settings**

Update pending assets settings for the tenant.

operationId: `updatePendingDeviceTenantRestrictSettings`


**Request Body:** `Pending_Assets_Management_RestrictSettingsDto`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `isRestrict` | `boolean` |  | This only supports MSP tenants. When enabled, newly synchronized AP assets are automatically restricted to the tenant during refresh operation. |


**Responses:**

- `200` Pending assets settings updated successfully → `Pending_Assets_Management_RestrictSettingsDto`
- `400` Bad/malformed request. → `Pending_Assets_Management_ErrorResponse`
- `401` Unauthorized → `Pending_Assets_Management_ErrorResponse`
- `403` Forbidden → `Pending_Assets_Management_ErrorResponse`
- `404` Requested resource or related entity not found. → `Pending_Assets_Management_ErrorResponse`
- `500` Internal Server Error → `Pending_Assets_Management_ErrorResponse`


---



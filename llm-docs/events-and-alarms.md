# Events and Alarms

> RUCKUS One API Reference

---


## Events

*APIs for retrieving and managing event data.*


*6 endpoints*


### `GET` `/events/adminGroups/{adminGroupId}/latestLogins`

**Get Admin Members Last Logins**

Returns the last login of each member of an administrator group of the tenant who has a login record, sorted by email address. The request needs a Content-Type header of application/json or application/vnd.ruckus.v1+json even though it has no body. When no member has a login record, the response has status 200 and no body.

operationId: `adminGroupMemberLastLogin`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `adminGroupId` | path | ✓ | `string` | The ID of the administrator group. |


**Responses:**

- `200` The last login of each member that has a login record. → `Events_and_Alarms_Last Login Response`
- `415` The Content-Type header is missing, or it is not application/json or application/vnd.ruckus.v1+json. → `Events_and_Alarms_Request error response`
- `500` The last logins could not be read. The error code and message say what failed. → `Events_and_Alarms_Error Response`


---

### `POST` `/events/csvFiles`

**Export Events Within Date Range**

Exports the events of the tenant that match the search, filters, and date range as a CSV file, which is streamed in the response. The file starts with lines that describe the export, followed by a header line and one line for each event. The response names the file events_ followed by the export date and time.

operationId: `exportEvents`


**Request Body:** `Events_and_Alarms_Event export request`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `clientDateFormat` | `string` | ✓ | The date format to write the dates in the file with, as a date pattern such as MM/dd/yyyy. The service adds HH:mm:ss for the time. |
| `clientTimeZone` | `string` | ✓ | The time zone, as a region name such as America/Los_Angeles, to write the dates in the file in. |
| `detailLevel` | `string` |  | The highest detail level of the events to export: ba, it, su, or debug, from the least to the most detail. When omitted, only ba level events are exported. |
| `eventsPeriodForExport` | `Events_and_Alarms_Event export period` |  | The date range of the export: either fromTime and toTime, or from and units. When both pairs are sent, fromTime and toTime are used. When omitted, the export is not limited by date. |
| `fields` | `array` |  | The columns to write. The file has them in the listed order, whatever the order in the request. When omitted, the file has the first 8 listed columns, and raw_event when isSupport allows it. The raw_event column is written only when isSupport allows  |
| `filters` | `Events_and_Alarms_Event export filters` |  | The filters to apply. An event must match every filter. Each key is an event field with a list of values. |
| `isSupport` | `boolean` |  | Whether to write the raw_event column. When this is true and the service has not turned off raw event data, the file has the column if fields requests it or fields is omitted. |
| `searchString` | `string` |  | Text to find in the entity, network, message, AP MAC address, client MAC address, SSID, floor plan name, or AP name of each event. |
| `sortField` | `string` |  | The event field to sort by. When omitted, the order of the events is not specified. |
| `sortOrder` | `string` |  | The sort order, asc for ascending or desc for descending. The default is desc. |


**Responses:**

- `200` The CSV file of the matching events.
- `400` The body is missing or not valid JSON, or the fields list contains a column that is not allowed. Only a body that is not valid JSON gets a response body. → `Events_and_Alarms_Request error response`


---

### `POST` `/events/details/query`

**Get Events Details Data**

Returns the names of the related objects, such as the venue, access point, and network names, of the events with the given event IDs, reading each event from its index. Unlike POST /events/metas/query, it needs the indexName of each event from POST /events/query and no date range.

operationId: `getEventDetails`


**Request Body:** `Events_and_Alarms_Event detail query request`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `fields` | `array` | ✓ | The names of the related objects to return for each event. |
| `filters` | `Events_and_Alarms_Event detail query filters` | ✓ | The events to read. No date range is needed, because each event names its index. |


**Responses:**

- `200` The requested names for each event that was found. An event that was not found has no row. → `Events_and_Alarms_Event metadata query result`
- `400` The request body is not valid JSON, or a value has the wrong type. The framework rejects the request before the service reads it. → `Events_and_Alarms_Request error response`
- `500` The query failed in the service or in the search index. The error code and message say what failed. → `Events_and_Alarms_Error Response`


---

### `POST` `/events/metas/query`

**Get Events Meta Data**

Returns the names of the related objects, such as the venue, access point, and network names, of the events with the given event IDs or request IDs. Use the event IDs from POST /events/query. Unlike POST /events/details/query, it accepts request IDs and an optional date range instead of index names.

operationId: `getEventListMetaData`


**Request Body:** `Events_and_Alarms_Event metadata query request`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `fields` | `array` | ✓ | The names of the related objects to return for each event. |
| `filters` | `Events_and_Alarms_Event metadata query filters` | ✓ | The events to look up, by event ID or by request ID. Without either, the response has no rows. |


**Responses:**

- `200` The requested names for each event that was found. An event that was not found has no row. → `Events_and_Alarms_Event metadata query result`
- `400` The request body is not valid JSON, or a value has the wrong type. The framework rejects the request before the service reads it. → `Events_and_Alarms_Request error response`
- `500` The query failed in the service or in the search index. The error code and message say what failed. → `Events_and_Alarms_Error Response`


---

### `POST` `/events/query`

**Get Events**

Returns one page of the events of the tenant that match the search and filters, with the requested fields, newest first by default. Names of related objects, such as venueName, are returned by POST /events/metas/query, which the response lists in subsequentQueries. When the search index rejects the query, or the date range is outside what the tenant may query, the response is an empty page rather than an error.

operationId: `getEventList`


**Request Body:** `Events_and_Alarms_Event query request`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `detailLevel` | `string` |  | The highest detail level of the events to return: ba returns level 1, it returns levels 1 and 2, su returns levels 1 to 3, and debug returns levels 1 to 4. Events that have no level are always returned. When omitted, events of every level are returne |
| `fields` | `array` |  | The fields to return for each event. The id field is always returned. Names of related objects, such as venueName and apName, are returned by the query that the response lists in subsequentQueries. |
| `filters` | `Events_and_Alarms_Event query filters` |  | The filters to apply. An event must match every filter. Each key other than fromTime and toTime is an event field with a list of values. |
| `page` | `integer` |  | The page to return. Page numbers start at 1, and the default is 1. |
| `pageSize` | `integer` |  | The number of events on each page. The default is 20. The search returns only the first 10000 matching events, so a page that ends after the 10000th event returns no events. |
| `searchString` | `string` |  | Words to find in the event message. An event matches when its message contains every word. When MAC address search is enabled for the tenant and searchTargetFields is set, a full or partial MAC address such as 60:dd:8e is matched against searchTarget |
| `searchTargetFields` | `array` |  | The event fields to match a MAC address in searchString against, such as the access point and client MAC address fields. Otherwise it is ignored. |
| `sortField` | `string` |  | The event field to sort by. The default is event_datetime. |
| `sortOrder` | `string` |  | The sort order, asc for ascending or desc for descending. The default is desc. |


**Responses:**

- `200` One page of matching events, with the number of matching events. → `Events_and_Alarms_Event query result`
- `400` The request body is not valid JSON, or a value has the wrong type. The framework rejects the request before the service reads it. → `Events_and_Alarms_Request error response`
- `500` The query failed in the service or in the search index. The error code and message say what failed. → `Events_and_Alarms_Error Response`


---

### `POST` `/historicalClients/query`

**Get Historical Clients**

Returns one page of the clients found in the client events of the tenant, one row for each client MAC address, with the requested fields of the latest event of each client. The query finds at most 50 clients.

operationId: `getEventAggList`


**Request Body:** `Events_and_Alarms_Historical client query request`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `fields` | `array` |  | The fields to return for each client, taken from the latest event of the client. The id field is always returned. |
| `filters` | `Events_and_Alarms_Historical client query filters` |  | The filters to apply. A client event must match every filter. |
| `page` | `integer` |  | The page to return. Page numbers start at 1, and the default is 1. |
| `pageSize` | `integer` |  | The number of clients on each page. The default is 20. The query finds at most 50 clients in total, so a page size of 50 returns every client on one page. |
| `searchString` | `string` |  | Text to find anywhere in the searchTargetFields of the client events. A search string of more than 4 words is ignored. |
| `searchTargetFields` | `array` |  | The event fields to search for searchString, such as the host name, client MAC address, user name, and IP address fields. When omitted, the default fields of the search index are searched. A name that is not a stored event field is not searched. |
| `sortField` | `string` |  | The field to sort the clients by. The default is event_datetime. |
| `sortOrder` | `string` |  | The sort order, asc for ascending or desc for descending. The default is desc. |


**Responses:**

- `200` One page of matching clients, with the number of matching clients. → `Events_and_Alarms_Historical client query result`
- `400` The request body is not valid JSON, or a value has the wrong type. The framework rejects the request before the service reads it. → `Events_and_Alarms_Request error response`
- `500` The query failed in the service or in the search index. The error code and message say what failed. → `Events_and_Alarms_Error Response`


---



## Alarms

*APIs for retrieving and managing alarm data.*


*3 endpoints*


### `POST` `/alarms/metas/query`

**Get Alarms Meta Data**

Returns the names of the related objects, such as the venue, access point, and network names, of the alarms with the given alarm IDs. Use the alarm IDs from POST /alarms/query.

operationId: `getAlarmListMetaData`


**Request Body:** `Events_and_Alarms_Alarm metadata query request`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `fields` | `array` | ✓ | The names of the related objects to return for each alarm. |
| `filters` | `Events_and_Alarms_Alarm metadata query filters` | ✓ | The alarms to look up. |


**Responses:**

- `200` The requested names for each alarm that was found. An alarm that was not found has no row. → `Events_and_Alarms_Alarm metadata query result`
- `400` The request body is not valid JSON, or a value has the wrong type. The framework rejects the request before the service reads it. → `Events_and_Alarms_Request error response`
- `500` The body has no fields, no filters, or no filters.id, or the search failed. The error code and message say what failed. → `Events_and_Alarms_Error Response`


---

### `POST` `/alarms/query`

**Get Alarms**

Returns one page of the active or cleared alarms of the tenant that match the filters, with the requested fields, newest first by default. A filter key that is not a stored alarm field matches no alarms. When cleared alarms are enabled for the tenant, only alarms from the past 90 days are returned. When mspEcTenants and sortOrder are both set, the response instead has the number of active alarms of each of those MSP customer tenants.

operationId: `getAlarmList`


**Request Body:** `Events_and_Alarms_Alarm Request`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `fields` | `array` |  | The fields to return for each alarm. The alarm ID, event code, and startTime are always returned. Names of related objects, such as venueName and apName, are not in the rows: get them from POST /alarms/metas/query. |
| `filters` | `Events_and_Alarms_Alarm query filters` |  | The filters to apply. An alarm must match every filter. Each key is an alarm field with a list of values. |
| `mspEcTenants` | `array` |  | The IDs of the MSP customer tenants to count active alarms for. When it is set together with sortOrder, the response has only mspEcAlarmCountList. |
| `page` | `integer` |  | The page to return. Page numbers start at 1, and the default is 1. |
| `pageSize` | `integer` |  | The number of alarms on each page. The default is 20. The search returns only the first 10000 matching alarms, so a page that ends after the 10000th alarm fails with status 500. |
| `sortField` | `string` |  | The alarm field to sort by. The default is startTime. |
| `sortOrder` | `string` |  | The sort order, asc for ascending or desc for descending. The default is desc. With mspEcTenants, it is required and sets the order of the counts. |


**Responses:**

- `200` One page of matching alarms with the number of matching alarms, or the alarm counts of the MSP customer tenants. → `Events_and_Alarms_Alarm Data`
- `400` The request body is not valid JSON, or a value has the wrong type. The framework rejects the request before the service reads it. → `Events_and_Alarms_Request error response`
- `500` The query failed, or filters.alarmType is not valid. The error code and message say what failed. → `Events_and_Alarms_Error Response`


---

### `PATCH` `/alarms/{alarmId}`

**Clear Alarm**

Clears the active alarm with the given ID and records the clear, with the optional comment, in an audit event. The body is optional, and the response has no body. An alarm that does not exist can also return status 204.

operationId: `clearAlarm`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `alarmId` | path | ✓ | `string` | The ID of the alarm to clear. |


**Request Body:** `Events_and_Alarms_Clear alarm request`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `comments` | `string` |  | A comment about why the alarm is cleared. The service records it in the audit event of the clear. |


**Responses:**

- `204` The alarm is cleared, or no alarm has the ID. The response has no body.
- `400` The body is not valid JSON. The error code and message say what is wrong. → `Events_and_Alarms_Error Response`
- `403` The caller may not clear this alarm. The error code and message say why. → `Events_and_Alarms_Error Response`
- `500` The alarm could not be cleared. The error code and message say what failed. → `Events_and_Alarms_Error Response`


---



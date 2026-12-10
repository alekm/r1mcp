# MAC Registration

> RUCKUS One API Reference

---


## MAC registration

*Operations for managing MAC address registrations within registration pools, and for listing the registration pools associated with a wireless network. MAC registrations allow devices to be authenticated and granted network access based on their MAC address.*


*9 endpoints*


### `DELETE` `/macRegistrationPools/{poolId}/registrations`

**Delete the Specific MAC Registrations**

This method will be removed no sooner than 08/31/2026 and application/json is currently tied to application/vnd.ruckus.v1.1+json.

operationId: `deleteRegistrations`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `poolId` | path | ✓ | `string` | The identifier of the registration pool. |


**Request Body:** Yes


**Responses:**

- `200` Registration deleted → `MAC_Registration_EmptyResponse`
- `202` The registration bulk delete request is in progress → `MAC_Registration_OperationResponse`
- `400` Invalid ids supplied → `MAC_Registration_ApiError`


---

### `GET` `/macRegistrationPools/{poolId}/registrations`

**List MAC Registrations in Pool**

List the MAC registrations in the registration pool, one page at a time. A pool that does not exist returns an empty page. The call changes nothing.

operationId: `listAllRegistrations`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `page` | query |  | `integer` | The index of the page to return. Pages start at 0, and the default is 0. A negative value, or a value that is not a number, is treated as 0. |
| `size` | query |  | `integer` | The number of items on each page, from 1 to 2000. The default is 20. A value above 2000 is treated as 2000. A value below 1, or a value that is not a number, is treated as 20. |
| `sort` | query |  | `array` | The property to sort by, optionally followed by a comma and asc or desc, for example macAddress,desc. The direction defaults to asc. Repeat the parameter to sort by more than one property. When sort i |
| `poolId` | path | ✓ | `string` | The identifier of the registration pool. |


**Responses:**

- `200` One page of the MAC registrations in the pool. → `MAC_Registration_PageRegistration`
- `400` The pool identifier in the path is not a UUID. → `MAC_Registration_ApiError`
- `401` The request does not identify a tenant, for example because the bearer token is missing. The response has no body.


---

### `POST` `/macRegistrationPools/{poolId}/registrations`

**Create a MAC Registration in the Specified Registration Pool**

This method will be removed no sooner than 08/31/2026 and application/json is currently tied to application/vnd.ruckus.v1.1+json.

operationId: `createRegistration`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `poolId` | path | ✓ | `string` | The identifier of the registration pool. |


**Request Body:** `MAC_Registration_Registration`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `_links` | `MAC_Registration_Links` |  | Hypermedia links to related resources, such as the self link of this resource. Set by the service. |
| `createdDate` | `string` |  | The date and time when this registration was created. Set by the service. |
| `deviceName` | `string` |  | The name of the device. |
| `email` | `string` |  | The email to associate with this device. |
| `expirationDate` | `string` |  | The date and time when this registration expires. It must be in the future. When it is omitted and the pool has expiration enabled, the service sets it from the expiration settings of the pool. |
| `id` | `string` |  | The unique identifier for this MAC registration. Set by the service. |
| `isReferenced` | `boolean` |  | Whether an identity is linked to this registration. Set by the service. |
| `location` | `string` |  | The location of this device. |
| `macAddress` | `string` | ✓ | The MAC address of the device. It is required when the registration is created and cannot be changed afterwards. |
| `revoked` | `boolean` |  | Whether this MAC registration is revoked. |
| `username` | `string` |  | A username for this device. It does not identify a user who has gone through a real authentication process. |


**Responses:**

- `201` Registration created → `MAC_Registration_Registration`
- `202` The registration create request is in progress → `MAC_Registration_OperationResponse`
- `400` Invalid content supplied → `MAC_Registration_ApiError`
- `419` Exceed max registrations of the pool → `MAC_Registration_ApiError`


---

### `POST` `/macRegistrationPools/{poolId}/registrations/csvFile`

**Import MAC Registrations with the Specified Registration Pool**

This method will be removed no sooner than 08/31/2026 and application/json is currently tied to application/vnd.ruckus.v1.1+json.

operationId: `importRegistrations`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `poolId` | path | ✓ | `string` | The identifier of the registration pool. |


**Request Body:** Yes

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `file` | `string` | ✓ |  |


**Responses:**

- `201` Registration pools created
- `202` The registration import request is in progress → `MAC_Registration_OperationResponse`
- `400` Invalid content supplied → `MAC_Registration_ApiError`
- `413` Payload too large → `MAC_Registration_ApiError`
- `419` Exceed max registrations of the pool → `MAC_Registration_ApiError`


---

### `POST` `/macRegistrationPools/{poolId}/registrations/query`

**Search MAC Registrations by Criteria**

Search the MAC registrations in the registration pool for the registrations that match the criteria in the body, one page at a time. A pool that does not exist returns an empty page. The call changes nothing.

operationId: `searchRegistrations`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `page` | query |  | `integer` | The index of the page to return. Pages start at 0, and the default is 0. A negative value, or a value that is not a number, is treated as 0. |
| `size` | query |  | `integer` | The number of items on each page, from 1 to 2000. The default is 20. A value above 2000 is treated as 2000. A value below 1, or a value that is not a number, is treated as 20. |
| `sort` | query |  | `array` | The property to sort by, optionally followed by a comma and asc or desc, for example macAddress,desc. The direction defaults to asc. Repeat the parameter to sort by more than one property. When sort i |
| `poolId` | path | ✓ | `string` | The identifier of the registration pool. |


**Request Body:** `MAC_Registration_SearchDto`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `dataOption` | `string` | ✓ | How the criteria combine. The value all, in lower case, means that a result must match every criterion. |
| `searchCriteriaList` | `array` |  | The criteria that the results must match. When the list is omitted or empty, the query returns everything in its scope: every pool in the tenant, or every MAC registration in the pool. |


**Responses:**

- `200` One page of the MAC registrations that match the criteria. → `MAC_Registration_PageRegistration`
- `400` The request body is not valid JSON or does not match the query schema. Also returned when the pool identifier is not a UUID. → `MAC_Registration_ApiError`
- `401` The request does not identify a tenant, for example because the bearer token is missing. The response has no body.


---

### `DELETE` `/macRegistrationPools/{poolId}/registrations/{id}`

**Delete the Specific MAC Registration**

This method will be removed no sooner than 08/31/2026 and application/json is currently tied to application/vnd.ruckus.v1.1+json.

operationId: `deleteRegistration`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `id` | path | ✓ | `string` | The identifier of the MAC registration. |
| `poolId` | path | ✓ | `string` | The identifier of the registration pool. |


**Responses:**

- `200` Registration deleted → `MAC_Registration_EmptyResponse`
- `202` The registration delete request is in progress → `MAC_Registration_OperationResponse`
- `400` Invalid id supplied → `MAC_Registration_ApiError`
- `404` MAC registration not found → `MAC_Registration_ApiError`
- `409` The Registration associated with other resources is not allowed to be deleted → `MAC_Registration_ApiError`


---

### `GET` `/macRegistrationPools/{poolId}/registrations/{id}`

**Returns the Specific MAC Registration**

Return one MAC registration by its identifier, including its expiration date and revocation state. The call changes nothing.

operationId: `getRegistrationById`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `id` | path | ✓ | `string` | The identifier of the MAC registration. |
| `poolId` | path | ✓ | `string` | The identifier of the registration pool. The service finds the registration by its own identifier and uses this value only in the returned self link. |


**Responses:**

- `200` The MAC registration. → `MAC_Registration_Registration`
- `400` The registration or pool identifier is not a UUID. → `MAC_Registration_ApiError`
- `404` No MAC registration has this identifier. The response has no body.


---

### `PATCH` `/macRegistrationPools/{poolId}/registrations/{id}`

**Update Properties in the Specific MAC Registration**

This method will be removed no sooner than 08/31/2026 and application/json is currently tied to application/vnd.ruckus.v1.1+json.

operationId: `updateRegistration`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `id` | path | ✓ | `string` | The identifier of the MAC registration. |
| `poolId` | path | ✓ | `string` | The identifier of the registration pool. |


**Request Body:** `MAC_Registration_Registration`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `_links` | `MAC_Registration_Links` |  | Hypermedia links to related resources, such as the self link of this resource. Set by the service. |
| `createdDate` | `string` |  | The date and time when this registration was created. Set by the service. |
| `deviceName` | `string` |  | The name of the device. |
| `email` | `string` |  | The email to associate with this device. |
| `expirationDate` | `string` |  | The date and time when this registration expires. It must be in the future. When it is omitted and the pool has expiration enabled, the service sets it from the expiration settings of the pool. |
| `id` | `string` |  | The unique identifier for this MAC registration. Set by the service. |
| `isReferenced` | `boolean` |  | Whether an identity is linked to this registration. Set by the service. |
| `location` | `string` |  | The location of this device. |
| `macAddress` | `string` | ✓ | The MAC address of the device. It is required when the registration is created and cannot be changed afterwards. |
| `revoked` | `boolean` |  | Whether this MAC registration is revoked. |
| `username` | `string` |  | A username for this device. It does not identify a user who has gone through a real authentication process. |


**Responses:**

- `200` MAC registration updated → `MAC_Registration_Registration`
- `202` The registration update request is in progress → `MAC_Registration_OperationResponse`
- `400` Invalid id or content supplied → `MAC_Registration_ApiError`
- `404` MAC registration not found → `MAC_Registration_ApiError`


---

### `GET` `/wifiNetworks/{networkId}/macRegistrationPools`

**Get Pools by Network ID**

List the registration pools associated with the wireless network, one page at a time. A network with no associated pools returns an empty page. The call changes nothing.

operationId: `getPoolsByNetworkId`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `networkId` | path | ✓ | `string` | The identifier of the wireless network. |
| `page` | query |  | `integer` | The index of the page to return. Pages start at 0, and the default is 0. A negative value, or a value that is not a number, is treated as 0. |
| `size` | query |  | `integer` | The number of items on each page, from 1 to 2000. The default is 20. A value above 2000 is treated as 2000. A value below 1, or a value that is not a number, is treated as 20. |
| `sort` | query |  | `array` | The property to sort by, optionally followed by a comma and asc or desc, for example pool.name,desc. The direction defaults to asc. Repeat the parameter to sort by more than one property. When sort is |


**Responses:**

- `200` One page of the registration pools associated with the network. → `MAC_Registration_PagePool`
- `401` The request does not identify a tenant, for example because the bearer token is missing. The response has no body.


---



## Registration pools

*Operations for managing registration pools and associating them with identity groups. Registration pools are containers that hold MAC address registrations and define access policies for devices.*


*9 endpoints*


### `POST` `/identityGroups/{identityGroupId}/macRegistrationPools`

**Create Pool with Identity Group**

Create a registration pool that belongs to the identity group. The service checks the pool settings before it accepts the request, then creates the pool asynchronously.

operationId: `createPoolWithIdentityGroup`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `identityGroupId` | path | ✓ | `string` | The identifier of the identity group that the new pool belongs to. It replaces any identity group in the body. |


**Request Body:** `MAC_Registration_Pool`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `_links` | `MAC_Registration_Links` |  | Hypermedia links to related resources, such as the self link of this resource. Set by the service. |
| `autoCleanup` | `boolean` |  | A toggle determining whether MAC registrations that are 24 hours past the expiration time will be automatically removed from the pool. |
| `createdDate` | `string` |  | The date and time when this pool was created. Set by the service. |
| `defaultAccess` | `string` |  | The type of default access. |
| `description` | `string` |  | A description of the pool. |
| `expirationDate` | `string` |  | The date and time when new MAC registrations expire. It must be in the future. Required when expirationEnabled is true and expirationType is SPECIFIED_DATE. |
| `expirationEnabled` | `boolean` |  | Whether new MAC registrations in this pool get an expiration date. When it is true, expirationType is required. |
| `expirationOffset` | `integer` |  | The number of time units, in the unit that expirationType names, after which a new MAC registration expires. Required when expirationEnabled is true and expirationType is one of the AFTER_TIME types, such as DAYS_AFTER_TIME. |
| `expirationType` | `string` |  | The rule that sets the expiration date of a new MAC registration. Required when expirationEnabled is true. |
| `id` | `string` |  | The unique identifier for this pool. Set by the service. |
| `identityGroupId` | `string` |  | The identity group of this pool. When the pool is created through an identity group, the identity group in the path replaces this value. |
| `identityId` | `string` |  | The single identity policy of this pool. |
| `isReferenced` | `boolean` |  | Whether the pool has any associations, such as identities or switches. Set by the service. |
| `name` | `string` | ✓ | The unique reference name of the pool. |
| `networkCount` | `integer` |  | The number of wireless networks associated with this pool. Set by the service. |
| `policySetId` | `string` |  | The policy set of this pool. |
| `registrationCount` | `integer` |  | The number of MAC registrations in the pool. Set by the service. |
| `ssidRegex` | `string` |  | A regular expression that selects the SSIDs this registration pool allows access to. |
| `switchAAACount` | `integer` |  | The number of switch AAA associations for this pool. Set by the service. |


**Responses:**

- `202` The service has accepted the request and will create the pool asynchronously. The body has the request identifier and the identifier of the new pool. The pool name must be unique in the tenant, and the tenant must be below its pool limit; a request that breaks either rule fails after it is accepted. Each call is a new create request, so check whether the pool exists before you retry. → `MAC_Registration_OperationResponse`
- `400` The pool settings are not valid, for example expiration is enabled and no expiration type is set. → `MAC_Registration_ApiError`


---

### `GET` `/macRegistrationPools`

**List Registration Pools**

List the registration pools in the tenant, one page at a time. The call changes nothing.

operationId: `listAllPools`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `page` | query |  | `integer` | The index of the page to return. Pages start at 0, and the default is 0. A negative value, or a value that is not a number, is treated as 0. |
| `size` | query |  | `integer` | The number of items on each page, from 1 to 2000. The default is 20. A value above 2000 is treated as 2000. A value below 1, or a value that is not a number, is treated as 20. |
| `sort` | query |  | `array` | The property to sort by, optionally followed by a comma and asc or desc, for example name,desc. The direction defaults to asc. Repeat the parameter to sort by more than one property. When sort is omit |


**Responses:**

- `200` One page of the registration pools in the tenant. → `MAC_Registration_PagePool`
- `401` The request does not identify a tenant, for example because the bearer token is missing. The response has no body.


---

### `POST` `/macRegistrationPools`

**Create a Registration Pool**

This method will be removed no sooner than 08/31/2026 and application/json is currently tied to application/vnd.ruckus.v1.1+json.

operationId: `createPool`


**Request Body:** `MAC_Registration_Pool`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `_links` | `MAC_Registration_Links` |  | Hypermedia links to related resources, such as the self link of this resource. Set by the service. |
| `autoCleanup` | `boolean` |  | A toggle determining whether MAC registrations that are 24 hours past the expiration time will be automatically removed from the pool. |
| `createdDate` | `string` |  | The date and time when this pool was created. Set by the service. |
| `defaultAccess` | `string` |  | The type of default access. |
| `description` | `string` |  | A description of the pool. |
| `expirationDate` | `string` |  | The date and time when new MAC registrations expire. It must be in the future. Required when expirationEnabled is true and expirationType is SPECIFIED_DATE. |
| `expirationEnabled` | `boolean` |  | Whether new MAC registrations in this pool get an expiration date. When it is true, expirationType is required. |
| `expirationOffset` | `integer` |  | The number of time units, in the unit that expirationType names, after which a new MAC registration expires. Required when expirationEnabled is true and expirationType is one of the AFTER_TIME types, such as DAYS_AFTER_TIME. |
| `expirationType` | `string` |  | The rule that sets the expiration date of a new MAC registration. Required when expirationEnabled is true. |
| `id` | `string` |  | The unique identifier for this pool. Set by the service. |
| `identityGroupId` | `string` |  | The identity group of this pool. When the pool is created through an identity group, the identity group in the path replaces this value. |
| `identityId` | `string` |  | The single identity policy of this pool. |
| `isReferenced` | `boolean` |  | Whether the pool has any associations, such as identities or switches. Set by the service. |
| `name` | `string` | ✓ | The unique reference name of the pool. |
| `networkCount` | `integer` |  | The number of wireless networks associated with this pool. Set by the service. |
| `policySetId` | `string` |  | The policy set of this pool. |
| `registrationCount` | `integer` |  | The number of MAC registrations in the pool. Set by the service. |
| `ssidRegex` | `string` |  | A regular expression that selects the SSIDs this registration pool allows access to. |
| `switchAAACount` | `integer` |  | The number of switch AAA associations for this pool. Set by the service. |


**Responses:**

- `201` Registration pool created → `MAC_Registration_Pool`
- `202` The registration pool create request is in progress → `MAC_Registration_OperationResponse`
- `400` Invalid pool content → `MAC_Registration_ApiError`
- `419` Exceed max pools per tenant → `MAC_Registration_ApiError`


---

### `POST` `/macRegistrationPools/query`

**Search Registration Pools by Criteria**

Search the registration pools in the tenant for the pools that match the criteria in the body, one page at a time. The call changes nothing.

operationId: `searchPools`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `page` | query |  | `integer` | The index of the page to return. Pages start at 0, and the default is 0. A negative value, or a value that is not a number, is treated as 0. |
| `size` | query |  | `integer` | The number of items on each page, from 1 to 2000. The default is 20. A value above 2000 is treated as 2000. A value below 1, or a value that is not a number, is treated as 20. |
| `sort` | query |  | `array` | The property to sort by, optionally followed by a comma and asc or desc, for example name,desc. The direction defaults to asc. Repeat the parameter to sort by more than one property. When sort is omit |


**Request Body:** `MAC_Registration_SearchDto`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `dataOption` | `string` | ✓ | How the criteria combine. The value all, in lower case, means that a result must match every criterion. |
| `searchCriteriaList` | `array` |  | The criteria that the results must match. When the list is omitted or empty, the query returns everything in its scope: every pool in the tenant, or every MAC registration in the pool. |


**Responses:**

- `200` One page of the registration pools that match the criteria. → `MAC_Registration_PagePool`
- `400` The request body is not valid JSON or does not match the query schema. → `MAC_Registration_ApiError`
- `401` The request does not identify a tenant, for example because the bearer token is missing. The response has no body.


---

### `DELETE` `/macRegistrationPools/{id}`

**Delete the Specific Registration Pool**

This method will be removed no sooner than 08/31/2026 and application/json is currently tied to application/vnd.ruckus.v1.1+json.

operationId: `deletePool`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `id` | path | ✓ | `string` | The identifier of the registration pool. |


**Responses:**

- `200` Registration pool deleted → `MAC_Registration_EmptyResponse`
- `202` The registration pool delete request is in progress → `MAC_Registration_OperationResponse`
- `400` Invalid id supplied → `MAC_Registration_ApiError`
- `404` Registration pool not found → `MAC_Registration_ApiError`
- `409` The Registration pool associated with other resources is not allowed to be deleted → `MAC_Registration_ApiError`


---

### `GET` `/macRegistrationPools/{id}`

**Returns the Specific Registration Pool**

Return one registration pool by its identifier, including its expiration settings and its registration and network counts. The call changes nothing.

operationId: `getPoolById`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `id` | path | ✓ | `string` | The identifier of the registration pool. |


**Responses:**

- `200` The registration pool. → `MAC_Registration_Pool`
- `400` The pool identifier is not a UUID. → `MAC_Registration_ApiError`
- `404` No registration pool has this identifier. The response has no body.


---

### `PATCH` `/macRegistrationPools/{id}`

**Update Properties in the Specific Registration Pool**

This method will be removed no sooner than 08/31/2026 and application/json is currently tied to application/vnd.ruckus.v1.1+json.

operationId: `updatePool`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `id` | path | ✓ | `string` | The identifier of the registration pool. |


**Request Body:** `MAC_Registration_Pool`

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `_links` | `MAC_Registration_Links` |  | Hypermedia links to related resources, such as the self link of this resource. Set by the service. |
| `autoCleanup` | `boolean` |  | A toggle determining whether MAC registrations that are 24 hours past the expiration time will be automatically removed from the pool. |
| `createdDate` | `string` |  | The date and time when this pool was created. Set by the service. |
| `defaultAccess` | `string` |  | The type of default access. |
| `description` | `string` |  | A description of the pool. |
| `expirationDate` | `string` |  | The date and time when new MAC registrations expire. It must be in the future. Required when expirationEnabled is true and expirationType is SPECIFIED_DATE. |
| `expirationEnabled` | `boolean` |  | Whether new MAC registrations in this pool get an expiration date. When it is true, expirationType is required. |
| `expirationOffset` | `integer` |  | The number of time units, in the unit that expirationType names, after which a new MAC registration expires. Required when expirationEnabled is true and expirationType is one of the AFTER_TIME types, such as DAYS_AFTER_TIME. |
| `expirationType` | `string` |  | The rule that sets the expiration date of a new MAC registration. Required when expirationEnabled is true. |
| `id` | `string` |  | The unique identifier for this pool. Set by the service. |
| `identityGroupId` | `string` |  | The identity group of this pool. When the pool is created through an identity group, the identity group in the path replaces this value. |
| `identityId` | `string` |  | The single identity policy of this pool. |
| `isReferenced` | `boolean` |  | Whether the pool has any associations, such as identities or switches. Set by the service. |
| `name` | `string` | ✓ | The unique reference name of the pool. |
| `networkCount` | `integer` |  | The number of wireless networks associated with this pool. Set by the service. |
| `policySetId` | `string` |  | The policy set of this pool. |
| `registrationCount` | `integer` |  | The number of MAC registrations in the pool. Set by the service. |
| `ssidRegex` | `string` |  | A regular expression that selects the SSIDs this registration pool allows access to. |
| `switchAAACount` | `integer` |  | The number of switch AAA associations for this pool. Set by the service. |


**Responses:**

- `200` Registration pool updated → `MAC_Registration_Pool`
- `202` The registration pool update request is in progress → `MAC_Registration_OperationResponse`
- `400` Invalid id supplied → `MAC_Registration_ApiError`
- `404` Registration pool not found → `MAC_Registration_ApiError`


---

### `DELETE` `/macRegistrationPools/{id}/policySets/{policySetId}`

**Remove Policy Set from Pool**

Remove the policy set from the registration pool, so that the pool has no policy set.

operationId: `macPoolRemovePolicySetId`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `id` | path | ✓ | `string` | The identifier of the registration pool. |
| `policySetId` | path | ✓ | `string` | The identifier of the policy set to remove. The service does not compare it with the policy set of the pool, and removes whichever policy set the pool has. |


**Responses:**

- `202` The service has accepted the request and will remove the policy set from the pool asynchronously. The body has the request identifier. Repeating the request has no further effect. → `MAC_Registration_OperationResponse`
- `404` Registration pool not found → `MAC_Registration_ApiError`


---

### `PUT` `/macRegistrationPools/{id}/policySets/{policySetId}`

**Change Policy Set for Pool**

Assign the policy set to the registration pool, replacing any policy set that the pool already has. The request has no body. The service does not check that the policy set exists.

operationId: `macPoolUpdatePolicySetId`


**Parameters:**

| Name | In | Required | Type | Description |
|------|----|:--------:|------|-------------|
| `id` | path | ✓ | `string` | The identifier of the registration pool. |
| `policySetId` | path | ✓ | `string` | The identifier of the policy set to assign to the pool. |


**Responses:**

- `202` The service has accepted the request and will assign the policy set to the pool asynchronously. The body has the request identifier. Repeating the request with the same policy set has no further effect. → `MAC_Registration_OperationResponse`
- `404` Registration pool not found → `MAC_Registration_ApiError`


---



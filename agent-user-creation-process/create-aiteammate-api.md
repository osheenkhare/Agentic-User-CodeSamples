# Create an AI teammate (Microsoft Graph beta)

Create an AI teammate in the signed-in user's tenant from an existing agent identity blueprint. An AI teammate is
an agent user in Microsoft Entra ID with its own display name, user principal name (UPN), mailbox address, sponsors/manager and profile photo.

A single Graph API call can be used to create an AI Teammate.
**POST https://graph.microsoft.com/beta/aiTeammateManagement/aiTeammates**

> **Note:** You need an agent identity blueprint to create an AI teammate. For steps to create and configure one, see
> the [Appendix](#appendix).

This API call triggers an async operation. The response's `Location` header points to an
[aiTeammateLifecycleOperation](#aiteammatelifecycleoperation-resource). You can optionally poll that URL until the operation reaches a
terminal status (`succeeded` or `failed`). You will also receive lifecycle notifications on the callback URL of your blueprint as the AI teammate is being provisioned.

- [Create aiTeammate](#create-aiteammate)
- [Get aiTeammateLifecycleOperation](#get-aiteammatelifecycleoperation)
- [Resources and enumerations](#resources-and-enumerations)
- [End-to-end example](#end-to-end-example)
- [Appendix](#appendix)
    - [Create a blueprint registration](#create-a-blueprint-registration)
    - [Set communication config for blueprint registration](#set-communication-config-for-blueprint-registration)
    - [Set inheritable permissions](#set-inheritable-permissions)
    - [Acquire a token for an AI teammate](#acquire-a-token-for-an-ai-teammate)

---

## Create aiTeammate

### Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission
only if your app requires it.

| Permission type                        | Least privileged permission  | Higher privileged permissions                                         |
|:---------------------------------------|:-----------------------------|:----------------------------------------------------------------------|
| Delegated (work or school account)     | AiTeammate.ManageSelected    | AgentIdUser.ReadWrite.IdentityParentedBy, AgentIdUser.ReadWrite.All   |
| Delegated (personal Microsoft account) | Not supported.               | Not supported.                                                        |
| Application                            | Not supported.               | Not supported.                                                        |

In addition to the permission, the following must be true for the request to succeed:

- The agent identity blueprint must be enabled for AI teammate creation in the tenant, and the signed-in user and
  calling application must be allowed to use it. (MSFT will do manual onboarding of your blueprint right now. Soon, this will be self-serve.)

### HTTP request

```http
POST https://graph.microsoft.com/beta/aiTeammateManagement/aiTeammates
```

### Request headers

| Name          | Description                  |
|:--------------|:-----------------------------|
| Authorization | Bearer {token}. Required.    |
| Content-Type  | application/json. Required.  |

### Request body

In the request body, supply a JSON representation of the following properties.

| Property                 | Type              | Required | Description |
|:-------------------------|:------------------|:---------|:------------|
| agentIdentityBlueprintId | String            | Yes      | The application (client) ID of the agent identity blueprint to create the AI teammate from. Must be a GUID. |
| displayName              | String            | Yes      | The display name of the AI teammate. Must not contain words blocked by the tenant's group/user naming policy. |
| upn | String | Yes | The user principal name for the AI teammate, for example `contoso-helper@contoso.onmicrosoft.com`. For simplicity, reuse the domain of the manager. |
| usageLocation            | String            | Yes      | A two-letter country code (ISO 3166-1 alpha-2), for example `US`. Required for license assignment. |
| sponsorUserIds           | String collection | Yes      | Microsoft Entra object IDs of the users to assign as sponsors of the AI teammate. Must contain at least one value; each value must be a GUID. |
| mail                     | String            | No       | The email address of the AI teammate. Must be a valid email address. When omitted, the default address assigned during provisioning is used. |
| profileIcon              | String            | No       | Base64-encoded profile image, **without** a `data:` URI prefix. The decoded image must not exceed 4 MB. |
| m365TitleId              | String            | No       | Reserved for future use. Do not set. |


### Response

If successful, this method returns a `202 Accepted` response code with an empty body. The `Location` header contains
the URL of the [aiTeammateLifecycleOperation](#aiteammatelifecycleoperation-resource) that tracks creation.

```http
HTTP/1.1 202 Accepted
Location: https://graph.microsoft.com/beta/aiTeammateManagement/lifecycleOperations('create_7f3b0a52-1d7e-4c2b-9a63-0b8a8d2f4e11')
```

> **Note:** The create request is not idempotent. Each accepted request starts a new creation operation. If you
> don't receive a response (for example, because of a network timeout), don't blindly retry. Instead, check whether the
> AI teammate's UPN now exists in the directory; a retry with a UPN that is already in use fails with `409 Conflict`.

### Errors

Errors use the standard Microsoft Graph [error response format](https://learn.microsoft.com/graph/errors).

| HTTP status        | When it occurs |
|:-------------------|:---------------|
| `400 Bad Request`  | The body is missing or malformed; a required property is missing; a GUID property isn't a valid GUID; `sponsorUserIds` is empty; `mail` or `upn` isn't a valid email address; `usageLocation` isn't a two-letter code; `profileIcon` isn't valid base64 or exceeds 4 MB; `displayName` (or another name value) violates the tenant naming policy; the UPN is invalid or its domain isn't a verified, cloud-managed domain in the tenant. |
| `401 Unauthorized` | The access token is missing, expired, or invalid. |
| `403 Forbidden` | The token lacks a required permission; AI teammate creation isn't enabled for the tenant; the blueprint isn't allowed for the tenant, signed-in user, or calling application; the tenant has reached the AI teammate custom limit for the blueprint; or the tenant's onboarding policy doesn't allow the blueprint. |
| `409 Conflict`     | The requested UPN is already in use. |
| `429 Too Many Requests` | The request was throttled. Retry after the interval in the `Retry-After` header. |
| `5xx`              | A transient service error. Retry with exponential backoff, following the idempotency guidance above. |

Errors that occur **after** the request is accepted (for example, during directory provisioning or license
assignment) aren't returned by this request. They're reported in the `error` property of the lifecycle operation,
with `status` set to `failed`.

### Example

#### Request

```http
POST https://graph.microsoft.com/beta/aiTeammateManagement/aiTeammates
Content-Type: application/json

{
  "agentIdentityBlueprintId": "0d5c1e9a-4b2f-4f6e-9a3b-2c7d8e1f0a44",
  "displayName": "Contoso Helper",
  "upn": "contoso-helper@contoso.onmicrosoft.com",
  "mail": "contoso-helper@contoso.com",
  "usageLocation": "US",
  "sponsorUserIds": [
    "5a8b2c1d-3e4f-4a5b-8c6d-7e8f9a0b1c2d"
  ],
  "profileIcon": "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg=="
}
```

#### Response

```http
HTTP/1.1 202 Accepted
Location: https://graph.microsoft.com/beta/aiTeammateManagement/lifecycleOperations('create_7f3b0a52-1d7e-4c2b-9a63-0b8a8d2f4e11')
```

---

## Get aiTeammateLifecycleOperation

Get the status of an AI teammate creation operation in the signed-in user's tenant.

### Permissions

Same as [Create aiTeammate](#permissions).

### HTTP request

Use the URL returned in the `Location` header of the create response.

```http
GET https://graph.microsoft.com/beta/aiTeammateManagement/lifecycleOperations('{operationId}')
```

`operationId` is an opaque string. Don't parse or construct it; always use the value from the `Location` header.

### Request headers

| Name          | Description               |
|:--------------|:--------------------------|
| Authorization | Bearer {token}. Required. |

### Request body

Don't supply a request body for this method.

### Response

If successful, this method returns a `200 OK` response code and an
[aiTeammateLifecycleOperation](#aiteammatelifecycleoperation-resource) object in the response body.

If the operation doesn't exist in the tenant, or the `operationId` isn't a valid operation ID, this method returns
`404 Not Found`.

### Polling guidance

- Poll no more frequently than every 5 seconds. If the response includes a `Retry-After` header, honor it.
- Stop polling when `status` is `succeeded` or `failed`.
- Treat `unknownFutureValue` (and any unrecognized status) as non-terminal and continue polling.
- `agentUserId` and `agentInstanceId` can be `null` until the corresponding objects have been created; they may be
  populated while the operation is still `inProgress`.

### Example

#### Request

```http
GET https://graph.microsoft.com/beta/aiTeammateManagement/lifecycleOperations('create_7f3b0a52-1d7e-4c2b-9a63-0b8a8d2f4e11')
```

#### Response (in progress)

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.context": "https://graph.microsoft.com/beta/$metadata#aiTeammateManagement/lifecycleOperations/$entity",
  "id": "create_7f3b0a52-1d7e-4c2b-9a63-0b8a8d2f4e11",
  "operationType": "create",
  "status": "inProgress",
  "agentUserId": null,
  "agentInstanceId": null,
  "agentIdentityBlueprintId": "0d5c1e9a-4b2f-4f6e-9a3b-2c7d8e1f0a44",
  "error": null
}
```

#### Response (succeeded)

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.context": "https://graph.microsoft.com/beta/$metadata#aiTeammateManagement/lifecycleOperations/$entity",
  "id": "create_7f3b0a52-1d7e-4c2b-9a63-0b8a8d2f4e11",
  "operationType": "create",
  "status": "succeeded",
  "agentUserId": "9c1e2d3f-4a5b-4c6d-8e7f-0a1b2c3d4e5f",
  "agentInstanceId": "2b3c4d5e-6f70-4812-9a3b-4c5d6e7f8091",
  "agentIdentityBlueprintId": "0d5c1e9a-4b2f-4f6e-9a3b-2c7d8e1f0a44",
  "error": null
}
```

#### Response (failed)

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.context": "https://graph.microsoft.com/beta/$metadata#aiTeammateManagement/lifecycleOperations/$entity",
  "id": "create_7f3b0a52-1d7e-4c2b-9a63-0b8a8d2f4e11",
  "operationType": "create",
  "status": "failed",
  "agentUserId": null,
  "agentInstanceId": null,
  "agentIdentityBlueprintId": "0d5c1e9a-4b2f-4f6e-9a3b-2c7d8e1f0a44",
  "error": {
    "code": "<error code>",
    "message": "<human-readable description of the failure>",
    "details": null
  }
}
```

---

## Resources and enumerations

### aiTeammateManagement resource

Singleton at `/beta/aiTeammateManagement` that is the entry point for AI teammates and their lifecycle operations.

| Relationship        | Type                                     | Description |
|:--------------------|:-----------------------------------------|:------------|
| aiTeammates         | aiTeammate collection                    | AI teammates. Supports `POST` (create) only. Contained, not expandable. |
| lifecycleOperations | aiTeammateLifecycleOperation collection  | Long-running operations on AI teammates. Supports `GET` by ID only. Contained, not expandable. |

### aiTeammate resource

| Property                 | Type              | Description |
|:-------------------------|:------------------|:------------|
| id                       | String            | The identifier of the AI teammate. Read-only. |
| agentIdentityBlueprintId | String            | The application ID of the agent identity blueprint the AI teammate was created from. |
| displayName              | String            | The display name of the AI teammate. |
| upn                      | String            | The user principal name of the AI teammate. |
| mail                     | String            | The email address of the AI teammate. |
| usageLocation            | String            | Two-letter country code of the AI teammate's usage location. |
| sponsorUserIds           | String collection | Microsoft Entra object IDs of the sponsors. |
| profileIcon              | String            | Base64-encoded profile image, without a data URI prefix. |

### aiTeammateLifecycleOperation resource

| Property                 | Type                                                                          | Description |
|:-------------------------|:------------------------------------------------------------------------------|:------------|
| id                       | String                                                                        | Opaque operation identifier. Read-only. |
| operationType            | [aiTeammateLifecycleOperationType](#aiteammatelifecycleoperationtype-values)  | The type of operation. Read-only. |
| status                   | [aiTeammateLifecycleOperationStatus](#aiteammatelifecycleoperationstatus-values) | The current status of the operation. Read-only. |
| agentUserId              | String                                                                        | Object ID of the agent user created for the AI teammate. `null` until created. Read-only. |
| agentInstanceId          | String                                                                        | Object ID of the agent identity created for the AI teammate. `null` until created. Read-only. |
| agentIdentityBlueprintId | String                                                                        | The agent identity blueprint ID the AI teammate is created from. Read-only. |
| error                    | [operationError](#operationerror-resource)                                    | The error that caused the operation to fail. `null` unless `status` is `failed`. Read-only. |

### operationError resource

| Property | Type                     | Description |
|:---------|:-------------------------|:------------|
| code     | String                   | Error code. |
| message  | String                   | Developer-facing error message. |
| details  | publicErrorDetail collection | Additional error details, if any. |

### aiTeammateLifecycleOperationType values

| Member             | Description |
|:-------------------|:------------|
| create             | The operation creates an AI teammate. |
| unknownFutureValue | Evolvable enumeration sentinel value. Do not use. |

### aiTeammateLifecycleOperationStatus values

| Member             | Terminal | Description |
|:-------------------|:---------|:------------|
| notStarted         | No       | The operation has been accepted but hasn't started. |
| inProgress         | No       | The operation is running. |
| succeeded          | Yes      | The AI teammate was created. Also returned when the AI teammate already exists in the requested state. |
| failed             | Yes      | The operation failed. See the `error` property. |
| unknownFutureValue | No       | Evolvable enumeration sentinel value. Treat as non-terminal. |

---

## End-to-end example

```text
1. POST /beta/aiTeammateManagement/aiTeammates        -> 202 Accepted, Location: .../lifecycleOperations('{id}')
2. GET  {Location}                                     -> 200 OK, status: notStarted | inProgress
3. Wait (>= 5 seconds, or Retry-After) and repeat step 2
4. GET  {Location}                                     -> 200 OK, status: succeeded  (agentUserId is the new AI teammate's user ID)
                                                          or status: failed     (inspect error.code / error.message)
```



---

## Appendix

### Create a blueprint registration

See [Create agentIdentityBlueprint](https://learn.microsoft.com/graph/api/agentidentityblueprint-post?view=graph-rest-1.0).

```http
POST https://graph.microsoft.com/v1.0/applications/microsoft.graph.agentIdentityBlueprint
Content-Type: application/json

{
  "displayName": "Contoso Helper Blueprint",
  "sponsors@odata.bind": [
    "https://graph.microsoft.com/v1.0/users/5a8b2c1d-3e4f-4a5b-8c6d-7e8f9a0b1c2d"
  ]
}
```

### Set communication config for blueprint registration

Set the callback URL where your agent receives messages and lifecycle notifications. See
[Update communicationConfiguration](https://learn.microsoft.com/graph/api/agentidentityblueprint-update-communicationconfiguration?view=graph-rest-beta).

```http
PUT https://graph.microsoft.com/beta/applications/{blueprintObjectId}/microsoft.graph.agentIdentityBlueprint/communicationConfiguration
Content-Type: application/json

{
  "endpointConfiguration": {
    "configurationType": "apiBased",
    "apiBased": {
      "callbackUri": "https://agent.contoso.com/api/messages"
    }
  }
}
```

> **Note:** This call replaces the entire configuration. Include every property you want to keep.

### Set inheritable permissions

AI teammates get their delegated permissions by inheriting them from the blueprint. Set the permissions on the
blueprint, then mark them as inheritable so that every AI teammate created from the blueprint automatically gets them.
See [Configure inheritable permissions for agent identity blueprints](https://learn.microsoft.com/entra/agent-id/configure-inheritable-permissions-blueprints).

The examples below set the **Agent Communication Framework** (Messaging Bot API, app ID
`5a807f24-c9de-44ee-a3a7-329e88a00ffc`) permissions. AI teammates need these permissions to access the Bot APIs for
posting and receiving activity messages.

#### Set permissions on the blueprint

Add the Messaging Bot API `AgentData.ReadWrite` delegated permission to the blueprint's required permissions. See
[Update application](https://learn.microsoft.com/graph/api/application-update?view=graph-rest-1.0).

```http
PATCH https://graph.microsoft.com/v1.0/applications/{blueprintObjectId}
Content-Type: application/json

{
  "requiredResourceAccess": [
    {
      "resourceAppId": "5a807f24-c9de-44ee-a3a7-329e88a00ffc",
      "resourceAccess": [
        {
          "id": "e91d3cc8-ed3b-4bda-893f-3f6d758e3cc2",
          "type": "Scope"
        }
      ]
    }
  ]
}
```

> **Note:** `e91d3cc8-ed3b-4bda-893f-3f6d758e3cc2` is the ID of the `AgentData.ReadWrite` delegated permission.
> `requiredResourceAccess` replaces the existing list, so include every permission you want to keep.

#### Mark them as inheritable

Mark all of the blueprint's Messaging Bot API permissions as inheritable. Once an admin consents to them at the
blueprint level, each AI teammate created from the blueprint gets them too. See
[Create inheritablePermission](https://learn.microsoft.com/graph/api/agentidentityblueprint-post-inheritablepermissions?view=graph-rest-1.0).

```http
POST https://graph.microsoft.com/v1.0/applications/{blueprintObjectId}/microsoft.graph.agentIdentityBlueprint/inheritablePermissions
Content-Type: application/json

{
  "resourceAppId": "5a807f24-c9de-44ee-a3a7-329e88a00ffc",
  "inheritableScopes": {
    "@odata.type": "microsoft.graph.allAllowedScopes",
    "kind": "allAllowed"
  }
}
```

### Acquire a token for an AI teammate

An AI teammate is an agent user: a permanent user identity bound to your agent. Your service can mint a user token for
the AI teammate on demand, so it doesn't need app-only tokens when it calls Microsoft 365 APIs. For example, when the
agent posts a message through the conversation APIs, it should use the AI teammate's user token.

Acquiring the token is a three-step process:

1. **Get a blueprint token (T1).** The blueprint acts as the master key that can mint tokens for any of its agent
   identities on demand.
2. **Get an agent identity token (T2)** by using T1. This is the instance token.
3. **Get the AI teammate's user token** by using T1 and T2. Use this token to interact with Microsoft 365 services.

> **Tip:** Microsoft recommends using an SDK instead of hand-crafting these requests. The Teams SDK handles all three
> steps for you. In .NET, `Microsoft.Identity.Web.AgentIdentities` collapses them into a single
> `.WithAgentUserIdentity(agentIdentityId, agentUserId)` call. See
> [Use an agent's user account with Microsoft 365](https://learn.microsoft.com/entra/agent-id/agent-user-oauth-flow).

All three requests go to the same token endpoint:
`POST https://login.microsoftonline.com/{tenantId}/oauth2/v2.0/token`.

#### Step 1: Get the blueprint token (T1)

Authenticate as the blueprint, scoped to the AI teammate's agent identity through `fmi_path`.

```http
POST https://login.microsoftonline.com/{tenantId}/oauth2/v2.0/token
Content-Type: application/x-www-form-urlencoded

client_id={blueprintAppId}
&scope=api://AzureADTokenExchange/.default
&fmi_path={agentIdentityId}
&grant_type=client_credentials
&client_secret={blueprintClientSecret}
```

> **Note:** Use client secrets for development only. In production, authenticate the blueprint with a certificate or a
> managed identity federated identity credential, and send `client_assertion_type` and `client_assertion` instead of
> `client_secret`.

#### Step 2: Get the agent identity token (T2)

Use T1 as the client assertion for the agent identity.

```http
POST https://login.microsoftonline.com/{tenantId}/oauth2/v2.0/token
Content-Type: application/x-www-form-urlencoded

client_id={agentIdentityId}
&scope=api://AzureADTokenExchange/.default
&grant_type=client_credentials
&client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
&client_assertion={T1}
```

#### Step 3: Get the AI teammate's user token

Use the `user_fic` grant, passing T1 as the client assertion and T2 as the user federated identity credential.

```http
POST https://login.microsoftonline.com/{tenantId}/oauth2/v2.0/token
Content-Type: application/x-www-form-urlencoded

client_id={agentIdentityId}
&scope={resource}/.default
&grant_type=user_fic
&client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
&client_assertion={T1}
&user_id={agentUserId}
&user_federated_identity_credential={T2}
&requested_token_use=on_behalf_of
```

- `{agentIdentityId}` is the AI teammate's agent identity (`agentInstanceId`), and `{agentUserId}` is its agent user
  (`agentUserId`). Both are returned on the [aiTeammateLifecycleOperation](#aiteammatelifecycleoperation-resource).
- `user_id` takes the AI teammate's object ID. You can send `username={userPrincipalName}` instead.
- The AI teammate must have consent for the requested scopes, or step 3 fails. That means an `oAuth2PermissionGrant`
  with `consentType` `Principal`, `principalId` `{agentUserId}`, and `clientId` `{agentIdentityId}` must exist.

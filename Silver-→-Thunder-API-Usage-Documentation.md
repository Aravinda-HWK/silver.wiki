Silver integrates with Thunder for **user schema management**, **user lifecycle**, and **authentication**. Below are the endpoints Silver currently uses.

## 1. Create a User Schema

**Endpoint**:
```
POST /user-schemas
```

**Purpose**: Defines the structure for `emailuser` accounts in Thunder.

**Request Example**:
```json
{
  "name": "emailuser",
  "schema": {
    "username": { "type": "string", "unique": true },
    "password": { "type": "string" },
    "email": { "type": "string", "unique": true }
  }
}
```

**Notes**:
- Called once to register the schema type for Silver-managed users.
- Keys `username` and `email` must be unique.

## 2. Create a User

**Endpoint**:
```
POST /users
```

**Purpose**: Creates a new `emailuser` under a given organization unit.

**Request Example**:
```json
{
  "organizationUnit": "456e8400-e29b-41d4-a716-446655440001",
  "type": "emailuser",
  "attributes": {
    "username": "alice",
    "password": "secret123",
    "email": "alice@example.com"
  }
}
```

**Notes**:
- `organizationUnit` is taken as the default organization unit.
- Attributes must match the schema defined in step 1.

## 3. Authenticate a User

**Endpoint**:
```
POST /users/authenticate
```

**Purpose**: Validates a user's credentials (username + password).

**Request Example**:
```json
{
  "username": "alice",
  "password": "secret123"
}
```

**Notes**:
- Always uses **TLS 1.2+**.
- Client validates Thunder's certificate (system CA store).

## 4. Lookup User by Username

**Endpoint**:
```
GET /users?filter=username eq "alice"
```

**Purpose**: Fetches user details by filtering on `username`.

**Notes**:
- Used during provisioning and checks.
- Query follows SCIM filter style: `filter=username eq "value"`.

## Security Considerations

- All calls are made over **HTTPS with TLS 1.2+**.
- Server certificates are validated against system CA (`/etc/ssl/certs/ca-certificates.crt`).
- Client enforces `verify=peer` to avoid MITM risks.

## Test Coverage Requirements

✅ With this documentation, Thunder can prepare tests for:

1. **Schema creation** - Validate schema registration and structure
2. **User creation** - Test user provisioning with proper attributes
3. **Authentication** - Verify credential validation flow
4. **User retrieval by filter** - Test username-based lookup functionality
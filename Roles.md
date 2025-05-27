## List all roles

Endpoint: `/api/roles`

Method: `GET`

Description: Lists all roles.

**Response Body:**
```json
[
    {
        "id": 0,
        "name": "Role Name",
        "created_at": "2023-11-12T12:34:56.789",
        "updated_at": "2023-11-12T12:34:56.789",
    },
    ...
]
```

**Response Field Descriptions:**

  * **`id`**: Unique identifier for the role.
  * **`name`**: Role's identifier.
  * **`created_at`**: Datetime string, that represents the time role was added to DB.
  * **`updated_at`**: Datetime string, that represents the last time role was updated.

## Add new role

Endpoint: `/api/roles`

Method: `POST`

**Requires an established session token and Admin user role**

Description: Add new role with given name.

**Request Body:**
```json
{
    "name": "Role Name"
}
```

**Request Field Descriptions:**

  * **`name`**: New role identifier.


**Response Body:**: empty

## Get role by ID

Endpoint: `/api/roles/{id}`

Method: `GET`

Description: Get role by ID.

**Path Parameter:**

  * `{id}`: The role id.

**Response Body:**
```json
{
    "id": 0,
    "name": "Role Name",
    "created_at": "2023-11-12T12:34:56.789",
    "updated_at": "2023-11-12T12:34:56.789",
}
```

**Response Field Descriptions:**

  * **`id`**: Unique identifier for the role.
  * **`name`**: Role's identifier.
  * **`created_at`**: Datetime string, that represents the time role was added to DB.
  * **`updated_at`**: Datetime string, that represents the last time role was updated.

## Delete role by ID

Endpoint: `/api/roles/{id}`

Method: `DELETE`

**Requires an established session token and Admin user role**

Description: Delete role by ID.

**Path Parameter:**

  * `{id}`: The role id.

**Response Body:**: Empty

## Update role by ID

Endpoint: `/api/roles/{id}`

Method: `PUT` or `PATCH`

**Requires an established session token and Admin user role**

Description: Update role by ID.

**Path Parameter:**

  * `{id}`: The role id.

**Response Body:**: Empty

## Registering a New User

Endpoint: `/api/auth/register`

Method: `POST`

Description: Creates a new user in the database and generates an `email_verification_token` for account verification. A welcome email with a verification link is sent to the provided email address.

**Important:** For security reasons, if a user with the specified email already exists, a new account is not created, and an HTTP status `200` is returned without exposing existing user details.

**Request Body (JSON):**

```json
{
    "name": "User's Name",
    "email": "email@example.com",
    "password": "password"
}
```

## User Login

Endpoint: `/api/auth/login`

Method: `POST`

Description: Authenticates an existing user with the provided email and password. Upon successful authentication, returns a JWT token for subsequent authorization, the user's ID, name, and email verification status.

**Request Body (JSON):**

```json
{
    "email": "email@example.com",
    "password": "password"
}
```

**Response Body (JSON):**

```json
{
    "token": "...",
    "pid": "unique_user_identifier",
    "name": "User's Name",
    "is_verified": false
}
```

**Response Field Descriptions:**

  * **`token`**: JWT for authorization. To be included in the `Authorization: Bearer <TOKEN>` header for protected routes.
  * **`pid`**: Unique identifier for the user.
  * **`name`**: User's registered name.
  * **`is_verified`**: Email verification status.

## Account Verification

Endpoint: `/api/auth/verify/{token}`

Method: `GET`

Description: Verifies the user's email address using the verification token from the email sent after registration. Upon successful verification, updates the `email_verified_at` field in the database and changes the `is_verified` status to `true`.

**Path Parameter:**

  * `{token}`: The verification token received in the email.

## Password Recovery

### Forgot Password

Endpoint: `/api/auth/forgot`

Method: `POST`

Description: Initiates the password reset process. Accepts the user's email address in the request body and sends an email with a password reset link. Also sets a `reset_token` for the user in the database.

**Request Body (JSON):**

```json
{
    "email": "email@example.com"
}
```

### Reset Password

Endpoint: `/api/auth/reset`

Method: `POST`

Description: Resets the user's password using the `reset_token` obtained from the email link and the new password provided in the request body.

**Request Body (JSON):**

```json
{
    "token": "reset_password_token",
    "password": "new_password"
}
```

## Magic Link Authorization

### Request Magic Link

Endpoint: `/api/auth/magic-link`

Method: `POST`

Description: Initiates the magic-link login process. Accepts the user's email address in the request body and sends an email with a magic login link. Also sets a `magic_link_token` for the user in the database.

**Request Body (JSON):**

```json
{
    "email": "email@example.com"
}
```

### Apply Magic Link

Endpoint: `/api/auth/magic-link/{token}`

Method: `POST`

Description: If magic link is valid creates a user login and returns a JWT.

**Response Body (JSON):**

```json
{
    "token": "...",
    "pid": "unique_user_identifier",
    "name": "User's Name",
    "is_verified": false
}
```

**Response Field Descriptions:**

  * **`token`**: JWT for authorization. To be included in the `Authorization: Bearer <TOKEN>` header for protected routes.
  * **`pid`**: Unique identifier for the user.
  * **`name`**: User's registered name.
  * **`is_verified`**: Email verification status.

## Get Current User Information

Endpoint: `/api/auth/current`

Method: `GET`

Description: Returns information about the currently authenticated user. This endpoint is protected by authentication middleware and requires a valid JWT token in the request header.

**Request Headers:**

  * `Authorization`: `Bearer <YOUR_JWT_TOKEN>`

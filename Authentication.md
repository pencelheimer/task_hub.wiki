## Registering a New User

Endpoint: `/api/auth/register`

Method: `POST`

Description: Creates a new user in the database and generates an `email_verification_token` for account verification. A welcome email with a verification link is sent to the provided email address.

**Request Body:**

```json
{
    "name": "User's Name",
    "email": "email@example.com",
    "password": "password"
}
```

**Response Body:** empty

## User Login

Endpoint: `/api/auth/login`

Method: `POST`

Description: Authenticates an existing user with the provided email and password.

**Request Body:**

```json
{
    "email": "email@example.com",
    "password": "password"
}
```

**Response Body:**

```json
{
    "pid": "unique_user_identifier",
    "name": "User's Name",
    "role": "User's Role"
}
```

**Response Field Descriptions:**

  * **`pid`**: Unique identifier for the user.
  * **`name`**: User's registered name.
  * **`role`**: User's role.

## Account Verification

Endpoint: `/api/auth/verify/{token}`

Method: `GET`

Description: Verifies the user's email address using the verification token from the email sent after registration.

**Path Parameter:**

  * `{token}`: The verification token received in the email.

**Response Body:** empty

## Password Recovery

### Forgot Password

Endpoint: `/api/auth/forgot`

Method: `POST`

Description: Initiates the password reset process. Accepts the user's email address in the request body and sends an email with a password reset link.

**Request Body:**

```json
{
    "email": "email@example.com"
}
```

**Response Body:** empty

### Reset Password

Endpoint: `/api/auth/reset`

Method: `POST`

Description: Resets the user's password using the `reset_token` obtained from the email link and the new password provided in the request body.

**Request Body:**

```json
{
    "token": "reset_password_token",
    "password": "new_password"
}
```

**Response Body:** empty

## Get Current User Information

Endpoint: `/api/auth/current`

Method: `GET`

**Requires verification**

Description: Returns information about the currently authenticated user.

**Response Body:**

```json
{
    "pid": "unique_user_identifier",
    "name": "User's Name",
    "email": "User's Email",
    "role": "User's Role"
}
```

**Response Field Descriptions:**

  * **`pid`**: Unique identifier for the user.
  * **`name`**: User's registered name.
  * **`email`**: User's registered email.
  * **`role`**: User's role.

## Delete current user

Endpoint: `/api/auth/delete`

Method: `POST`

**Requires verification**

Description: Deletes user account.

**Response Body:** empty

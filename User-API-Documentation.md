# User API Documentation

## Authentication

Everything on this page needs to be authenticated. Include the auth token in the Authorization option in the header when performing each request.

## User Update API

Update user email, password...

### Route

```
PATCH /users
```

### Params

```json
{
  "user[email]": "user@newemail.com",
  "user[password]": "New password",
  "user[name]": "new name",
}
```

### Avatar upload

Attach image to `"user[avatar]"` to update user avatar.

## User Subscription API

Get all the subscription CRNs in an array.

### Route

```
GET /user/subscription
```

### Options

Option | Default | Description |
------ | ------- | ----------- |
type | 'subscribe' | 'subscribe', 'like', or 'calendar' |

## User Notification API

Get all the notifications of a user.

### Route

```
GET /user/notifications
```



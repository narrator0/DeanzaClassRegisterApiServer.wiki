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

### Example Data

```json
[
  {
    "id": 1,
    "user_id": 1,
    "read": null,
    "read_at": null,
    "message": "The class MATH 2A that you've subscribed to has changed its status from Waitlist to Full",
    "data": {
      "course_id": 3902
    },     
    "created_at": "2018-11-16T19:01:06.000Z",
    "updated_at": "2018-11-16T19:01:06.000Z"
  },
]
```

## User Notification API

Get all the notifications of a user.

### Route

```
GET /user/notifications
```
## User Information API (v0.2.4)

Get all the information of a user.

### Route

```
GET /user/information
```

### Example Data

```json
{
  "user": {
    "email": "test@gmail.com",
    "created_at": "2018-05-30T05:43:32.000Z",
    "updated_at": "2019-04-04T03:08:52.000Z",
    "name": "user name",
    "avatar_url": "some url",
  }
}
```



# API Documentation

This page lists all the open APIs you can use in [https://api.daclassplanner.com](https://api.daclassplanner.com).

## Course API

List all the courses as well as all of the classes it has.

> Note that `class` can't be use as method names so here we use `lecture` instead

### Route

```
GET /courses
```

### Example data

```json
{
  "total": 1,
  "data": [
    {
      "id": 679,
      "crn": "00002",
      "course": "ACCT 1A",
      "created_at": "2018-07-04T09:13:13.000Z",
      "updated_at": "2018-08-22T18:19:05.000Z",
      "department": "ACCT",
      "status": "Full",
      "campus": "DA",
      "units": 5,
      "seats_available": 0,
      "waitlist_slots_available": 0,
      "waitlist_slots_capacity": 10,
      "quarter": "F2018",
      "lectures": [
        {
          "id": 815,
          "title": "Financial Accounting I",
          "days": "·T·R···",
          "times": "08:30 AM-10:20 AM",
          "instructor": "Jeffrey West",
          "location": "L74",
          "course_id": 679,
          "created_at": "2018-07-04T09:13:13.000Z",
          "updated_at": "2018-08-18T05:40:36.000Z"
        }
      ]
    }
  ]
}
```

### Options

Option | Default | Description |
------ | ------- | ----------- |
dept | N/A | filter by department |
quarter | F2018 | filter by quarter |
sortBy | id | sort using either id, course, or crn |

## Signup API

This API creates a new user and returns a token for authentication.

### Route

```
POST /signup
```

### Params

```json
{
  "user[email]": "user@example.com",
  "user[password]": "very secret password"
}
```

## Login API

This API returns a JWT token if authorized.

### Route

```
POST /signin
```

### Params

```json
{
  "email": "user@example.com",
  "password": "secret password"
}
```

## Subscribe API

Toggle subscribe of a courses.

### Routes

```
POST /subscribe
```

### Authentication

Note subscriptions require the JWT token provided when signup or login. Include the token in the `Authorization` option in the header when preforming a POST request.

### Params

```json
{
  "crn": "100000",
  "type": "subscribe",
}
```

> type should be one of "subscribe", "like", or "calendar"

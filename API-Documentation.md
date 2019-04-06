# API Documentation

This page lists all the open APIs you can use in [https://api.daclassplanner.com](https://api.daclassplanner.com).

## Quarter List API (v0.1.8)

List all the available quarter options in the database.

### Route

```
GET /courses/quarters
```

## Course List API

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
      "id": 2635,
      "crn": "35756",
      "course": "ACCT 1A",
      "department": "ACCT",
      "status": "Open",
      "cached_lecture": {
        "title": "Financial Accounting I",
        "instructor": "Lauri Hammond"
      }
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

## Single Course API

This API shows a single course.

### Route

```
GET /courses/:id
```

> Replace `:id` with the id of the course.

### Example Data

```json
{
  "id": 2635,
  "crn": "35756",
  "course": "ACCT 1A",
  "created_at": "2018-11-07T22:55:51.000Z",
  "updated_at": "2018-11-07T22:56:30.000Z",
  "department": "ACCT",
  "status": "Open",
  "campus": "DA",
  "units": 5,
  "seats_available": 40,
  "waitlist_slots_available": 5,
  "waitlist_slots_capacity": 5,
  "quarter": "W2019",
  "description": "The primary objective of this course is to help students learn how accounting meets the information needs of various users by developing and communicating information that is used in decision-making. Accordingly, the expected student outcome is the demonstration that the student can read, analyze and interpret external financial statements.",
  "class_material": "http://books.deanza.edu/SelectCourses.aspx?src=2&type=2&stoid=136&trm=WINTER%2019&cid=35756",
  "prerequisites_note": "Not open to students with credit in ACCT 1AH.)",
  "prerequisites_advisory": "EWRT 211 and READ 211 (or LART 211), or ESL 272 and 273; MATH 212 or equivalent.",
  "lectures": [
    {
      "id": 3289,
      "title": "Financial Accounting I",
      "days": "M·W····",
      "times": "08:30 AM-10:20 AM",
      "instructor": "Lauri Hammond",
      "location": "L74",
      "course_id": 2635,
      "created_at": "2018-11-07T22:55:51.000Z",
      "updated_at": "2018-11-07T22:55:51.000Z"
    },
    {
      "id": 3290,
      "title": "TBA",
      "days": "·······",
      "times": "TBA-TBA",
      "instructor": "",
      "location": "ONLINE",
      "course_id": 2635,
      "created_at": "2018-11-07T22:55:51.000Z",
      "updated_at": "2018-11-07T22:55:51.000Z"
    }
  ]
}
```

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

## Read Notification API

Mark a notification as read.

### Route

```
PATCH /notification/:id/read
```

> Replace `:id` with the id of the notification.

### Authentication

Required.

## Read All Notification API (v0.1.8)

Mark every notification as read.

### Route

```
PATCH /notification/readAll
```

### Authentication

Required.

## Password Reset API

### Route

```
POST /users/password
```

### Params

```json
{
  "user[email]": "test@gmail.com",
}
```

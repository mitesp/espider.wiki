# Current API Calls

## Authentication

### `/api/current_user/`
* `GET` only
* Permissions: logged in
* Parameters: None
* Returns information about logged-in user (currently `username`, `is_student`, `is_teacher`)

### `/api/token/`
* `POST` only
* Permissions: None
* Body: `username`, `password`
* Used to log in, returns access + refresh tokens for the user if successful

### `/api/token/refresh/`
* `GET` only
* Permissions: None
* Body: `refresh` (refresh token)
* Returns new access + refresh tokens for the user (refresh token is the same if `ROTATION=False` in settings.py)

### `/api/add_user/`
* `POST` only
* Permissions: None
* Body: ESPUser details (currently just receives `username`/`password`)
* If successful, returns access + refresh tokens (errors aren't being handled yet)

## Dashboard

### `/api/studentdashboard/`
* `GET` only
* Permissions: logged in, `is_student`
* Parameters: None
* Returns json (sorted by `"name"`) of the form
```
{"current": [{"name": "HSSP 1957", "url": "HSSP/1957", "registered", /*whether the student has begun registration for the program*/}],
 "previous": ["{"name": "HSSP 1957", "url": "HSSP/1957"}]
}
```
Current programs are ones with open or ongoing registration, and previous programs are ones that the student has registered for in the past. 

### `/api/teacherprograms`
* `GET` only
* Permissions: logged in, `is_student`
* Parameters: None
* Returns sorted list of programs that have open teacher registration
* Will be replaced by something analogous to [`api/studentdashboard`](#apistudentdashboard)

## Student Registration

### `/api/current_studentreg`
* `GET` only
* Permissions: logged in, `is_student`
* Parameters: None
* Returns a JSON of all the data in the current user's `StudentRegistration` object
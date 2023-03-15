## API Endpoints

The backend has 4 different endpoint, one for every CRUD method.

### Create
/api/student/addStudent

Request body:
```
{
  "fullName":"Name",
  "emailAddress:"Email address"
}
```

### Read 
/api/student/getStudents

No request body is required. 

**NOTE:** the response is going to be a JSONArray contains the students order by the students' full name

### Update
/api/student/modifyStudent

Request body:
```
{
  "id":"Student id",
  "fullName":"Name",
  "emailAddress:"Email address"
}
```
*fullName* and *emailAddress* is optional, *id* is required (if id field is empty the response will be an Exception).

Responses:

Status message if the modification was successful:
```
"Save was successful!"
```

### Delete 
/api/student/deleteStudent

Request body:
```
{
  "id":"Student id"
}
```
*id* is required (if id field is empty the response will be an Exception)
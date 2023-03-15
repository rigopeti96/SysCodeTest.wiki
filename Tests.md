## Packages

For the best overview the integration test class and the unit test classes have been separated into differente packages (*integrationtest* and *unittest*)

## Integration test

For integration test has been created a test function with the steps below:

1. Create a student
2. Set it's attribute
3. Save the student
4. Get the list from the database
5. Assert the response status equals HTTP.OK
6. Assert the size of response 
7. Assert the entity's Full Name
8. Assert the entity's Email Address

For the integration test has been made a _.properties_ file in _resources_ directory

## Unit tests

For all of the CRUD methods have been created an own unit test class in package *unittest*. 

**NOTE:** the sectionts "Function description" similar to the functions' description in comments.

### Create Unit tests

| Test function Name | Function description | Expected result |
|----------------|----------------|-----------------------|
| *createStudentWithCorrectData*   | Create a user as it is expected |  Status message, HTTP.OK status  |
| *createStudentWithId_ExpectedError*   | Try to create a user with a sample id in UUID format | Exception | 
| *createStudentWithIncorrectEmailAddress_ExpectedError*   | Try to create a user with an incorrect email address | Exception |

### Read Unit tests 


| Test function Name | Function description | Expected result |
|----------------|----------------|-----------------------|
| *listStudentsAsInitialState*   | List the whole database without created any student |  Empty list, HTTP.OK status  |
| *listStudentsAfterAddAStudent*   | List the whole database after create a user | JSONArray response, HTTP.OK status | 
| *listStudentsAfterAddTwoStudentsAndDeleteOne*   | List the whole database after create two student then remove one and list the database again | JSONArray response, HTTP.OK status|

### Update Unit tests

| Test function Name | Function description | Expected result |
|----------------|----------------|-----------------------|
| *createStudentWithCorrectDataAndModifyItsEmailAddress*   | Create a user as it is expected then we try to modify its email address |  Status message, HTTP.OK status  |
| *createStudentWithCorrectDataAndModifyItsFullName*   | Create a user as it is expected then we try to modify its full name | Status message, HTTP.OK status | 
| *createMultipleStudentWithCorrectDataAndModifyItsAllData*   | Create multiple users as it is expected then we try to modify all data of one of them | Status message, HTTP.OK status|
| *createStudentWithCorrectDataAndModifyWithoutId_ExpectedError*   | Create a user as it is expected then we try to modify its full name but without id | Exception |
| *createStudentWithCorrectDataAndModifyWithWrongId_ExpectedError*   | Create a user as it is expected then we try to modify its full name but with wrong id | Exception |

### Delete Unit tests

| Test function Name | Function description | Expected result |
|----------------|----------------|-----------------------|
| *createStudentWithCorrectDataThenDelete*   | Create a user as it is expected then delete it |  Status message, HTTP.OK status  |
| *createMultipleStudentWithCorrectDataThenDeleteFirst*   | Create two user as it is expected then delete the first created | Status message, HTTP.OK status | 
| *createStudentWithCorrectDataAndDeleteWithoutId_ExpectedError*   | Create a user as it is expected then we try to delete it but without id | Exception |
| *createStudentWithCorrectDataAndDeleteWithWrongId_ExpectedError*   | Create a user as it is expected then we try to delete it but without id | Exception |
| *createStudentWithCorrectDataAndModifyWithoutId_ExpectedError*   | Create a user as it is expected then we try to modify its full name but with wrong id | Exception |

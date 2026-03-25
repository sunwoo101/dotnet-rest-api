# REST APIs
A beginner's guide to REST APIs mainly for .NET developers. This guide will cover the basics of RESTful API design, including CRUD operations, RESTful URI patterns, and HTTP methods.

## CRUD
CRUD is an acronym.
- Create: Create a new resource.
- Read: Read or retrieve a resource.
- Update: Update an existing resource.
- Delete: Delete a resource.

## REST
REST stands for Representational State Transfer. It is an architectural style for designing networked applications. RESTful APIs are designed to be simple, scalable, and stateless.

### Patterns for RESTful URIs
These are some template to use when designing RESTful APIs:
- ```api/resources```
- ```api/resources/{id}```
- ```api/resources/{id}/action```
- ```api/resources/nested-resources```
- ```api/resources/nested-resources/{id}```
- ```api/resources/nested-resources/{id}/action```
- ```api/resources/{id}/nested-resources```
- ```api/resources/{id}/nested-resources/{id}```
- ```api/resources/{id}/nested-resources/{id}/action```

Each resource should represent a resource that exists in your database.

You can include types of a resource instead of a nested-resource. An example of this use case is shown in the advanced examples section below.

### HTTP Methods
- GET: Retrieve a resource.
- POST: Create a new resource.
- PUT: Update an existing resource.
- PATCH: Partially update a resource.
- DELETE: Delete a resource.

### Plural or Singular Resource Names
You may have noticed that the resource names in the URI patterns above are plural.

When designing RESTful APIs, the standard convention is to use plural resource names in the URI. This is because we are performing an operation on one of the many resources in the collection. For example when we use ```GET api/users/{id}```, we are GETting one user from the collection of users.

### Query vs Route/Path vs Body Parameters
When designing RESTful APIs, it is important to understand the difference between query parameters, route/path parameters, and body parameters.

- Query parameters are OPTIONAL parameters used to filter or sort the results of a GET request. They are included in the URL after a question mark (?). For example, ```GET api/users?departmentId=67``` would retrieve the users that belong to the department with an ID of 67.

- Route/path parameters are used to specify a specific resource in the URI. They are included in the URL as part of the path. For example, ```GET api/users/67``` would retrieve the user with an ID of 67.

- Body parameters are used to send data in the body of a POST, PUT, or PATCH request. They are typically used to create or update a resource. For example, when creating a new user with ```POST api/users```, you would include the user's data (e.g. name, email, etc.) in the request body.

### Simple Examples
- ```GET api/users```: GET all users.
- ```GET api/users/{id}```: GET a user by ID.
- ```POST api/issues```: Create a new issue. Any data for the issue like title, description, etc. would be sent in the request body. To identify the user creating the issue, you would typically include an authentication token in the request header. This token would be generated when the user logs in and would be used to authenticate the user's identity for subsequent requests.
- ```PUT api/users/{id}```: Update a user by ID. PUT is used to update the entire user resource. E.g. updating an entire user profile.
- ```PATCH api/users/{id}```: Partially update a user by ID. PATCH is used to update a part of the user resource. E.g. updating just the user's email address
- ```DELETE api/users/{id}/profile-image```: Delete a user's profile image by ID. We use a singular resource name here because each user has only one profile image. If users had a collection of profile images, we would use a plural resource name and include the image ID in the URI. E.g. ```DELETE api/users/{id}/profile-images/{imageId}```.

### Advanced Examples
What if we were developing a developing payroll management system for a large company?

To assign an employee to a department:
- ```POST api/employees/{employeeId}/departments/{departmentId}```: Assign an employee to a department. The employeeId and departmentId would be included in the URI to specify which employee is being assigned to which department.
This uses the ```api/resource/{id}/nested-resource/{id}``` pattern, where the employee is the main resource and the department is the nested resource.

In some cases you might have a list/collection of department id's in the employee resource rather than having relationship entities. In that case you could use:
- ```POST api/employees/{employeeId}/departments```: Include a list of department IDs in the request body to assign an employee to multiple departments.
This uses the ```api/resource/{id}/nested-resource``` pattern, where the employee is the main resource and the departments are the nested resource.

What if we wanted to log employee activity like office attendance and meeting attendance? Assume we have the same resource for both office and meeting attendance. We could use the following pattern:
- ```POST api/logs/attendance```: In this case we have ```logs``` as the main resource rather than ```employees``` because we are creating a ```log``` resource for the attendance rather than updating the employee resource. ```attendance``` is not a nested resource but rather the type of log we are creating. In .NET for example we could have a ```Log``` class as a model with a ```LogType``` enum as a property to specify the log type.
This uses the ```api/resource/nested-resource``` pattern, where the logs are the main resource and attendance is the nested resource.

### Exceptions
There are some exceptions to the standard RESTful patterns when it comes to authentication and authorization.
When designing an authentication endpoint it is standard to use ```api/auth``` as the base URI rather than ```api/users```

- ```POST /api/auth/login```: Authenticate a user.
- ```POST /api/auth/register```: Register a new user.
- ```POST /api/auth/refresh```: Refresh an authentication token.

## Basic HTTP Status Codes
- 200 OK: The request was successful.
- 201 Created: The request was successful and a new resource was created.
- 204 No Content: The request was successful but there is no content to return.
- 400 Bad Request: The request was invalid or cannot be processed.
- 401 Unauthorized: The request requires authentication.
- 403 Forbidden: The server understood the request but refuses to authorize it.
- 404 Not Found: The requested resource was not found.
- 500 Internal Server Error: An error occurred on the server.

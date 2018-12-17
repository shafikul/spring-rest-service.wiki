## Welcome to the spring-rest-service API documentation!


### 1. Get employee list  

#####  URL: localhost:8080/api/v1/employees  

#####  Method: GET  

##### Success Response:

 ```json
  {
    "type": "RESULT",
    "status": 200,
    "message": "OK",
    "result": [
        {
            "id": 2,
            "fullName": "Employee B",
            "age": 32,
            "salary": 6500
        },
        {
            "id": 3,
            "fullName": "Employee S",
            "age": 20,
            "salary": 6500
        }
    ],
    "error": null
  }
```

##### Error Response:

```json
  {
    "type": "ERROR",
    "status": 404,
    "message": "Not Found",
    "result": null,
    "error": null
  }
```

### 2. Get employee by id  

#####  URL: localhost:8080/api/v1/employees/{id}  

#####  Method: GET  

##### Success Response:

 ```json
  {
    "type": "RESULT",
    "status": 200,
    "message": "OK",
    "result": {
        "id": 2,
        "fullName": "Employee B",
        "age": 32,
        "salary": 6500
    },
    "error": null
}
```

##### Error Response:

```json
  {
    "type": "ERROR",
    "status": 404,
    "message": "Not Found",
    "result": null,
    "error": null
  }
```

### 3. Filter and sort employee by age  

#####  URL: localhost:8080/api/v1/employees/filterByAge  

#####  Method: POST  

##### Request Body:

```json
  {
	"operator" : "gt",
	"sort" : "asc",
	"value" : 20
  }
```

##### Success Response:

 ```json
  {
    "type": "RESULT",
    "status": 200,
    "message": "OK",
    "result": [
        {
            "id": 2,
            "fullName": "Employee B",
            "age": 32,
            "salary": 6500
        },
        {
            "id": 4,
            "fullName": "Employee Efg",
            "age": 150,
            "salary": 6500
        }
    ],
    "error": null
}
```

##### Error Response:

```json
  {
    "type": "ERROR",
    "status": 400,
    "message": "Bad Request",
    "result": null,
    "error": [
        {
            "codes": [
                "Size.sortFilterBean.sort",
                "Size.sort",
                "Size.java.lang.String",
                "Size"
            ],
            "arguments": [
                {
                    "codes": [
                        "sortFilterBean.sort",
                        "sort"
                    ],
                    "arguments": null,
                    "defaultMessage": "sort",
                    "code": "sort"
                },
                4,
                3
            ],
            "defaultMessage": "sort Me must be between 3 and 4 characters e.g. asc, desc",
            "objectName": "sortFilterBean",
            "field": "sort",
            "rejectedValue": "ascsds",
            "bindingFailure": false,
            "code": "Size"
        }
    ]
}
```

### 4. Create employee record  

#####  URL: localhost:8080/api/v1/employees   

#####  Method: POST  

##### Request Body:

```json
  {
    "fullName": "Employee Sagar",
    "age": 150,
    "salary": 6500
  }
```

##### Success Response:

 ```json
  {
    "type": "RESULT",
    "status": 201,
    "message": "Created",
    "result": null,
    "error": null
  }
```

##### Error Response:

```json
  {
    "type": "ERROR",
    "status": 400,
    "message": "Bad Request",
    "result": null,
    "error": [
        {
            "codes": [
                "Min.employeeBean.age",
                "Min.age",
                "Min.java.lang.Integer",
                "Min"
            ],
            "arguments": [
                {
                    "codes": [
                        "employeeBean.age",
                        "age"
                    ],
                    "arguments": null,
                    "defaultMessage": "age",
                    "code": "age"
                },
                18
            ],
            "defaultMessage": "must be greater than or equal to 18",
            "objectName": "employeeBean",
            "field": "age",
            "rejectedValue": 2,
            "bindingFailure": false,
            "code": "Min"
        }
    ]
}
```

### 5. Update employee record  

#####  URL: localhost:8080/api/v1/employees/{id}   

#####  Method: PUT  

##### Request Body:

```json
  {
    "fullName": "Employee sagar Updated",
    "age": 20,
    "salary": 6500
  }
```

##### Success Response:

 ```json
  {
    "type": "RESULT",
    "status": 200,
    "message": "OK",
    "result": null,
    "error": null
  }
```

##### Error Response:

```json
  {
    "type": "ERROR",
    "status": 400,
    "message": "Bad Request",
    "result": null,
    "error": [
        {
            "codes": [
                "Min.employeeBean.age",
                "Min.age",
                "Min.java.lang.Integer",
                "Min"
            ],
            "arguments": [
                {
                    "codes": [
                        "employeeBean.age",
                        "age"
                    ],
                    "arguments": null,
                    "defaultMessage": "age",
                    "code": "age"
                },
                18
            ],
            "defaultMessage": "must be greater than or equal to 18",
            "objectName": "employeeBean",
            "field": "age",
            "rejectedValue": 2,
            "bindingFailure": false,
            "code": "Min"
        }
    ]
}
```
##### Record Not Found Error
```json
  {
    "type": "ERROR",
    "status": 404,
    "message": "Not Found",
    "result": null,
    "error": null
  }
```

### 6. Delete employee record  

#####  URL: localhost:8080/api/v1/employees/{id}   

#####  Method: DELETE  

##### Success Response:

 ```json
  {
    "type": "RESULT",
    "status": 200,
    "message": "OK",
    "result": null,
    "error": null
  }
```

##### Error Response:

```json
  {
    "type": "ERROR",
    "status": 404,
    "message": "Not Found",
    "result": null,
    "error": null
}
```

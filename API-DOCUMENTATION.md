## Welcome to the spring-rest-service wiki api documentation!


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
---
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
---
```json
  {
    "type": "ERROR",
    "status": 404,
    "message": "Not Found",
    "result": null,
    "error": null
  }
```

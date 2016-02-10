====New Health Measure
Create a new measure for the user and star the routing to check goal achievement
* Request: POST /process/measure
* Accepts: application/json
* Produces: application/json
* Requires Authorization: Yes
* Body
   {
    "typeId": {id of the type},
    "value" : {value of the measurement}
   }

* Response
    {
      "achievedGoals": [
        {
          "createdDate": "2016-02-09",
          "dueDate": "2016-02-09",
          "achieved": 1,
          "id": 14,
          "value": 600,
          "objective": ">",
          "hmType": {
            "name": "running",
            "id": 6,
            "units": "km"
          },
          "frequency": "daily"
        }
      ],
      "message": "{Funny message to display to the user}",
      "status": 200
    }
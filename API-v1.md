## Evaluation Assignments

### GET `"/groups_users/by_evaluator/#{user_id}.json`

Intended to populate the assignments list view from [Issue #6](https://github.com/21pstem/OfflineWebApp/issues/6). Mockup images are posted on the issue page.

Returns all evaluation assignments for the user_id passed in as a param. Assignments are embedded in the JSON response, with the key, "data." 

For the purposes of our demo, we have set up evaluation assignments for one user (user_id == 1), The user is assigned to groups in multiple grades within the same school. 

GET `"/groups_users/by_evaluator/1.json`

Response: 

```
{  
   "data":[  
      {  
         "id":1,
         "year_id":1,
         "semester":"1",
         "school_id":1,
         "grade":"1",
         "group_id":1,
         "user_id":1,
         "user_roles":"evaluator",
         "created_at":"2019-09-16T13:39:18.674Z",
         "updated_at":"2019-09-16T13:39:18.674Z",
         "active":true
      },
      ...
   ],
   "error":""
}
```

Note: "error" will be changed to "errors," and contain an array of strings. 
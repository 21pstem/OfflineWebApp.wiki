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
   "errors": [

   ]
}
```

Note: the "errors" array will either be empty, or contain an array of error messages in string form. 



## Evaluations

### GET `/groups_evals/#{:id}`
Returns JSON for a single evaluation by id. If no GroupsEval record is found with the id passed in as a param, the the GroupsEval data in the response will have all fields set equal to null.

GET `/groups_evals/1`

Response:
```
{  
   "data":{  
      "groups_eval":{  
         "id":1,
         "year_id":1,
         "semester":"1",
         "school_id":1,
         "grade":"1",
         "group_id":1,
         "evaluator_user_id":1,
         "evaluator_group_user_id":1,
         "portf_plan_rating":"H",
         "portf_analysis_rating":"P",
         "proto_title":"N",
         "proto_rating":"H",
         "poster_abstract_rating":"P",
         "poster_intro_abstr_rating":"P",
         "poster_mat_meth_rating":"N",
         "poster_results_rating":"H",
         "poster_discussion_rating":"H",
         "poster_citation_rating":"P",
         "poster_design_rating":"P",
         "poster_summary_comments":"H",
         "rejected":false,
         "created_at":"2019-09-16T13:39:18.736Z",
         "updated_at":"2019-09-16T13:39:18.736Z",
         "active":true
      }
   },
   "errors":[

   ]
}
```
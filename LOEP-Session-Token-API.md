# LOEP Session Token API

The LOEP Session Token API is a **REST API** that allows third-party applications to generate session tokens that can be later used for different actions such as embedding evaluation web forms and showing results of evaluations through charts.
This documentation belongs to the **version 1.0** of the API. 

## Authentication

The LOEP Session Token API uses HTTP basic authentication (which can be used over HTTP or HTTPs).
The credentials to be included in the _HTTP Authentication Header_ should be: the **name** of the application as registered in LOEP, and the **authentication token** provided by LOEP for such application.  
An authenticated application only has permissions to access data of their own Learning Objects (i.e. the Learning Objects that it has registered).  
  
## API Specification

The endpoint of the LOEP Session Token API in a LOEP instance is:  
**http(s)://domain/api/v1/session_token**

All reponses are provided in JSON format.

The following table summarizes the methods offered by the API:

| Request        | Description |
|:-------------|:-------------|
| GET /api/v1/session_token      | Returns a new session token for the application. The data for the session token can be provided in the "session_token" parameter (see table 'Session Token Data').|
| POST /api/v1/session_token      | Returns a new session token for the application. The data for the session token can be provided in the "session_token" parameter (see table 'Session Token Data'). |
| POST /api/v1/session_token/current      | Returns the latest active session token of the application. If there are no active session tokens, a new one is created. |

&nbsp;  

## Session Token Data

All fields are optional.  

| Field        | Description |
|:-------------|:-------------|
| action | The action for which the session token is requested. Possible values: "all", "evaluate", and "showchart". **Default value is "all"**. The "evaluate" action allows to perform an evaluation of a Learning Object. The "showchart" action allows to display the results of the evaluations of a Learning Object through charts. The "all" action allows to perform any of the above actions. |
| repository | Name of the application (as registered in LOEP) that requests the session token. |
| lo_id_repository | Identifier within the application of the Learning Object over which the action (evaluate/showchart) can be performed. For instance, if _action_ is "evaluate" and the _lo_id_repository_ field is provided, the session token will only allow to evaluate the Learning Object with such identifier. |
| evmethod_name | Name of the evaluation model for which the action is allowed. For instance, if _action_ is "evaluate" and _evmethod_name_ is wblts, the session token will only allow to perform evaluations according to the WBLT-S evaluation model. This field can be combined with the _lo_id_repository_ field.|
| permanent | If true, the session token will never expire. Default value is false. |
| hours | If the session token is not permanent, _hours_ is the number of hours that the session token will remain active before it expires. Default value is 12. |
| multiple | If true, the session token can be used to perform multiple evaluations. Otherwise, the session token will be invalidated after its first use. Default value is false. |
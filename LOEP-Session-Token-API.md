# LOEP Session Token API

The LOEP Session Token API is a **REST API** that allows third-party applications to generate session tokens that can be later used for different actions such as embedding evaluation web forms and showing results of evaluations through graphs.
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
| GET /api/v1/session_token      | Returns a new session token for the application.|
| POST /api/v1/session_token      | Returns a new session token for the application. |
| POST /api/v1/session_token/current      | Returns the last active session token of the application.|


&nbsp;  

## Session Token Data

| Field        | Description |
|:-------------|:-------------|
| action_params | Action params of the session token. |
| lo_id_repository | Identifier of the Learning Object within the application. |
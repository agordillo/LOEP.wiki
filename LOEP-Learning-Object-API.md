# LOEP Learning Object API

The LOEP Learning Object API is a **REST API** that allows third-party applications to register and manage Learning Objects in a LOEP instance.  
This documentation belongs to the **version 1.0** of API. 

## Authentication

The LOEP Learning Object API uses HTTP basic authentication (both over HTTP and HTTPs).
The credentials to be included in the _HTTP Authentication Header_ should be: the **name** of the application as registered in LOEP, and the **authentication token** provided by LOEP for such application.  
An authenticated application only has permissions to manage their own Learning Objects.  
  
## API Specification

The endpoint of the LOEP Learning Object API in a LOEP instance is:  
**http(s)://domain/api/v1/los**

All reponses are provided in JSON format. All data required by the different methods of the API should be provided in JSON format as well.  

The following table summarizes the methods offered by the API:

| Request        | Description |
|:-------------|:-------------|
| GET /api/v1/los      | Returns all the Learning Objects registered by the application in the LOEP instance.|
| GET /api/v1/los/:id      | Returns the Learning Object with id _:id_ registered by the application in the LOEP instance.|
| POST /api/v1/los      | Registers a new Learning Object in the LOEP instance. The different data that should or can be specified for a Learning Object are listed in the table 'Learning Object Data'.|
| PUT /api/v1/los/:id      | Updates the Learning Object with id _:id_ registered by the application in the LOEP instance. The different data that can be specified for a Learning Object are listed in the table 'Learning Object Data'.|
| DELETE /api/v1/los/:id      | Deletes the Learning Object with id _:id_ registered by the application in the LOEP instance.|


&nbsp;  

## Learning Object Data

| Field        | Description |
|:-------------|:-------------|
| repository | The name of the repository (as registered in LOEP) to which the Learning Object belongs. |
| id_repository | The identifier of the Learning Object within its repository. |
| name | Name of the Learning Object. This field is mandatory. |
| description | Description of the Learning Object. |
| url | The URL (i.e. location) of the Learning Object. This field is mandatory. |
| metadata_url | The URL of the metadata instance that describe the Learning Object. This URL is neccessary to evaluate the metadata quality of the Learning Object. |
| tag_list | A list of keywords for the Learning Object. |
| lanCode | The language code of the Learning Object. |
| lotype | . |
| technology | . |
| interactions | Interactions of the Learning Object. Data for the interactions should be provided according to the data model shown in the table Learning Object Interaction Data |
| hasText | . |
| hasImages | . |
| hasVideos | . |
| hasAudios | . |
| hasQuizzes | . |
| hasWebs | . |
| hasFlashObjects | . |
| hasApplets | . |
| hasDocuments | . |
| hasFlashcards | . |
| hasVirtualTours | . |
| hasEnrichedVideos | . |
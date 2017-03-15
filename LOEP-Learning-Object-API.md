# LOEP Learning Object API

The LOEP Learning Object API is a **REST API** that allows third-party applications to register and manage Learning Objects in a LOEP instance.  
This documentation belongs to the **version 1.0** of the API. 

## Authentication

The LOEP Learning Object API uses HTTP basic authentication (which can be used over HTTP or HTTPs).
The credentials to be included in the _HTTP Authentication Header_ should be: the **name** of the application as registered in LOEP, and the **authentication token** provided by LOEP for such application.  
An authenticated application only has permissions to manage their own Learning Objects (i.e. the Learning Objects that it has registered).  
  
## API Specification

The endpoint of the LOEP Learning Object API in a LOEP instance is:  
**http(s)://domain/api/v1/los**

All reponses are provided in JSON format. All data required by the different methods of the API should be provided in JSON format as well.  

The following table summarizes the methods offered by the API:

| Request        | Description |
|:-------------|:-------------|
| GET /api/v1/los      | Returns all the Learning Objects registered by the application in the LOEP instance. The data provided by LOEP for each Learning Objects are listed in the page of the [LOEP Callback API](https://github.com/agordillo/LOEP/wiki/LOEP-Callback-API). |
| GET /api/v1/los/:id      | Returns the Learning Object with id _:id_ registered by the application in the LOEP instance. If the param "use_id_loep" is included (with any value), _:id_ should be the id of the Learning Object in LOEP. Otherwise, _:id_ should be the id of the Learning Object within the application (i.e. id_repository). The data provided by LOEP for the Learning Objects are listed in the page of the [LOEP Callback API](https://github.com/agordillo/LOEP/wiki/LOEP-Callback-API). |
| POST /api/v1/los      | Registers a new Learning Object in the LOEP instance. The different data that should or can be specified for a Learning Object in the "lo" param are listed in the table 'Learning Object Data'.|
| PUT /api/v1/los/:id      | Updates the Learning Object with id _:id_ registered by the application in the LOEP instance. If the param "use_id_loep" is included (with any value), _:id_ should be the id of the Learning Object in LOEP. Otherwise, _:id_ should be the id of the Learning Object within the application (i.e. id_repository). The different data that can be specified for a Learning Object in the "lo" param are listed in the table 'Learning Object Data'.|
| DELETE /api/v1/los/:id      | Deletes the Learning Object with id _:id_ registered by the application in the LOEP instance. If the param "use_id_loep" is included (with any value), _:id_ should be the id of the Learning Object in LOEP. Otherwise, _:id_ should be the id of the Learning Object within the application (i.e. id_repository). |


&nbsp;  

## Learning Object Data

| Field        | Description |
|:-------------|:-------------|
| name | Name of the Learning Object. **This field is mandatory**. |
| url | The URL (i.e. location) of the Learning Object. **This field is mandatory**. |
| metadata_url | The URL of the metadata instance that describe the Learning Object. This URL is necessary to evaluate the quality of the metadata of the Learning Object. |
| repository | The name of the repository (as registered in LOEP) to which the Learning Object belongs. |
| id_repository | The identifier of the Learning Object within its repository or application. |
| scope | Scope in which the Learning Object is available in the LOEP platform. Scope can have three possible values: "Private", "Protected", and "Public". The default value is "Private". |
| description | Description of the Learning Object. |
| tag_list | A list of keywords for the Learning Object. |
| lanCode | The language code of the Learning Object. Possible values: "en", "es", "de", "nl", "hu", "fr", "it", and "lanot" (for other languages).|
| lotype | A string indicating the type of the Learning Object (e.g. "slideshow"). |
| technology | A string indicating the techhnology in which the Learning Object has been developed (e.g. "html"). |
| interactions | Learning analytics obtained from the interactions of the Learning Object. These data are represented according to the data model shown in the table 'Learning Object Interaction Data'. |
| hasText | "1" if the Learning Object contains text, "0" otherwise. |
| hasImages | "1" if the Learning Object contains images, "0" otherwise. |
| hasVideos | "1" if the Learning Object contains videos, "0" otherwise. |
| hasAudios | "1" if the Learning Object contains audios, "0" otherwise. |
| hasQuizzes | "1" if the Learning Object contains quizzes or questions, "0" otherwise. |
| hasWebs | "1" if the Learning Object contains websites, "0" otherwise. |
| hasFlashObjects | "1" if the Learning Object contains flash objects, "0" otherwise. |
| hasApplets | "1" if the Learning Object contains applets, "0" otherwise. |
| hasDocuments | "1" if the Learning Object contains documents, "0" otherwise. |
| hasFlashcards | "1" if the Learning Object contains Flashcards, "0" otherwise. |
| hasVirtualTours | "1" if the Learning Object contains Virtual Tours, "0" otherwise. |
| hasEnrichedVideos | "1" if the Learning Object contains Enriched Videos, "0" otherwise. |

&nbsp;  

## Learning Object Interaction Data

| Field        | Description |
|:-------------|:-------------|
| nsamples | The total number of interactions (i.e. samples) from which the learning analytics have been generated.  |
| interactions | An array with the learning analytics obtained from the Learning Object interactions. |
| interactions["tlo"] | Average time spent in the Learning Object per learner session, in seconds.  |
| interactions["permanency_rate"] | Percentage of users that do not abandon the Learning Object in the first 30 seconds.  |
| interactions["nclicks"] | Average number of mouse clicks per learner session.  |  
  
&nbsp;  
  
## Ruby LOEP Learning Object API

LOEP provides a Ruby API that can by used by third-party server applications to use several methods of the LOEP Learning Object API.

This API can be found at: [https://github.com/ging/vish/blob/master/app/models/loep.rb](https://github.com/ging/vish/blob/master/app/models/loep.rb).  
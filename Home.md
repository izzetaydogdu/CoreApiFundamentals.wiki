#  Welcome to the CoreApiFundamentals wiki! 

## What this course will teach you:
- Creating an API with ASP.NET Core
- Creating API Controllers
- Querying and Modifying Data
- Using Association Controllers
- Defining Operational APIs
- Versioning APIs with MVC 6

### What is this course built with ?
- Git & GitHub
- Visual Studio 2019 (16.6)
- ASP.NET Core 3.1
- Entity Framework Core 3.1
- Automapper 8.0.1
- Postman v7.30
- Versioning 4.1.1


## How Does HTTP Work?

                                VERB       -POST
                                HEADERS     -Content Length:11  
                                CONTENT     -Hello World
                                     Request
                              ------------------>

  > Client  -------------------------------------------------------------------------   Server

                                 <-------------------
                                      Response
                                STATUS CODE   -201
                                 HEADERS      -Content Type:text 
                                 CONTENT      -Hello World

> ### GET
> - Retrieve a resource

> ### POST
> - Add a new resource

> ### PUT
> - Update an existing resource

> ### PATCH
> - Update an existing resource with set of changes

> ### DELETE
> - Remove the existing resource

**********
## What is REST?
REpresentational State Transfer*
- Concepts include :
  - Separation of Client and Server
  - Server Requests are Stateless
  - Cacheable Requests
  - Uniform Interface

## What are Resources?
People , Invoices , Products

### Are Resoruces just Entities?

Context --- [  one or more entity    ] -----   Resource

URIs are just path to Resources 

**************

>  **Camp**--------------> **Location**
> 
>  **Camp**--------------> **Talk**
> 
>  **Talk**-----------------> **Speaker**


This are the entities!

*************

## Design the API 

> * http://..../[Route]

> * http://..../api/camps
> * http://..../api/camps/ATL2018
> * http://..../api/camps/ATL2018/talks
> * http://..../api/camps/ATL2018/talks?topic=database
> * http://..../api/camps/ATL018/talks/1
> * http://..../api/camps/ATL2018/talks/1/speaker
> * http://..../api/reloadconfig

Action -> Controller
Execute Action -> Response

******************

## Status Code 

>  **Code**  -------   **Description** 
> * 200    -------          OK             
> * 201    -------       Created        
> * 202    -------       Accepted       
> * 302    -------         Found            
> * 304    -------          Not Modified    
> * 307    -------          Temp Redirect    
> * 308    -------          Perm Redirect     
> * 400    -------          Bad Request
> * 401    -------          Not Authorized
> * 403    -------          Forbidden
> * 404    -------          Not Found
> * 405    -------         Method Not Allowed
> * 409    -------         Conflict
> * 500    -------         Internal Error

## Minimum Status Codes to Use

>  **Code**  -------    **Description**  -------    **Real Story**
> * 200      -------           OK          -------     "It Worked"
> * 400      -------        Bad Request    -------     "You did bad"
> * 500      -------       Internal Error  -------     "We did bad"



## Other Status Code to Use

>  **Code**  -------    **Description**
> * 201   -------    Created
> * 304   -------    Not Modified
> * 404   -------    Not Found
> * 401   -------    Unauthorized
> * 403   -------    Forbidden


## Why Models instead of Entities?
- Payload is a contract with your users
- Likely want to filter data for security too
- Surrogate Keys are useful too

************

## URI Design

> Resource          ----------       **GET**(read) ----------  **POST**(create)  ----------    **PUT**(update)  ----------   **DELETE**(delete)
> * /customers      ----------          Get List   ----------   Create Item      ----------     Update Batch    ----------     Error
> * /customers/123  ----------          Get Item   ----------   Error            ----------     Update Item     ----------     Delete Item
 
> Resource    ----------      **GET**(read) ----------   **POST**(insert)  ----------       **PUT**(update)  ----------     **DELETE**(delete)
> * /customers    ----------    Get List  ----------   New Item      ----------       Status Code Only  ----------  Status Code Only*
> * /customers/123 ----------   Get Item   ----------  Status Code Only* ----------   Update Item   ----------     Status Code Only



*Error Status Code

**************

## Design Your API with Associations

> `CampsController`
> * /api/camps                                
> * /api/camps/atl2016

> `TalksController`
> * /api/camps/atl2016/talks                  
> * /api/camps/atl2016/talks/1

***************

## Versioning in the URI  
 
> // add package :............ Microsoft.AspNetCore.Mvc.Versioning

> // URI Path................../api/v2/Camps

> // Query String ............/api/Camps?version=2.0


### Versioning with Headers

> * GET /api/camps HTTP/1.1
> * Host: localhost:44388
> * Content-Type: application/json
> * X-Version: 2.0


### Versioning with Accept Header

> * GET /api/camps HTTP/1.1
> * Host: localhost:44388
> * Content-Type: application/json
> * Accept: application/json;version=2.0


### Versioning with Content Type

> *  GET /api/camps HTTP/1.1
> *  Host: localhost:44388
> *  Content-Type: application/vnd.yourapp.camp.v1+json
> *  Accept: application/vnd.yourapp.camp.v1+json

*************
> Pluralsight Courses by  [Shawn Wildermuth](https://app.pluralsight.com/profile/author/shawn-wildermuth)

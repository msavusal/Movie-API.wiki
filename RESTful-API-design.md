# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>must design the RESTful API.The minimum requirements are summarized in the&nbsp;<a href="">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Understand REST principles</li>
<li>Understand connectedness and/or hypermedia</li>
<li>Design a small API</li>
<li>Write API documentation</li>
</ul>

<p>
	You have two options:
		<ol>
			<li>Implement the API using a non-hypermedia format (RESTful CRUD). In this case, it is mandatory that all your resources are connected. <strong>You cannot get full points in this section if you do not design your API using an hypermedia format</strong></li>
			<li>Using an hypermedia format. Lots of examples provided in Exercise 3. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
		</ol>

</p>

<strong>The recommended step-by-step process &nbsp;is:</strong>
<ol>
<li><strong>Identify all the resources</strong>&nbsp;to be exposed by the Web API. To that end, students should make an abstraction of the concepts defined in section 1. Be aware that a one-to-one mapping between the resources and the concepts defined in section 1 is not usually the best option. Sometimes it is better to pack several concepts in the same resource.</li>
<li><strong>Establish the resource hierarchy and assign a URI to each resource.</strong></li>
<li>Establish relations and possible actions among resources.&nbsp;<strong>Create the state diagram of your API.</strong></li>
<li><strong>Expose</strong>&nbsp;each one of the resources&nbsp;<strong>to the uniform interface</strong>.</li>
<li><strong>Design the resource representation using adequate format. </strong><br />
<ol>
<li>Define the media type and its extension (if any)</li>
<li>Define the profiles (if you are using an hypermedia format). Try to reuse existing profiles as much as possible. For instance, utilize schemas defined in <a href="http://schema.org/docs/schemas.html">schemas.org</a>.
<li>Do not forget to include the format of the requests. If you are using hypermedia format and the media type does not define the format of the requests, they must be defined in the profile. Otherwise, the request formats must be defined in the documentation.</li>
<ul>
</ul>
</li></ol></li>
<li><strong>Define protocol attributes</strong>: headers, possible response codes ... must be clearly specified both for requests and responses.</li>
<li>Define the&nbsp;<strong>error conditions</strong>. When errors are triggered?
<ul>
<li>Define the format of each HTTP error response, including message body, status code and headers.&nbsp;</li>
<li>It is recommended to use a hypermedia type for the response. <a href="http://soabits.blogspot.no/2013/05/error-handling-considerations-and-best.html">This blog post</a> contains some good recommendations.</li></ul></li></ol>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API design

## Resources and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<ol>
<li>Fill the table below with a description of the API resources</li>
<li>Include a state diagram of your application, in which each resource is a state. Describe also the state transitions. To build this diagram you should reuse the diagram created in DL1. You can use online tools such as <a href="https://www.draw.io/">draw.io or <a href="https://www.lucidchart.com/">lucidchart</a> to create the diagrams. You have an example in the following image</li>
</ol>
<img src="uploads/448d6edbd82d4784e9aff04dcbb1c60c/Forum_state_diagram.png"></img>


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 2.5 points after completing this section.

<ul>
	<li>Resource table with URLs and short descriptions is provided: <strong>0.5</strong></li>
	<li>State diagram with transitions exists (see below): <strong>0.5</strong></li>
	<li>State diagram follows relationships from DL1: <strong>0.5</strong></li>
	<li>State diagram is correct, states make sense, transitions are clear and all possible transitions documented: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

|  Resource name     | Resource url                         | Resource description                     |
|:-----------------: |:------------------------------------:|:----------------------------------------:|
|   Front page       |   /                                  |  List of available model-lists           |
|   User list        |   /users/                            |  Registered user list                    |
|   User detail      |   /users/{id}                        |  User details                            |
|   User reviews     |   /users/{id}/reviews/               |  List of reviews from specific user      |
|   User comments    |   /users/{id}/comments/              |  List of comments from specific user     |
|   User actors      |   /users/{id}/actors/                |  List of added actors from specific user |
|   Movie list       |   /movies/                           |  Movie resources                         |
|   Movie detail     |   /movies/{id}                       |  Movie details                           |
|   Movie actors     |   /movies/{id}/actors/               |  List of actors in the movie             |
|   Movie categories |   /movies/{id}/categories/           |  List of categories in the movie         |
|   Review list      |   /movies/{id}/reviews/              |  List of specific movie reviews          |
|   Review detail    |   /movies/{id}/reviews/{id}          |  Review details from specific movie      |
|   Comment list     |   /movies/{id}/comments/             |  List of specific movie comments         |
|   Comment detail   |   /movies/{id}/comments/{id}         |  Comment details from specific movie     |
|   Group list       |   /groups/                           |  Registered groups list                  |
|   Group detail     |   /groups/{id}                       |  User group details                      |
|   Actor list       |   /actors/                           |  Actors who appear in movies             |
|   Actor detail     |   /actors/{id}                       |  Actor details                           |
|   Category list    |   /categories/                       |  Descriptive Movie Categories            |
|   Category detail  |   /categories/{id}                   |  Category details                        |

:pencil2: *Draw here your state machine diagram*
![State Diagram](https://raw.githubusercontent.com/wiki/msavusal/Movie-API/uploads/state_diagram.png)


## Uniform interface

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Fill the following table with a description of how your resources are exposed to the uniform interface (GET, PUT/PATCH, POST and DELETE methods). You must describe the action executed in each request.  For example, a GET request to the URL /messages/{message_id} "gets the body and the title of a specific message".

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1 point)</strong>
</summary>

<bloquote>
You can get a maximum of 1 points after completing this section.
<ul>
<li>The uniform interface shows all possible requests and actions are described for each: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

___


|                 | **GET**|**PUT**|**PATCH**|**POST**|**DELETE**|
|:---------------:|:------:|:-----:|:-------:|:------:|:--------:|
| Front page      | Get list of all model lists | | | | | 
| User list       | Get list of all users| | | Post a new user | |
| User detail     | Get user details | Update user | Update user with partial information | | Delete user |
| User reviews    | Get list of user reviews | | | | |
| User comments   | Get list of user comments | | | | |
| User actors     | Get list of user added actors | | | | |
| Movie list      | Get list of all movies | | | Post a new movie | | 
| Movie detail    | Get movie details | Update movie | Update movie with partial information | | Delete movie | 
| Movie actors    | Get list of actors in the movie | | | | |
| Movie categories| Get list of categories in the movie | | | | |
| Review list     | Get list of all reviews | | | Post a new review | | 
| Review detail   | Get review details | Update review | Update review with partial information | | Delete review | 
| Comment list    | Get list of all comments | | | Post a new comment | | 
| Comment detail  | Get comment details | Update comment | Update comment with partial information | | Delete comment | 
| Group list      | Get list of all groups| | | Post a new group | | 
| Group detail    | Get group  details | Update group | Update group with partial information | | Delete group | 
| Actor list      | Get list of all actors| | | Post a new actor | | 
| Actor detail    | Get actor details | Update actor | | | Delete actor | 
| Category list   | Get list of all categories| | | Post a new category | | 
| Category detail | Get category details | Update category | Update category with partial information | | Delete category | 

## API design

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 2 and 3 (e.g. Apiary) to document the API. Follow the format specified in that exercise also.
You can take the <a href="https://developer.paypal.com/docs/api/">Paypal REST API</a> or <a href="http://docs.tvflix.apiary.io/">TVflix service REST API</a> (created by previous year students) as a model. 


For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>If you are using an hypermedia type you must provide the profile utilized, including. 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li></ul>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 13.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 13.5 points in this section:
<ul>
<li> You are using a hypermedia API: <strong>3.0</strong></li>
<li>Each request has the correct media type: <strong>0.5</strong></li>
<li>The media type is used according to its specification: <strong>1.5</strong></li>
<li>Link relations are described (either in the profile for hypermedia types, or in the resource documentation for the CRUD approach): <strong>1.0</strong>
	<ul>
		<li>Do not forget you can use link relations from <a href="http://www.iana.org/assignments/link-relations/link-relations.xhtml">http://www.iana.org/assignments/link-relations/link-relations.xhtml</a></li>
	</ul>
</li>
<li>Attributes are clearly explained ( either in the profile - for hypermedia types - or in the resource documentation - for the CRUD approach -): <strong>1.0</strong></li>
<li>Examples are provided for each request: <strong>0.5</strong></li>
<li>Examples provided for each request do not contain errors: <strong>0.5</strong></li>
<li>Examples are provided for each response: <strong>1.0</strong></li>
<li>Examples provided for each response do not contain errors: <strong>1.0</strong></li>
<li>Examples includes error responses <strong>0.25</strong></li>
<li>Examples provided in error responses do not contain errors <strong>0.25</strong></li>
<li>Examples have correct headers: <strong>0.5</strong></li>
<li>Profiles are linked in each response (only for hypermedia APIs, CRUD implementation receive 0 points in this section): <strong>0.5</strong></li>
<li>Examples use correct status codes: <strong>1.0</strong></li>
<li>Design is coherent: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: <strong>Include here the link to the hypermedia API documentation </strong>

https://movieapi94.docs.apiary.io


## REST conformance

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in the four principles: <strong>Addressability, Uniform interface, Connectedness, Statlessness</strong>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 8 points)</strong>
</summary>

<bloquote>
You can get a maximum of 8 points in this section:
<ul>
	<li>The justification is clear and coherent, and shows an understanding of REST principles: <strong>2.0</strong></li>
	<li>The Api is addressable (no errors regarding addressability): <strong>1.0</strong></li>
	<li>The Api uses correctly the uniform interface: <strong>1.0</strong></li>
	<li>The Api does not hold state in the server: <strong>0.5</strong></li>
	<li>The different resources of the API are connected, that is there are not isolated resources: <strong>2.0</strong>
		<ul>
			<li>isolated resource is a resource that either is not linked to from anywhere, or doesn't contain links itself</li>
		</ul>
	</li>
	<li>Protocol semantics are clearly provided either by the response or by the profile (If you are using a CRUD API you won't get points in this section): <strong>1.5</strong>
</ul>

</bloquote>

</details>

---
<strong>Addressability</strong>

According to resource-oriented architecture literature, the “key abstraction” of information and data in REST is the concept of a resource, and that each resource must be addressable via an URI. An application is considered addressable if objects and resources in a system are reachable through a unique identifier. These unique identifiers are called Uniform Resource identifiers (URIs), and an application that conforms to the princinciple of addressability has a URI for every piece of information it capable of serving. 

Our API is addressable, because we provide a logical and clear hierarchy for accessing all of our resources. For example the profile of a single unique user can be accessed through a URL address in the form of a path “/users/{id}”. All of our resources are exposed via real URLs and they are not hidden or only accessible through specific instructions.

<strong>Uniform interface</strong>

The basic idea of the uniform interface principle in REST is that resources are manipulated with a small set of well-defined methods and operations. These are the methods of the application protocol used to distribute services. There are no “action” parameters in the URI and the system uses only the methods of HTTP for services. HTTP has a small, fixed set of operational methods. Each method has a specific purpose and meaning. GET and HEAD requests are requests for information, where GET requests are answered with a header and a representation. With HEAD only headers are sent in response. PUT requests manipulate data to try and change a resource to match the representation sent by the client with their PUT request. DELETE request is a request by the client that the resource should no longer exist. a POST request is the opposite of DELETE, where a the client attempts to create a new resource from an existing one. A POST request can also be used to append to an existing resource. Other HTTP requests exist, but these five are the ones most prominent in REST literature.  

Our API has a uniform interface, because our resources are manipulated with a few simple HTTP requests. These requests are: GET, PUT, PATCH, POST and DELETE. GET requests are used by the client to fetch resources, for example to fetch a list of movies. PUT and PATCH are used to update existing resources, for example to edit a comment or a review. POST request is used to create new resources, such as adding new actors or movies. DELETE request is used to remove resources. 

<strong>Statelessness</strong>

Client-server interaction is considered stateless if the server does not log or store client made requests, history or session. The server treats each and every request as new.When new resources that require a related user are created this information is handled on client side and does not require any interaction from the server. The server does not log or store user request information. 

If client application needs to be a stateful application for the end user, where user logs in once and do other authorized operations thereafter, then each request from the client should contain all the information necessary to service the request – including authentication and authorization details. No client context shall be stored on the server between requests. The client is responsible for managing the state of the application.

<strong>Connectedness</strong>

Connectedness as a REST principle is considered to be the state of all resources being connected in some way. With hypermedia acting as the engine of the web application (HATEOAS), the server guides the client’s path by serving “hypermedia”: links and forms inside hypertext representations. The server sends the client guidelines about which states are near the current one. In addition to resources being connected, the quality of having links can be called “connectedness”. Resources should link to each other in their representations.

Our service can be considered to have the quality of "connectedness", because all of our resources are linked through hypermedia in the form of links or forms in the representations. The client can make a path through our application by following links and filling in comment boxes and forms. The client does not have to "construct" the URl by themselves to use our service.

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Resources and relations, RESTful API design|Jaakko Seppänen|20h| 
|RESTful API design, Uniform interface|Markus Savusalo|15h| 
|Resources and relations, REST conformance|Tuomas Savusalo|15h| 
|||| 
|||| 
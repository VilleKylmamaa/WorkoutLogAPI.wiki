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
			<li>Using an hypermedia format. Lots of examples provided in Exercise 2. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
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

:pencil2: *This table might serve you as a guide*

### API Resources


WorkoutCollection, ExerciseCollection and WeeklyProgrammingCollection are the root level collections, which are also the links available from the API entry point.

There are two linked paths that lead to the SetsWithinWorkout and SetItem, which the state diagram should help visualize:

WorkoutCollection -> WorkoutItem -> ExercisesWithinWorkout -> ExerciseItem -> SetsWithinWorkout -> SetItem

and 

ExerciseCollection -> ExerciseItem -> WorkoutsByExercise -> WorkoutItem -> SetsWithinWorkout -> SetItem

I have designed this structure because I considered that when adding workouts the path starting from WorkoutCollection is natural, but when searching for data for a specific exercise, for example for finding all the workouts the exercise has been trained in or for graphing max data entries, it's logical to start from ExerciseCollection.

Some of the resources have two resource URLs because there are two paths to the same resource. They are also represented twice in the state diagram. For example.

Resource description is pushed to the far right because of the long URLs. You might have to scroll right.

|  Resource name       | Resource url | Resource description |
|:-------------------: |:------------:|:--------------------:|
|WorkoutCollection|/api/workouts/|Collection of all workouts|
|WorkoutItem|/api/workouts/<workout_id>/ <br /><br /> /exercises/<exercise_name>/workouts/<workout_id>/|A single workout|
|ExerciseCollection|/api/exercises/|Collection of all exercises|
|ExercisesWithinWorkout|/api/workouts/<workout_id>/exercises/|Collection of all exercises within a specific workout|
|ExerciseItem|/api/exercises/<exercise_name>/ <br /><br /> /workouts/<workout_id>/exercises/<exercise_name>/|A single exercise|
|SetsWithinWorkout|/api/workouts/<workout_id>/exercises/<exercise_name>/sets/ <br /><br /> /exercises/<exercise_name>/workouts/<workout_id>/sets/|All sets done in a specific workout for a specific exercise|
|SetItem|/api/workouts/<workout_id>/sets/<exercise_name>/<order_in_workout>/ <br /><br /> /exercises/<exercise_name>/workouts/<workout_id>/sets/<order_in_workout>/|A specific set done in a specific workout for a specific exercise|
|MaxDataForExercise|/api/exercises/<exercise_name>/max-data/|Max data collection for a specific exercise|
|MaxDataItem|/api/exercises/<exercise_name>/max-data/<order_for_exercise>/|A single max data entry for a specific exercise|
|WeeklyProgrammingCollection|/api/weekly-programming/|Collection of all weekly programming data|
|WeeklyProgrammingForExercise|/exercises/<exercise_name>/weekly-programming/|Collection of all weekly programming data for a specific exercise|
|WeeklyProgrammingItem|/api/weekly-programming/<exercise_type>/<week_number>/ <br /><br /> /exercises/<exercise_name>/weekly-programming/<exercise_type>/<week_number>/|A single weekly programming data entry for a specific week and a specific exercise type|


:pencil2: *Draw here your state machine diagram*

### State Diagram


![State diagram](https://raw.githubusercontent.com/VilleKylmamaa/WorkoutLogAPI/main/uploads/state-diagram.png)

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
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 0.75 point)</strong>
</summary>

<bloquote>
You can get a maximum of 0.75 points after completing this section.
<ul>
<li>The uniform interface shows all possible requests and actions are described for each: <strong>0.75</strong></li>
</ul>
</bloquote>

</details>

___

:pencil2: *This table might serve you as a guide*


### Uniform interface table

|         | **GET**|**PUT**|**PATCH**|**POST**|**DELETE**|
|:------: |:------:|:-----:|:-------:|:------:|:--------:|
|WorkoutCollection|gets all the workout sessions|||creates a new workout session|| 
|WorkoutsByExercise|gets all the workout sessions in which a specific exercise has been done||||| 
|WorkoutItem|gets in a specific workout session, including the exercises done within it and the sets done for the exercises|edits the data values in a specific workout session|||deletes a specific workout session|  
|ExerciseCollection|gets all the exercises, including all their max data and the sets done for the exercises|||creates a new exercise|| 
|ExercisesWithinWorkout|gets all the exercises which were done in a specific workout|||creates a new exercise and adds it to the workout, or adds an existing one if it already exists|| 
|ExerciseItem|gets a specific exercise, including all its max data and the sets done for it|edits the specific exercise|||deletes the specific exercise and all its max data and sets|  
|SetsWithinWorkout|gets all sets done in a specific workout for a specific exercise|||Adds a new set to the specific workout for the specific exercise||  
|SetItem|gets a specific set done in a specific workout for a specific exercise|edits the specific set|||deletes the specific set|  
|MaxDataForExerciseCollection|gets all the max data for a specific exercise|||adds new max data entry||  
|MaxDataItem|gets a specific max data entry for a specific exercise|edits the specific max data entry|||deletes the specific max data|  
|WeeklyProgrammingCollection|gets all the weekly programming data|||creates a new weekly programming data entry||  
|WeeklyProgrammingForExercise|gets all weekly programming data entries for a specific exercise|||||  
|WeeklyProgrammingItem|gets a specific weekly programming data entry for a specific exercise type and week number|edits the specific weekly programming data entry|||deletes the specific weekly programming data entry|  


## API design

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 2 (e.g. Apiary) to document the API. Follow the format specified in that exercise also.
You can take the <a href="http://docs.tvflix.apiary.io/">TVflix service REST API</a> or <a href="https://cryptotrading.docs.apiary.io/#">Cryptotrading API</a>(created by previous year students) as a model. 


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
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 13.75 points)</strong>
</summary>

<bloquote>
You can get a maximum of 13.75 points in this section:
<ul>
<li> You are using a hypermedia API: <strong>3.0</strong></li>
<li>Each request has the correct media type: <strong>0.5</strong></li>
<li>The media type is used according to its specification: <strong>1.0</strong></li>
<li>Link relations are described (either in the profile for hypermedia types, or in the resource documentation for the CRUD approach): <strong>1.0</strong>
	<ul>
		<li>Do not forget you can use link relations from <a href="http://www.iana.org/assignments/link-relations/link-relations.xhtml">http://www.iana.org/assignments/link-relations/link-relations.xhtml</a></li>
	</ul>
</li>
<li>Attributes are clearly explained ( either in the profile - for hypermedia types - or in the resource documentation - for the CRUD approach -): <strong>1.0</strong></li>
<li>Examples are provided for each request: <strong>0.5</strong></li>
<li>Examples provided for each request do not contain errors: <strong>0.5</strong></li>
<li>Examples are provided for each response: <strong>0.75</strong></li>
<li>Examples provided for each response do not contain errors: <strong>1.0</strong></li>
<li>Examples includes error responses <strong>0.25</strong></li>
<li>Examples provided in error responses do not contain errors <strong>0.5</strong></li>
<li>Examples provide all possible/reasonable error responses for each method <strong>0.5</strong></li>
<li>Examples have correct headers: <strong>0.5</strong></li>
<li>Profiles are linked in each response (only for hypermedia APIs, CRUD implementation receive 0 points in this section): <strong>0.5</strong></li>
<li>Examples use correct status codes: <strong>1.25</strong></li>
<li>Design is coherent: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: <strong>Include here the link to the hypermedia API documentation </strong>


### Workout Log API Apiary

https://workoutlogapi.docs.apiary.io/#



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
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 8.0 points)</strong>
</summary>

<bloquote>
You can get a maximum of 8.0 points in this section:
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
	<li>Protocol semantics are clearly provided either by the response or by the profile (If you are using a CRUD API you won't get points in this section): <strong>1.5</strong></li>
</ul>

</bloquote>

</details>

---



:pencil2: *Write here your text*


Workout Log API meets the REST principles.

The API is designed with resource-oriented architecture (ROA). Every resource is addressable and every unit of data has its own unique address which is used to access it. For example, one of the unique addresses for a specific set (SetItem) is: /api/workouts/<workout_id>/sets/<exercise_name>/<order_in_workout>/, where the specific set is accessed through the specific workout in which it was done, the specific exercise for which it was done for, and which order number it was in the workout.

A client using the API will handle everything with the following HTTP requests: GET, POST, PUT and DELETE. All the data from the resources, including error messages, that the client gets is in Mason (hypermedia enabled JSON format). When the client sends data it's always done by providing the data in JSON format, the URL of the resource and the HTTP method. Thus, the API uses uniform interface.

The API is also stateless as no session information is retained by the API. You can make two or more requests in any order to an URL and it always returns the resource data just the same. The history of what the client has done before doesn't matter. Every request and response provides all the information required to complete the interaction.

The API is designed with hypermedia as the engine of application state (HATEOAS) and a client can discover all the available resources it needs through the links provided by the API. There are no isolated resources, as the state diagram above depicts.

Protocol semantics are clearly provided by the response or the profile. Each response includes the API's link-relations and the profile for the resource the client requested.


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|All|Ville Kylmämaa|30h| 


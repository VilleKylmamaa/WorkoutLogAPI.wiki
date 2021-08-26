# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. The application MUST provide a GUI for a user to control it. If you want to implement a machine-to-machine application please contact the assistants first.  If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

It is not mandatory to write code for test the application. Client testing would be considered extra work.</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
</ul>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 15 points)</strong>
</summary>

<bloquote>
You can get a maximum of 15 points after completing this section. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
You can get a maximum of 1.0 points in this section:
<ul>
	<li>The clients purpose is clearly described: <strong>0.5</strong></li>
	<li>Description of the API client not just a GUI: <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---

:pencil2: *Write here your text*


The purpose of the application is to run a workout log for strength and hypertrophy training in the gym. The goal is to be able to store workout data, that is, the exercises and sets done in the workouts. The user should be able to edit and delete the stored data.

Additionally, the user can store max data for an exercise, which the application will graph over time the purpose of following progress.

The application also includes a workout program utilizing the WeeklyProgramming resource. Whether it's just for view or fully integrated so that the application will calculate the following training sessions from it, will depend on the time commitment for this task as this course is focused on the API.



---

### Functional requirements

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.0 points)</strong>
</summary>

<bloquote>
You can get a maximum of 2.0 points in this section:
<ul>
	<li>Diagram below presents the different use cases and they are correctly explained:  <strong>1.25</strong></li>
	<li>Description + diagram shows clearly what functionality of the API the client uses:  <strong>0.75</strong></li>
</ul>
</bloquote>

</details>

---



### Use Case Diagram

![Use case diagram](https://raw.githubusercontent.com/VilleKylmamaa/WorkoutLogAPI/main/uploads/use-case-diagram.png)

Viewing completed workouts uses WorkoutCollection -> Workout -> ExercisesWithinWorkout -> Exercise -> SetsWithinWorkout

Adding a new workout uses add-workout in WorkoutCollection -> Workout -> add-exercise in ExercisesWithinWorkout -> Exercise -> add-set in SetsWithinWorkout

Adding max data uses ExerciseCollection -> Exercise -> add-max-data in MaxDataForExercise

Viewing max data graphs uses ExerciseCollection -> Exercise -> MaxDataForExercise

Viewing training program uses WeeklyProgrammingCollection

Any editing or deleting uses the singled out Item of the corresponding resource.


## Client design
### GUI layout

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools">http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 1.5 points in this section:
<ul>
	<li>Client layout present: <strong>0.5</strong></li>
	<li>UI is stetically pleasant: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

![GUI Layout](https://raw.githubusercontent.com/VilleKylmamaa/WorkoutLogAPI/main/uploads/gui-layout.png)

I chose dark mode. I don't want it all grey and gloomy though, I like some colors that stick out. The colors look poor on the wireframing tool I tried, MockFlow, and will look better on the actual client.


### Screen workflow

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
	You can get a maximum of 1.0 points in this section:
<ul>
	<li>Workflow diagram available. Navigation is coherent <strong>1.0</strong></li>
</ul>

</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

![Screen Workflow](https://raw.githubusercontent.com/VilleKylmamaa/WorkoutLogAPI/main/uploads/screenflow.png)



## Client implementation

---
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests.</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 9.5 points)</strong>
</summary>

<bloquote>
	In this section you can get a maximum of 9.5 points.
<ul>
	<li>Instructions to set up the client and run the tests are provided in the <a href="doc/README.md">README.md</a> file<strong>: 0.5</strong>
		<ul>
			<li>this means there should be no undocumented extra steps in running the code/tests!</li>
		</ul>
	</li>
	<li>The code has clear structure and naming for variables and methods<strong>: 1.0</strong></li>
	<li>You have clearly marked which parts of the code are your own work and which is borrowed code<strong>: 0.5</strong></li>
	<li>Client is usable and navigation is coherent (no broken links)<strong>: 1.0</strong></li>
	<li>Demonstrate through a presentation or screenshots that your client fulfills the minimum requirements<strong>: 1.0</strong></li>
	<li>Client works as expected<strong>: 2.0</strong>
		<ul>
			<li>We do not find errors while using the application</li>
		</ul>
	</li>
	<li>The client uses a different API in addition to using your own API (i.e. finds additional information from somewhere else)<strong>: 1.5</strong>
		<ul>
			<li>For full points the client should utilize at least two different methods from the uniform interfaces OR utilize at least 4 differents API calls.</li>
			<li>For full points the functionality provided by the external API should be integrated in the client functionality and not as an incosistent addition.</li>
		</ul>
	</li>
	<li>The client is a true hypermedia client (if you are not using an hypermedia API you won't get these points): <strong> 2.0</strong>
		<ul>
			<li>this means that the client uses the hypermedia links to find URLs, uses forms from the hypermedia to form its requests, follows correctly link relations, workflow is mainly in the server, not the client... etc. If any of these aspects are not considered cannot get full points in this section.</li>
			<li>The ideal client is resistant to changes in the API because it only relies on information it gets from the API in runtime</li>
		</ul>
	</li>
</ul>
</bloquote>

</details>

---

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*


Start.

![Client screencap 1](https://raw.githubusercontent.com/VilleKylmamaa/WorkoutLogAPI/main/uploads/client-screencaps/client-screencap-1.png)

Add a new workout. GET and POST minimum requirement satisfied.

![Client screencap 2](https://raw.githubusercontent.com/VilleKylmamaa/WorkoutLogAPI/main/uploads/client-screencaps/client-screencap-2.png)

Add two exercises and a bunch of sets for a bunch more GETs and POSTs.

![Client screencap 3](https://raw.githubusercontent.com/VilleKylmamaa/WorkoutLogAPI/main/uploads/client-screencaps/client-screencap-3.png)

Go to edit the workout information.

![Client screencap 4](https://raw.githubusercontent.com/VilleKylmamaa/WorkoutLogAPI/main/uploads/client-screencaps/client-screencap-4.png)

Click edit. PUT minimum requirement satisfied.

![Client screencap 5](https://raw.githubusercontent.com/VilleKylmamaa/WorkoutLogAPI/main/uploads/client-screencaps/client-screencap-5.png)

Go back to home screen. I hit F5 to get there out of habit; it loaded all the static files again.

![Client screencap 6](https://raw.githubusercontent.com/VilleKylmamaa/WorkoutLogAPI/main/uploads/client-screencaps/client-screencap-6.png)

Deleted two workouts. DELETE minimum requirement satisfied.

![Client screencap 7](https://raw.githubusercontent.com/VilleKylmamaa/WorkoutLogAPI/main/uploads/client-screencaps/client-screencap-7.png)

---

Another API the client uses is canvasJS: [https://canvasjs.com/jquery-charts/](https://canvasjs.com/jquery-charts/). The API is used to program the max data graphs. The graphs have a small "CanvasJS Trial" on the bottom right because I'm not paying for the licence. Usage of the API doesn't happen with HTTP methods. The script is imported in the HTML and then programmed in the workoutlog.js file following the API documentation like so:

```javascript
function renderGraph(body) {
    let max_data = [];
    body.items.forEach(function (item) {
        max_data.push({ x: new Date(item.date), y: item.estimated_max });
    });
    
    var options = {
        animationEnabled: true,
        theme: "dark1",
        title:{
            text: "Estimated Max"
        },
        axisX:{
            valueFormatString: "YYYY MMM",
            lineColor: "#0ecae3",
        },
        axisY: {
            title: "Weight",
            suffix: " kg",
            titleFontColor: "#51CDA0",
            lineColor: "#0ecae3",
            gridColor: "grey"
        },
        toolTip:{
            shared:true
        },  
        legend:{
            cursor:"pointer",
            verticalAlign: "bottom",
            horizontalAlign: "left",
            dockInsidePlotArea: true
        },
        data: [{
            type: "line",
            showInLegend: true,
            name: "Estimated Max",
            markerType: "square",
            xValueFormatString: "YYYY-MMM-DD",
            color: "white",
            lineColor: "#51CDA0",
            yValueFormatString: "#,##0 kg",
            dataPoints: max_data
        }]
    };
    $("#chartContainer").CanvasJSChart(options);
}
```



## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|All|Ville Kylmämaa|35h| 

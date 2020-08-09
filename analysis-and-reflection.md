# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
In this section we are going to evaluate also the project management


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 4.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 4.5 points after completing the Analysis and Reflection section.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Future work is provided and carefully thought out: <strong>1.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2:

There are several ways to further improve the functionality of the API and client, for example:

<ul>
	<li> The API and database structure could probably be simplified, made more efficient, and more adaptable for future additions. As it is now it seems a bit messy. </li>
	<li> Right now the API is missing the training planning functionality, that was initially planned but was dropped due to the amount of work.
			 Implementing this additional feature would increase the usability of the API considerably, especially with full calendar type feature. </li>
	<li> Extend the API for potential use by a climbing gym for route inventory and tracking what customers have been climbing. </li>
	<li> Implement a functional and secure method for login and passwords. Now there are none. </li>
	<li> Statistics functionalities to follow progress on grades for example. </li>
	<li> GUI tailored for mobile device use would suit the needs of users more than current implementation, so that routes could be added immediately after climb. </li>
</ul>



## Lessons learnt

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of what was learned while working on the project <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: This course was my first contact with web programming, and it provided to be extremely useful for learning the basic principles and methods.
The emphasis on documentation was also very useful, as that is a part that is not usually focused on that much on other courses, or in my previous coding
tasks. REST(ful) etc. concepts were also completely new to me, and while they still feel a bit abstract I can definitely understand better how much of web services work.



## Comments about the project

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of the easiest/most difficults parts of the projects <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: Since the material and scope of the course is so broad, it was a bit difficult to start planning and working on the project immediately after the first exercises as suggested by the course timetable. I was a bit worried about the project scope right from the start, which made me drop the training planning functionality immediately on the DB design phase. Now afterwards I feel like the path of several meetings with course staff would have probably helped with this aspect, instead of the single final deadline I chose. If I would have been working full time during the summer, I'd easily see the project completion being postponed significantly just due to amount of time it takes to understand the material, exercises, and implement the learned topics on the project.

The actual coding implementation of the DB and API were the most straightforward parts of the project work, especially after the planning and design phases when following the project structure. The documentation aspect of the project using the external tool (apiary) was useful and made implementing the API perhaps more straightforward, but it was rather difficult to understand the scope of what the documentation should cover, and I am still a bit unsure of what actually should be included in it. I've not previously touched JavaScript either, and programming the client with it resulted in much head scratching. This is why I followed much of the example client of exercise 4 in my client implementation.


## Comments about the course

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Useful course feedback - what we should change, what we should keep: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

:pencil2:

<ul>
<li> Some of the exercise descriptions were rather cryptic for me, even after going through the material several times. This might be because I do not have any previous experience on web 	programming, or much on APIs on general. In the end to solve quite a few of the problems I had to find out what is actually asked by slamming code against Lovelace checks, and figuring out the error messages. This would probably be a non-issue in the normal schedule of the course with the exercise sessions. </li>
<li> After the above comment, I must say that the programming exercises are absolutely necessary for any understanding of what should be done in the project work, and they work well in that aspect. Lovelace is also great for programming exercises as proven by other courses. :) </li>
<li> Why are there different example APIs joggled around in the exercises and material? I found that it makes following and connecting the different sections rather difficult, and having a single full API that is being built consistently through the exercises would make a big difference on how easy the material is to follow. Now after the course I am quite certain that having, for example, the musicmeta API as example and exercise source would provide complex and deep enough material. </li>
<li> The client implementation: are especially the "GUI layout" and "Screen workflow" sections really necessary in a project course where not a single word was talked about such topics? Furthermore, why is one of the evaluation criteria for the client that it uses also another external API while this was not mentioned anywhere else? Maybe rethink the client implementation section a bit more. I would emphasize on actually showing that the API functions as intended. </li>
<li> The full sensorhub example API git was extremely useful when doing especially the later stages of the project, as it gives concrete examples on the folder structure, various setup files, and much more. </li>
<li> After completing the project alone, I would suggest more emphasis on making the project in a group even for students who are not in Oulu. The recent strange times have proven that there are tools for this, and working in a group would certainly make the amount of work more manageable. However, there should be better forum for  forming the groups, for which I have no concrete suggestions as it is always the most difficult part. </li>
</ul>



## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Writing this page|3h|Jarkko Laine|

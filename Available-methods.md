# Main
## getDegreeProgramme
Creates a new DegreeProgramme object.

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| lessonsUrl | String | Yes | | Link to the class schedule page on the course website (ex. https://corsi.unibo.it/laurea/IngegneriaInformatica/orario-lezioni) |
| curriculum | String | Optional | "" | Curriculum code, if the course of study has multiple curricula. <br>N.B.: Not curriculum name |

If the past information does not allow lessons from the course site, an exception will be thrown.

Examples:
- Course without different curricula
	```js
	const dp = UniBoLessons.getDegreeProgramme("https://corsi.unibo.it/laurea/IngegneriaInformatica/orario-lezioni");
	```
- Course with different curricula
	```js
	const dp = UniBoLessons.getDegreeProgramme("https://corsi.unibo.it/laurea/IngegneriaAutomazione/orario-lezioni", "C50-000");
	```
	or
	```js
	const dp = UniBoLessons.getDegreeProgramme("https://corsi.unibo.it/laurea/IngegneriaAutomazione/orario-lezioni?anno=1&curricula=C50-000");
	```
	In this second case, the "anno" information is ignored
> **Don't know how to find to the curriculum code?**
Open the class schedule page on the course website, copy the link and pass it as a subject...it will contain the code and the library will automatically find it

# DegreeProgramme
## getCourse
Creates a new Course object

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| name | String | Yes | | Name of the course (es. "Analisi matematica T-1") |
| year | int | Yes | | Year of the course (es. 1)
| modules | String[] | Optional | ["*"] | 	Array of the modules of the course (es. ["Modulo 1", "L-Z"]) or ["*"] for all modules
> <code>name</code> is compared with the beginning of the course name on the course site<br>
It is compared with the beginning of the course name on the course site.<br>
Ex. For *FONDAMENTALI DI INFORMATICA T-1 / (A-K) / (1) MODULO 1* simply pass *FONDAMENTALI DI INFORMATICA T-1*
## createAllLessonsOfYear
Insert all lessons of the passed year into the passed calendar, or update it, and send a report to the passed mail<br>
(Each module will be treated as a different course, so each module will send a separate report)

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| year | int | Yes | | Year of the course (es. 1) |
| calendar | Calendar | Yes | | Calendar object where to insert the lessons |
| mail | String | Yes | | Mail where to send the report |
## setSkipLessons
Set the expression to skip lessons for all courses

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| expression | Function | Yes | | Function that takes a lesson and returns true if the lesson has to be skipped |

The function will be passed the json representation of the lesson as a single parameter. To find out the structure of the json you can use the *getJsonLessonsWeb* method of a course to get an array with all the lessons of the course.
## deleteAllFutureLessonsOfYear
Delete all future lessons of the year from the passed calendar

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| year | int | Yes | | Year of the course (es. 1) |
| calendar | Calendar | Yes | | Calendar object where to delete the lessons
# Course
## createLessons
Insert lessons into the passed calendar, or update it, and send a report to the passed mail

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| calendar | Calendar | Yes | | Calendar object where to insert the lessons |
| mail | String | Yes | | Mail where to send the report |

If no lessons are found on the course site, a console information is printed but program execution continues.<br>
In eleminating lessons not on the course site, those whose description begins with "Aggiunta manualmente" are ignored. You can then use this wording to manually enter any additional lessons
## setCustomTeamsLink
Set custom teams link for the course

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| link | String | Yes | | Teams link |
## setSkipLessons
Set the expression to skip lessons

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| expression | Function | Yes | | Function that takes a lesson and returns true if the lesson has to be skipped

The function will be passed the json representation of the lesson as a single parameter. To find out the structure of the json you can use the *getJsonLessonsWeb* method to get an array with all the lessons of the course.
## deleteAllFutureLessons
Delete all future lessons of the course from the passed calendar

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| calendar | Calendar | Yes | | Calendar object where to delete the lessons
## getJsonLessonsWeb
Return a JSON array of all future lessons from the course website (intended for utility purposes).

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| log | Boolean | Optional | True | Enable logging (ex. no lessons found)
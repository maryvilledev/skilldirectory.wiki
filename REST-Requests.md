# Interacting With SkillDirectory
SkillDirectory interacts with clients via a REST API. This means that in order
to change information in the SkillDirectory database, you must send HTTP requests
to the server [running SkillDirectory](https://github.com/maryvilledev/skilldirectory/wiki/Getting-Started#running-skilldirectory-locally). This can be done in a number of ways. If
you want to, you can do this via a browser or [terminal](https://curl.haxx.se/),
but I do not recommend it, as it might be rather slow and akward.

We use [Postman](https://www.getpostman.com/), which is a great tool for testing
REST APIs. To get started, visit that link and install the Postman app. Then:


# Download the Set of SkillDirectory Requests 
The `/resources` directory of the project contains a JSON file with sample
requests for all the currently supported endpoints (please make sure to update
this file if you add/change the API). Download [`SkillDirectory Requests.postman_collection.json`](https://github.com/maryvilledev/skilldirectory/blob/master/resources/SkillDirectory%20Requests.postman_collection.json)
and import it into Postman (click the "Import" button in the upper left).

# Sending the Requests
Once you've downloaded the requests and imported them into Postman, you'll see
a list of requests in the "SkillDirectory Requests" Collection in Postman, on 
the lefthand side of the screen.

## GET Requests
GET Requests will query the database for existing records, and return them to
you in JSON format. These requests come in two flavors: bulk and single. For
example, I can do a bulk query for all the skills that currently exist in the 
database using the request titled "Get All Skills". After opening the request 
and clicking the blue "Send" button, If the database contains three skills, I 
would get a response containing a body like this: 
```json
[
  {
    "id": "89999e20-d293-11e6-a266-6c4008bcfa84",
    "name": "Cassandra",
    "skill_type": "database"
  },
  {
    "id": "bf6da0c3-d1ea-11e6-aae1-6c4008bcfa84",
    "name": "Java",
    "skill_type": "database"
  },
  {
    "id": "6cd4cae8-d293-11e6-a265-6c4008bcfa84",
    "name": "Python",
    "skill_type": "scripted"
  }
]
```
I can also perform a GET request for a specific, individual skill. For this, I
would use the request titled "Get A Skill", and replace the "[ID]" in the URL
with an existing skill's ID. For example, if I change the URL for the "Get A
Skill" request from `http://localhost:8080/skills/[ID]` to `http://localhost:8080/skills/89999e20-d293-11e6-a266-6c4008bcfa84`,
then I would get a response with this body:
```json
{
  "id": "89999e20-d293-11e6-a266-6c4008bcfa84",
  "name": "Cassandra",
  "skill_type": "database",
  "Links": []
}
```
Notice that there is a fourth field in this response: `Links`. It is not 
uncommon for single GET requests to contain more information than a single
entry in a bulk request's response. 

It's worth mentioning that you can also perform GET requests right from your
browser! After all, that's what happens whenever you load a webpage. Try it!
Make sure SkillDirectory is [running locally](https://github.com/maryvilledev/skilldirectory/wiki/Getting-Started#running-skilldirectory-locally) and contains a few skill records.
Then, open your browser and enter this in the address bar:
```
http://localhost:8080/skills/
```
You'll get back the JSON of the existing skill records. This isn't the most
practical method for testing REST APIs, but it sure is cool!

## POST Requests
POST Requests add new records to the database. They will return a blank 
reponse if the request is successfully handled by the server. Currently, these
requests only come in one flavor: single. I cannot create multiple new records
in the database with a single POST request.

I can perform a POST request to create a new skill in the database using the 
request titled "New Skill - Basic" (You'll notice that there is also a request
titled "New Skill - Advaned". This request allows you to specify additional 
fields in the skill record. I will not cover that here, but please feel free
to play around with it!). If you open this request, and click the "Body" tab,
then you will see this:
```json
{
  "name": "Java",
  "skill_type": "database"
}
```
You can change the value of the `name` field to whatever you like. However, you
can currenctly only choose between four values for the `skill_type`: `scripted`,
`compiled`, `orchestration`, or `database`. It is quite likely that more 
categories will be added in the future. These are just the ones currently 
supported.

Notice that there is no `id` field. This is because the server will generate
a new UUID (Universally Unique IDentifier) for each new record stored in the
database. You _can_ specify an `id` if you want, but it will be ignored by the
server.

Go ahead and change the values of the `name` and `skill_type` fields to whatever
you want, and then click the blue "Send" button. If you then perform a bulk GET
request (see previous section), you will see that a new skill has been added!

## PUT Requests
PUT Requests are similar to POST requests. Each of these request types changes
the data in the database. However, while a POST request causes new records to be
added, a PUT request changes the content stored in an existing record. Not all
SkillDirectory endpoints yet support PUT requests. To perform one, you would
simply open the request, specify the fields you wish to update and the values
you wish to store in them, and put the ID of the record you wish to change at
the end of the URL.

## DELETE Requests
DELETE Requests do exactly what it sounds like: they delete records. To perform
a DELETE request, simply open the request in Postman, add the ID of the record
you wish to delete to the end of the endpoint URL, and click the blue "Send"
button. This will cause the record to be deleted in the database.

Note that sometimes a DELETE request will not only delete the specific record
you requested, but possibly others that reference it as well. This behaviour
varies depending on the specific data you are deleting, and isn't yet fully
implemented in SkillDirectory. See this article on [referential integrity](http://www.programmerinterview.com/index.php/database-sql/what-is-referential-integrity/)
for more information.

# Creating Your Own Requests
I've already explained how to use requests that have been imported into Postman,
but it is worth explaining how to create new ones from scratch:

## Creating and Performing a POST Request:
We can add new skills by sending POST requests to the server [running locally](https://github.com/maryvilledev/skilldirectory/wiki/Getting-Started#running-skilldirectory-locally).
  1. **Open** a new tab
  2. **Select** "POST" from the dropdown
  3. **Enter** the following URL: `http://localhost:8080/skills`
  4. **Click** the "Body" tab
  5. **Select** the "raw" option
  6. **Select** the "JSON (application/json)" option from the orange dropdown 
     (default is "Text")
  7. **Enter** the following into the text field: 
     `{ "name":"Java","skill_type":"database"}`
  8. **Click** the blue "Send" button
After sending the POST request, you will see console output from the terminal 
running the SkillDirectory project. In this case, the output would simply be:
```
2016/12/07 15:15:19 Handling Skills Request: POST
2016/12/07 15:15:19 New skill saved
```
Of course, the date and time will vary.

### Creating and Performing a GET Request
We can also perform queries, to obtain a list of skills that have been entered 
into the database:
  1. **Open** a new Postman tab
  2. **Select** "GET" from the dropdown
  3. **Enter** the following URL: http://localhost:8080/skills/
  4. **Click** the blue "Send" button
After sending the GET request, you will see the following console output:
```
2016/12/07 15:18:56 Handling Skills Request: GET
```
You will also see the following content in the "Body" tab of your GET Request in 
Postman:
```json
[{
  "id":"bbc23f7e-bcc2-11e6-9f43-6c4008bcfa84",
  "name":"Java",
  "skill_type":"database"
}]
```
Note that the specific ID will vary. Also note that this is the result of 
performing a GET request on a server that has only received a single POST 
request for a skill. If multiple POST requests for skillshave been made, you 
will see another entry for each additional skill. For example, if you had 
performed 3 POST requests (and thus entered 3 skills total), you might see:
```json
[
 {
  "id":"59317629-bcc3-11e6-9f43-6c4008bcfa84",
  "name":"C++",
  "skill_type":"compiled"
 },
 {
  "id":"62b79945-bcc3-11e6-9f43-6c4008bcfa84",
  "name":"Golang",
  "skill_type":"compiled"
 },
 {
  "id":"bbc23f7e-bcc2-11e6-9f43-6c4008bcfa84",
  "name":"Java",
  "skill_type":"compiled"
 }
]
```
If you perform a GET request on a SkillDirectory project that has not received 
any POST requests, then you will only see a pair of square brackets:
```json 
[]
```

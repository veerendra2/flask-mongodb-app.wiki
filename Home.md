## Design
### Backend
As we can see, we want to develop application that stores JSON data. We definitely can’t store data in files which we all knew "File System Storage" lacks `ACID` properties especially when we are serving data to multiple user. So, the best way to store data is storing it in DBMS. 

That brings up another question, what kind of database should solve our problem. If we look at our goal again, we want to store a JSON (configuration) which the size of JSON document is unknown or don’t want to put constraint on users to send only certain number of keys values pairs. But, if we choose to use traditional RDBMS programs, we have to define schema/table in DB. So, clearly we don’t want use SQL DBMS software like MySQL, Progress (NOTE: Recent versions of these software can supports NoSQL). One another problem or extra work in coding is we have to code to get keys-values and write SQL to inject in tables.

By observing above problems, "NoSQL" got my attention which covers all drawbacks of RDBMS. I chose, ["MongoDB"](https://www.mongodb.com/) as a backend to our application to store JSON. MongoDB is popular NoSQL DBMS, supports JSON document storage, define constraints on data, support indexing and "schema less", etc.

### Frontend
An API that stores/fetches data from/in DB. I chose Flask to implement API. Flask is a Python framework designed to easy to use and light weight. 
After reviewing pro and cons of difference technologies to design backend and frontend, I chose below technologies/DB/framework with respective to their roles.

```
+------------+         +------------+
|            |         |            |
|            |         |            |
| MongoDB    +---------+  HTTP API  <----------+
|            |         |            |
|            |         |            |
+------------+         +------------+

```
## Implementation
The API was implemented in Python 2.7 flask framework which communicates to MongoDB to store/fetch data accordingly with help of official python module from MongoDB “pymongo”. 

The API has capability of identify HTTP methods and performs actions according to it. The API validates the user input and sends response back to user as HTTP status code and text message. If the user’s input is valid, the API store JSON document in DB (or fetch data from DB). 

In order to avoid malicious requests for “Query” endpoint which API might struck if user pass malicious urls, the application does regular expression on input query string and expected query string.

## Deployment
Our goal is to deploy application on Kubernetes cluster. Before that, we should do some tweaking to our application. As flask docs says "Flask’s built-in server is not suitable for production as it doesn’t scale well". So, we should deploy flask application to WSGI server. We will use fully reliable HTTP server Apache to serve our application to end user with help of “mod_wsgi” which is an Apache module that implements a WSGI compliant interface for hosting Python based web applications on top of the Apache web server.

```
+-----------------------------+
|          +---------------+  |
|          |               |  |
|          |               |  |
|  +-------+--+  Apache    <-------------+
|  | mod_wsgi |            |  |
|  +--+-------+            |  |
|     |    +---------------+  |
|     |                       |
|  +--v------------+          |
|  |   HTTP API    |          |
|  |   Flask App   |          |
|  +---------------+          |
+-----------------------------+

```
### Building Docker images
Before deploying our application on kubernetes, we need to build docker images and push docker image to hosting repository. Since we already identified frontend and backend, we can build a  docker image for frontend contains Apache webserver + flask application (HTTP API) and another for mongoDB. We will use quay.io to store our docker images (private repo). 
 
### Deployment on Kubernetes
Once docker image push to registry is complete. We can deploy application on K8s by using deployment manifest files that I provided along with this doc.
1.	Since we are going to deploy on “minikube” which is only for development. We are not using PV, PVC for MongoDB (PV and PVC are highly recommended in production). I have defined “EmptyDir” config which persistence of data is lifetime of pod.
2.	As we can see in manifest files, we are mounting/injecting configuration via “secrets”/environmental variables. 


# Accessing the Backend API

## Introduction
This documentation is specifically designed for our team's developers. It provides detailed instructions and code snippets required to access and interact with the backend API. The guide covers setting up the development environment, authentication processes, and provides examples of making API calls. This resource aims to equip our developers with the knowledge needed to efficiently work with our backend services.

## Register API

### Function to Register Users
Below is an example function that can be integrated into your React components or services to register a new user:

```javascript
const response = await axios.post("http://localhost:3002//auth/register", {
            firstname: firstName,
            lastname: lastName,
            username: userName,
            password: password,
            email: email
        })
        .then(r=>{
           // Add code that happens next
            })
            .catch(err=>{//console.log(err)})
```
## Login API

### Function to Login Users
Below is an example function that can be integrated into your React components or services to login a new user:
```javascript
   const response = await axios.post("http://localhost:3002/auth/login", {
      username: username,
      password: password
    }).then(r=> {//add code that happens after login (r.data will get response)}).catch(err=>{console.log(err)})
```
this function returns a user object from the database in the following format
```json
{
  "token": "jwt_token_here",
  "user": {
    "_id": "user_id_here",
    "username": "user_username_here",
    "email": "user_email_here",
    "firstname": "user_firstname_here",
    "lastname": "user_lastname_here"
  }
}
```
r.data.user and r.data.token need to be accessed to get the respective values in the then() statement

## Update user preferences api
Below is an example function that can be integrated into your React components or services to update a user:
```javascript
   const response = await axios.post("http://localhost:3002/user/update-preferred-tasks", {
      username: username,
      preferredTasks: preferredTasks
    }).then(r=> {//add code that happens after update (r.data will get response)}).catch(err=>{console.log(err)})
```
## put user/update-task-frequency 
```javascript
 const response = await axios.put('http://localhost:3002/user/update-task-frequency', {
        username: username,
        taskFrequency: 3000 //this is a integer in mili seconds,
      });
```
## put user/update-work-preferences
```javascript
 const response = await axios.put('http://localhost:3002/user/update-work-preferences', {
        username: username,
        workPreferences: "I work on software development" //this is a string describing what work the user does
      });
```

## put user/update-reading-preferences
```javascript
 const response = await axios.put('http://localhost:3002/user/update-reading-preferences', {
        username: username,
        readingPreferences: "I want to read on software development" //this is a string describing what kind of books wants
      });
```

## put user/update-all-preferences This lets you update all at once
```javascript
 const response = await axios.put('http://localhost:3002/user/update-all-preferences', {
        username: username,
        preferredTasks, //dict {work: true, reading: false ......}
         taskFrequency, // int time in ms
        workPreferences, //string explaining work
       readingPreferences //string describing book interests
      });
```
## API Endpoints
### Update Frozen Browsing Status

- **Endpoint:** `user/update-frozen-browsing`
- **Method:** `PUT`
- **Description:** Update a user's frozen browsing status including when it was last frozen and until when it will be frozen.
- **Request:**

```javascript
axios.put('http://localhost:3002/user/update-frozen-browsing', {
  username: 'username',
  frozenBrowsing: true, // Boolean indicating if browsing is frozen
  lastFrozen: Date object of previous freezing, // ISO date string of last time browsing was frozen
  frozenUntil: new Date().getTime() + frozen duration, // ISO date string indicating until when browsing will be frozen
});
```

### Create a New Task

- **Endpoint:** ` task/create`
- **Method:** `POST`
- **Description:** Create a new task for a user.
- **Request:**

```javascript
axios.post('http://localhost:3002/task/create', {
  username: 'username',
  taskType: 'Reading, exercise....',
  date: new Date(),
  startTime: new Date().getTime(),
  endTime: new Date().getTime + task duration 
  duration: 60,
  points: 10,
});
```

### Update an Existing Task

- **Endpoint:** `/task/update`
- **Method:** `PUT`
- **Description:** Update details of an existing task.
- **Request:**

```javascript
axios.put('http://localhost:3002/task/update', {
  id: 'taskId',
  username: 'username',
  taskType: 'Reading, exercise....',
  date: new Date(),
  startTime: new Date().getTime(),
  endTime: new Date().getTime + task duration 
  duration: 60,
  points: 20,
});
```

### Retrieve All Tasks

- **Endpoint:** `task/get-all`
- **Method:** `GET`
- **Description:** Fetch all tasks from the database.
- **Request:**

```javascript
axios.get('http://localhost:3002/task/get-all');
```

### Retrieve a Task by ID

- **Endpoint:** `/task/get-by-id`
- **Method:** `GET`
- **Description:** Fetch a specific task by its ID.
- **Request:**

```javascript
axios.get('http://localhost:3002/task/get-by-id', {
  params: { id: 'taskId' },
});
```

### Retrieve Tasks by Type

- **Endpoint:** `/task/get-by-type`
- **Method:** `GET`
- **Description:** Fetch tasks filtered by their type.
- **Request:**

```javascript
axios.get('http://localhost:3002/task/get-by-type', {
  params: { taskType: 'taskType' },
});
```

### Retrieve Tasks by Username

- **Endpoint:** `/task/get-by-username`
- **Method:** `GET`
- **Description:** Fetch tasks associated with a specific username.
- **Request:**

```javascript
axios.get('http://localhost:3002/task/get-by-username', {
  params: { username: 'username' },
});
```
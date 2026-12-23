
# **Multer in Node.js — Foundation First**

Learning Path · Beginner to Advanced

**Course philosophy:** Understand the problem first, understand the underlying technology second, and learn the solution (Multer) third.

# **Part 1 — Build Your Foundation**

## **Chapter 1: Understanding HTTP Requests**

Before learning Multer, you must understand how a frontend communicates with a backend.

Imagine you have a website where users can register.

The frontend sends information:

```
{
  "username": "ali",
  "email": "ali@example.com",
  "password": "123456"
}
```

The backend receives this information and processes it.

This communication happens through HTTP requests.

### **What is an HTTP request?**

An HTTP request is a message sent by a client to a server asking it to perform some operation or return some resource.

For example:

```
Client (Browser)
       |
       | HTTP Request
       |
       v
Server (Node.js / Express)
       |
       | HTTP Response
       |
       v
Client (Browser)
```

### **Anatomy of an HTTP request**

An HTTP request has several important parts:

1. HTTP method
2. URL
3. Headers
4. Body

Example:

```
POST /api/users HTTP/1.1
Host: localhost:3000
Content-Type: application/json

{
  "username": "ali",
  "email": "ali@example.com"
}
```

Let's understand each part.

| Component    | Purpose                   |
| ------------ | ------------------------- |
| POST         | HTTP method               |
| `/api/users` | Endpoint                  |
| Host         | Server address            |
| Content-Type | Describes the body format |
| Body         | Actual data being sent    |

### **Common HTTP methods**

| Method | Purpose                     |
| ------ | --------------------------- |
| GET    | Retrieve information        |
| POST   | Submit information          |
| PUT    | Replace a resource          |
| PATCH  | Partially update a resource |
| DELETE | Delete a resource           |

**Important:** File uploads commonly use POST, but the HTTP method itself doesn't determine whether a request contains a file.

## **Chapter 2: Understanding Request Headers**

Headers provide additional information about an HTTP request.

For example:

```
POST /api/upload HTTP/1.1
Content-Type: application/json
Authorization: Bearer token123
Accept: application/json
```

Let's understand three important headers.

### **Content-Type**

Tells the server what format the request body uses.

Examples:

```
Content-Type: application/json
```

```
Content-Type: application/x-www-form-urlencoded
```

```
Content-Type: multipart/form-data; boundary=----ExampleBoundary
```

This is particularly important for Multer.

### **Authorization**

Used to send authentication credentials.

```
Authorization: Bearer YOUR_TOKEN
```

### **Accept**

Tells the server which response formats the client can accept.

```
Accept: application/json
```

**Remember:** `Content-Type` describes what you're sending. `Accept` describes what response format you can accept.

## **Chapter 3: Understanding HTTP Request Bodies**

Now let's understand the request body.

The request body is where the client sends data to the server.

Different applications send data in different formats.

The most important formats to understand are:

1. JSON
2. URL-encoded
3. Multipart form data
4. Plain text

### **3.1 JSON**

JSON is commonly used when communicating with REST APIs.

Frontend:

```
fetch("/api/users", {
  method: "POST",

  headers: {
    "Content-Type": "application/json",
  },

  body: JSON.stringify({
    username: "ali",
    email: "ali@example.com",
  }),
});
```

Express:

```
app.use(express.json());

app.post("/api/users", (req, res) => {
  console.log(req.body);

  res.json({
    received: req.body,
  });
});
```

Output:

```
{
  username: "ali",
  email: "ali@example.com"
}
```

### **3.2 URL-encoded data**

This format is commonly associated with traditional HTML forms.

Example:

```
username=ali&email=ali%40example.com
```

Express middleware:

```
app.use(express.urlencoded({
  extended: true,
}));
```

### **3.3 Multipart form data**

This is where things become interesting.

Imagine a registration form containing:

- Username
- Email
- Profile picture

JSON can represent the text information, but browser file uploads use a different request format.

That's why browsers commonly use:

```
Content-Type: multipart/form-data
```

It allows a request body to contain multiple separate parts, including text fields and file data.

We'll explore this in detail in the next chapters.

## **Chapter 4: Understanding the Difference Between JSON and FormData**

Let's compare two frontend approaches.

### **Sending JSON**

```
const user = {
  username: "ali",
  email: "ali@example.com",
};

fetch("/api/users", {
  method: "POST",

  headers: {
    "Content-Type": "application/json",
  },

  body: JSON.stringify(user),
});
```

### **Sending FormData**

```
const formData = new FormData();

formData.append("username", "ali");
formData.append("email", "ali@example.com");

fetch("/api/users", {
  method: "POST",
  body: formData,
});
```

Notice the difference:

| JSON                                             | FormData                                                 |
| ------------------------------------------------ | -------------------------------------------------------- |
| Uses JSON encoding                               | Uses multipart encoding when sent as multipart form data |
| Usually sends structured text                    | Can send text and files                                  |
| Uses `express.json()` in Express                 | Uses multipart parsing middleware                        |
| Doesn't directly represent a browser file upload | Supports browser file uploads                            |

**Important concept:** FormData is a browser API for constructing form data. When sent through `fetch`, the browser generates the multipart request and its boundary.

# **Part 2 — Understanding File Uploads**

## **Chapter 5: What Actually Happens When a File Is Uploaded?**

Let's say a user selects:

```
profile.png
```

The browser needs to send the file's actual bytes to the server.

A file is fundamentally a collection of bytes.

For example:

```
profile.png

89 50 4E 47 0D 0A 1A 0A ...
```

These bytes represent the contents of the file.

The browser sends these bytes as part of an HTTP request.

The backend receives the incoming data and needs to:

1. Read the incoming request.
2. Identify the file parts.
3. Extract file information.
4. Process the file.
5. Store it somewhere.

This is the fundamental file-upload problem.

## **Chapter 6: What is multipart/form-data?**

The word multipart means that a request body contains multiple separate parts.

Imagine this form:

```
<form
  method="POST"
  enctype="multipart/form-data"
>
  <input name="username" />

  <input
    type="file"
    name="avatar"
  />

  <button type="submit">
    Submit
  </button>
</form>
```

The browser sends something conceptually similar to this:

```
POST /upload HTTP/1.1

Content-Type: multipart/form-data; boundary=----ABC123

------ABC123
Content-Disposition: form-data; name="username"

ali

------ABC123
Content-Disposition: form-data; name="avatar"; filename="profile.png"
Content-Type: image/png

[Actual binary file data]

------ABC123--
```

Notice that the request contains:

- A text field called `username`.
- A file field called `avatar`.
- The actual binary file content.

### **What is a boundary?**

A boundary is a separator used to distinguish individual parts inside a multipart request.

For example:

```
------ABC123
```

The browser generates a boundary and includes it in the Content-Type header.

The multipart parser uses it to identify where one part ends and another begins.

### **Why is this important?**

Because Multer needs to understand this multipart structure to extract the files and fields.

## **Chapter 7: How Does Express Handle Request Bodies?**

Now let's move to Node.js and Express.

Consider:

```
const express = require("express");

const app = express();

app.use(express.json());

app.use(express.urlencoded({
  extended: true,
}));
```

What do these middleware functions do?

| Middleware             | Responsibility                    |
| ---------------------- | --------------------------------- |
| `express.json()`       | Parses JSON request bodies        |
| `express.urlencoded()` | Parses URL-encoded request bodies |

But what about:

```
Content-Type: multipart/form-data
```

Express doesn't provide a built-in multipart file parser.

This means we need specialized middleware.

Examples:

- Multer
- Formidable
- Other multipart parsing libraries

For Express applications, Multer is a popular option.

# **Part 3 — Now Introduce Multer**

## **Chapter 8: What is Multer?**

Multer is middleware for Express that processes multipart/form-data requests.

It helps extract:

- Text fields.
- Uploaded files.
- File metadata.

It also provides storage configuration.

### **Without Multer**

```
app.post("/upload", (req, res) => {
  console.log(req.body);

  // Express doesn't automatically provide
  // a parsed uploaded file here.
});
```

### **With Multer**

```
const multer = require("multer");

const upload = multer({
  dest: "uploads/",
});

app.post(
  "/upload",
  upload.single("avatar"),
  (req, res) => {
    console.log(req.body);
    console.log(req.file);

    res.send("Upload successful");
  }
);
```

Multer processes the incoming multipart request before your route handler executes.

## **Chapter 9: Understanding Middleware Execution Order**

This is an important Express concept.

Consider:

```
app.post(
  "/upload",

  upload.single("avatar"),

  (req, res) => {
    console.log(req.file);

    res.send("Success");
  }
);
```

Execution order:

```
Incoming HTTP Request
         |
         v
    Express Router
         |
         v
  Multer Middleware
         |
         v
  Parse multipart data
         |
         v
  Store uploaded file
         |
         v
  Populate req.file
         |
         v
  Controller executes
         |
         v
  HTTP Response
```

Your controller gets access to the parsed upload because Multer runs first.

# **Part 4 — Learning Roadmap**

After understanding the foundation, follow this order:

| Stage | Topic                   | Learning objective                     |
| ----- | ----------------------- | -------------------------------------- |
| 1     | HTTP requests           | Understand client-server communication |
| 2     | Request headers         | Understand Content-Type                |
| 3     | Request bodies          | Understand JSON and form encoding      |
| 4     | FormData                | Understand browser file submission     |
| 5     | Multipart encoding      | Understand boundaries and file parts   |
| 6     | Express middleware      | Understand request processing          |
| 7     | Multer basics           | Understand file upload parsing         |
| 8     | Storage engines         | Understand disk and memory             |
| 9     | File validation         | Understand filtering and limits        |
| 10    | Error handling          | Handle failed uploads                  |
| 11    | Cloud storage           | Understand durable file storage        |
| 12    | Production architecture | Build secure upload APIs               |

# **Part 5 — Foundation Exercises**

Before moving into advanced Multer, make sure you understand these concepts.

### **Exercise 1: HTTP**

Explain the difference between:

- HTTP method
- URL
- Headers
- Request body

### **Exercise 2: Content-Type**

What is the difference between:

```
Content-Type: application/json
```

and:

```
Content-Type: multipart/form-data
```

### **Exercise 3: Express**

Why does this middleware:

```
app.use(express.json());
```

not automatically handle multipart file uploads?

### **Exercise 4: FormData**

What does this code do?

```
const formData = new FormData();

formData.append("username", "ali");

formData.append("avatar", file);
```

### **Exercise 5: Multipart**

What is a multipart boundary, and why does the browser generate one?

# **Final Mental Model**

Remember this architecture:

**Frontend**

HTML form / React / FormData

**HTTP Request**

Headers + multipart/form-data body

**Express**

Routing and middleware

**Multer**

Multipart parsing and file handling

**Controller**

Validation and business logic

**Storage + Database**

File bytes and file metadata

**The most important thing to understand:**

Multer is not the starting point of file uploads. It is one piece of a bigger system involving HTTP, request encoding, browser APIs, Express middleware, and file storage.

Once you understand those foundations, Multer becomes much easier to learn.

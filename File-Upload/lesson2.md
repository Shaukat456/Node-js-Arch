# **Storing Images and Files in MySQL with Node.js**

**Lesson 2 — File Storage Architecture**

Now that we've covered HTTP, FormData, multipart requests, Express middleware, and Multer, let's understand another important backend concept:

**How do we store uploaded images and documents in a MySQL database?**

First, understand that there are two fundamentally different approaches:

1. Store the actual file inside MySQL.
2. Store the file on disk or cloud storage and save its reference in MySQL.

Both approaches work, but they solve slightly different problems.

# **1. First Understand: What Exactly Are We Storing?**

Imagine a user uploads a profile picture:

[推特/X雷达 - 实时追踪推特/X动态，无需关注即获推送与AI摘要](https://images.openai.com/static-rsc-4/2SrYsOphVozjCnytoYvUvK9VBNS8CdFPGFYXMZEql0lqNx7az05awx-YDkuL29n7WPFnuoC50YeDU1sM8Bo0qa9_SV1waUyi5WG8x1NRrYtSW2OZNHP7_nmfCn7RMewhQDodSHtoOmX4NE2-u2SywpbWOk7c93Y3F1HSeJkrWsw?purpose=inline)

**profile.png**

Uploaded profile image

Example size: 500 KB

**File information**

| Property  | Value       |
| --------- | ----------- |
| Filename  | profile.png |
| MIME type | image/png   |
| Size      | 500 KB      |
| Owner     | User ID 101 |

There are two things here:

- The actual image bytes.
- Information describing the image.

These are not the same thing.

For example:

```
{
  filename: "profile.png",
  mimetype: "image/png",
  size: 512000,
  userId: 101
}
```

This JavaScript object contains metadata. It does not contain the actual image.

The actual image consists of binary data.

This distinction is essential when designing your database.

# **2. Approach One: Store Files Directly Inside MySQL**

MySQL supports binary data through a data type called **BLOB**.

BLOB stands for Binary Large Object.

It allows you to store binary information, including:

- Images
- PDFs
- Videos
- Audio files
- Other documents

### **Understanding MySQL BLOB types**

MySQL provides four main BLOB types.

| Data type  | Maximum size        |
| ---------- | ------------------- |
| TINYBLOB   | 255 bytes           |
| BLOB       | 65,535 bytes        |
| MEDIUMBLOB | 16 MB approximately |
| LONGBLOB   | 4 GB approximately  |

The actual usable limits can also depend on MySQL packet settings and other server constraints.

### **Create a database**

```
CREATE DATABASE file_storage;

USE file_storage;
```

### **Create a users table**

```
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL
);
```

### **Create a files table**

```
CREATE TABLE files (
    id INT AUTO_INCREMENT PRIMARY KEY,

    user_id INT NOT NULL,

    filename VARCHAR(255) NOT NULL,

    mimetype VARCHAR(100) NOT NULL,

    file_size BIGINT UNSIGNED NOT NULL,

    file_data MEDIUMBLOB NOT NULL,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (user_id)
        REFERENCES users(id)
);
```

Notice this column:

```
file_data MEDIUMBLOB NOT NULL
```

This is where the actual file bytes will be stored.

# **3. How Does Node.js Store an Image in MySQL?**

Now let's connect Multer with MySQL.

We'll use:

- Express — backend framework.
- Multer — receives uploaded files.
- MySQL — database.
- `mysql2` — Node.js MySQL driver.

### **Step 1: Install dependencies**

```
npm install express multer mysql2 dotenv
```

### **Step 2: Configure MySQL connection**

Create `config/db.js`:

```
const mysql = require("mysql2/promise");

const pool = mysql.createPool({
    host: "localhost",
    user: "root",
    password: process.env.DB_PASSWORD,
    database: "file_storage",
    waitForConnections: true,
    connectionLimit: 10
});

module.exports = pool;
```

Create `.env`:

```
DB_PASSWORD=your_mysql_password
```

Load environment variables in your main application:

```
require("dotenv").config();
```

### **Step 3: Configure Multer**

Here's something important.

If we want to store the actual file bytes in MySQL, we can use Multer's `memoryStorage()`.

Why?

Because memory storage gives us access to the actual file data through:

```
req.file.buffer
```

That buffer can be inserted directly into a MySQL BLOB column.

Create `config/multer.js`:

```
const multer = require("multer");

const upload = multer({
    storage: multer.memoryStorage(),

    limits: {
        fileSize: 5 * 1024 * 1024,
        files: 1
    },

    fileFilter: (req, file, cb) => {

        const allowedTypes = [
            "image/jpeg",
            "image/png",
            "image/webp"
        ];

        if (!allowedTypes.includes(file.mimetype)) {
            return cb(new Error("Invalid file type"));
        }

        cb(null, true);
    }
});

module.exports = upload;
```

### **Step 4: Create an upload API**

Create `routes/file.routes.js`:

```
const express = require("express");

const upload = require("../config/multer");
const db = require("../config/db");

const router = express.Router();

router.post(
    "/upload",
    upload.single("image"),

    async (req, res) => {

        try {

            if (!req.file) {
                return res.status(400).json({
                    message: "Please upload an image"
                });
            }

            const {
                originalname,
                mimetype,
                size,
                buffer
            } = req.file;

            const [result] = await db.execute(
                `INSERT INTO files
                (user_id, filename, mimetype, file_size, file_data)
                VALUES (?, ?, ?, ?, ?)`,

                [
                    1,
                    originalname,
                    mimetype,
                    size,
                    buffer
                ]
            );

            res.status(201).json({
                message: "Image stored in MySQL",
                fileId: result.insertId
            });

        } catch (error) {

            console.error(error);

            res.status(500).json({
                message: "Upload failed"
            });

        }

    }
);

module.exports = router;
```

### **Step 5: Connect the route**

In `server.js`:

```
require("dotenv").config();

const express = require("express");

const fileRoutes = require("./routes/file.routes");

const app = express();

app.use("/api/files", fileRoutes);

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

Now your endpoint is:

```
POST http://localhost:3000/api/files/upload
```

Send a file using Postman:

- Body → form-data
- Key → `image`
- Type → File
- Select your image.

### **What happens internally?**

**User uploads profile.png**

**Multer memoryStorage()**

Receives file bytes

**req.file.buffer**

Actual binary file data

**mysql2 execute()**

Parameterized SQL INSERT

**MySQL MEDIUMBLOB**

Actual image bytes stored in database

The important line is:

```
buffer
```

We're not storing the filename instead of the image.

We're storing the actual binary contents of the image.

# **4. How to Retrieve an Image from MySQL**

Uploading is only half of the process.

Now suppose someone visits:

```
http://localhost:3000/api/files/15
```

We want to retrieve image ID 15 from MySQL and display it in the browser.

### **Create a GET endpoint**

```
router.get("/:id", async (req, res) => {

    try {

        const [rows] = await db.execute(
            `SELECT mimetype, filename, file_data
             FROM files
             WHERE id = ?`,
            [req.params.id]
        );

        if (rows.length === 0) {
            return res.status(404).json({
                message: "File not found"
            });
        }

        const file = rows[0];

        const allowedTypes = [
            "image/jpeg",
            "image/png",
            "image/webp"
        ];

        if (!allowedTypes.includes(file.mimetype)) {
            return res.status(415).json({
                message: "Unsupported file type"
            });
        }

        res.setHeader(
            "Content-Type",
            file.mimetype
        );

        res.setHeader(
            "Content-Disposition",
            "inline"
        );

        res.send(file.file_data);

    } catch (error) {

        console.error(error);

        res.status(500).json({
            message: "Unable to retrieve file"
        });

    }

});
```

Now open:

```
http://localhost:3000/api/files/15
```

If the stored file is a valid image, the browser can display it.

### **Display the image in HTML**

```
<img
    src="http://localhost:3000/api/files/15"
    alt="User profile"
/>
```

### **What is happening?**

1. Browser requests image ID 15.
2. Express receives the request.
3. Node.js queries MySQL.
4. MySQL returns the BLOB.
5. Express sends the binary data.
6. Browser reads the response according to its Content-Type.

**Important:** In a real application, protect this endpoint with authorization if the image is private. Don't assume knowing a file ID should grant access.

# **5. What About PDFs, Videos, Audio and Other Files?**

Here's the interesting part.

You don't need a separate database table for every file type.

The BLOB data type stores binary data, regardless of whether it represents an image, PDF, audio file, or another document.

For example:

| File         | MIME type               | Database storage |
| ------------ | ----------------------- | ---------------- |
| profile.png  | `image/png`             | MEDIUMBLOB       |
| document.pdf | `application/pdf`       | MEDIUMBLOB       |
| song.mp3     | `audio/mpeg`            | MEDIUMBLOB       |
| video.mp4    | `video/mp4`             | LONGBLOB         |
| report.docx  | Word document MIME type | MEDIUMBLOB       |

The correct BLOB type depends on the maximum file size you intend to support.

For example, a 100 MB video cannot fit inside a MEDIUMBLOB.

### **A more flexible database design**

Instead of creating an `images` table, create a general-purpose `files` table:

```
CREATE TABLE files (

    id BIGINT AUTO_INCREMENT PRIMARY KEY,

    user_id BIGINT NOT NULL,

    original_name VARCHAR(255) NOT NULL,

    mime_type VARCHAR(150) NOT NULL,

    extension VARCHAR(20),

    file_size BIGINT UNSIGNED NOT NULL,

    file_data LONGBLOB NOT NULL,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP

);
```

This table can store different file types.

Your application decides which file types are accepted and which size limits apply.

### **Important design consideration**

Don't automatically use `LONGBLOB` for every file.

A large binary column can increase database storage, backup time, network traffic, and memory requirements.

Choose a storage strategy based on the actual workload.

# **6. Approach Two: Store Files on Disk and Metadata in MySQL**

Now let's explore the second approach.

This is a very important architecture in backend development.

Instead of storing the actual image inside MySQL, store the file in a directory and save its information in the database.

Imagine:

```
project/
│
├── uploads/
│   ├── image-001.png
│   ├── image-002.jpg
│   └── document-001.pdf
│
├── config/
│   └── db.js
│
├── routes/
│
└── server.js
```

The files physically exist in the `uploads/` directory.

MySQL stores references to them.

### **Database table**

```
CREATE TABLE files (

    id BIGINT AUTO_INCREMENT PRIMARY KEY,

    user_id BIGINT NOT NULL,

    original_name VARCHAR(255),

    stored_name VARCHAR(255) NOT NULL,

    file_path VARCHAR(500) NOT NULL,

    mime_type VARCHAR(150),

    file_size BIGINT UNSIGNED,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP

);
```

Notice:

```
file_path VARCHAR(500)
```

We are storing the location of the file, not the actual image bytes.

For example:

```
uploads/image-001.png
```

### **Configure Multer diskStorage**

```
const multer = require("multer");
const crypto = require("node:crypto");
const path = require("node:path");
const fs = require("node:fs");

const uploadDir = path.join(
    process.cwd(),
    "uploads"
);

fs.mkdirSync(uploadDir, {
    recursive: true
});

const storage = multer.diskStorage({

    destination: (req, file, cb) => {
        cb(null, uploadDir);
    },

    filename: (req, file, cb) => {

        const extension =
            path.extname(file.originalname).toLowerCase();

        cb(
            null,
            crypto.randomUUID() + extension
        );

    }

});

const upload = multer({
    storage,

    limits: {
        fileSize: 5 * 1024 * 1024
    }
});

module.exports = upload;
```

### **Upload and save metadata**

```
router.post(
    "/upload",
    upload.single("image"),

    async (req, res) => {

        try {

            if (!req.file) {
                return res.status(400).json({
                    message: "File required"
                });
            }

            const [result] = await db.execute(

                `INSERT INTO files
                (
                    user_id,
                    original_name,
                    stored_name,
                    file_path,
                    mime_type,
                    file_size
                )
                VALUES (?, ?, ?, ?, ?, ?)`,

                [
                    1,
                    req.file.originalname,
                    req.file.filename,
                    req.file.path,
                    req.file.mimetype,
                    req.file.size
                ]

            );

            res.status(201).json({
                message: "File uploaded",
                fileId: result.insertId
            });

        } catch (error) {

            // If database insertion fails,
            // remove the newly uploaded file.
            if (req.file) {
                await fs.promises.unlink(req.file.path)
                    .catch(() => {});
            }

            res.status(500).json({
                message: "Upload failed"
            });

        }

    }
);
```

### **What happens now?**

**Multer diskStorage()**

**Filesystem**

Actual image bytes

**MySQL**

Filename, path, size, owner

For example:

**Filesystem:**

```
uploads/
    4f2a-image.png
```

**MySQL:**

| id | original_name | stored_name    |
| -- | ------------- | -------------- |
| 1  | profile.png   | 4f2a-image.png |

MySQL knows where the file is located, but it doesn't contain the actual image bytes.

# **7. Approach Three: Store Files in Cloud Storage**

Now imagine you're building a large application.

Thousands of users upload images and documents.

You may not want to store all those files on the same server that runs Express.

Instead, you can use object storage.

Examples:

- Amazon S3
- Cloudinary
- Google Cloud Storage
- Azure Blob Storage

The architecture becomes:

**Frontend**

**Node.js / Express**

**Cloud Storage**

Actual images and documents

**MySQL**

Object key, URL, size, owner, metadata

For example, MySQL might store:

```
CREATE TABLE files (

    id BIGINT AUTO_INCREMENT PRIMARY KEY,

    user_id BIGINT NOT NULL,

    filename VARCHAR(255),

    storage_key VARCHAR(500),

    mime_type VARCHAR(150),

    file_size BIGINT UNSIGNED,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP

);
```

Example record:

```
{
    id: 1,
    user_id: 101,
    filename: "profile.png",
    storage_key: "users/101/profile.png",
    mime_type: "image/png",
    file_size: 512000
}
```

The actual file exists in cloud storage.

The database only knows how to identify it.

**One important distinction:** A cloud storage key is not necessarily a public URL. Private objects can be delivered through authorized backend endpoints or temporary signed URLs.

# **8. Which Approach Should You Choose?**

Let's compare all three approaches.

| Feature             | MySQL BLOB                     | Local Disk                       | Cloud Storage                 |
| ------------------- | ------------------------------ | -------------------------------- | ----------------------------- |
| Actual file storage | MySQL                          | Server filesystem                | Cloud                         |
| MySQL stores        | File bytes                     | File path and metadata           | Object key and metadata       |
| Setup               | Easy                           | Easy                             | Moderate                      |
| Database size       | Increases                      | Small metadata only              | Small metadata only           |
| Scaling             | Can become difficult           | Limited by server infrastructure | Designed for scalable storage |
| Backups             | Database backups include files | Separate file backups            | Provider-dependent            |
| Large videos        | Usually not ideal              | Possible                         | Generally suitable            |

### **My recommendation**

For learning, implement all three approaches so you understand how each works.

For real-world applications:

- Small files with specific database consistency requirements: BLOB can be appropriate.
- Small or medium applications: Disk storage can work if persistent storage and backups are properly managed.
- Larger production applications: Cloud object storage is generally a strong choice.

I'm not saying BLOB is wrong. It simply has different operational trade-offs.

# **9. Important Concept: Why Do We Store File Metadata?**

Suppose a user uploads 100 images.

You might think:

"Why not just save the images and forget everything else?"

Because applications need to manage those files.

Imagine an e-commerce application.

You need to know:

- Which product owns the image?
- Which image is the cover image?
- When was it uploaded?
- What is its size?
- What is its format?
- Can the user delete it?
- Is it public or private?

This is why metadata matters.

### **Example: Product image architecture**

```
CREATE TABLE products (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    price DECIMAL(10,2) NOT NULL
);

CREATE TABLE product_images (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,

    product_id BIGINT NOT NULL,

    storage_key VARCHAR(500) NOT NULL,

    is_primary BOOLEAN DEFAULT FALSE,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (product_id)
        REFERENCES products(id)
        ON DELETE CASCADE
);
```

Now one product can have multiple images.

Example:

**products**

| id | name       | price |
| -- | ---------- | ----- |
| 1  | Nike Shoes | 120   |

**product_images**

| id | product_id | storage_key         | is_primary |
| -- | ---------- | ------------------- | ---------- |
| 1  | 1          | products/shoe-1.png | 1          |
| 2  | 1          | products/shoe-2.png | 0          |
| 3  | 1          | products/shoe-3.png | 0          |

This is a much better database design than placing five image columns directly inside the products table.

# **10. Important Security Concepts**

Before accepting files in production, understand these rules:

1. Never trust the filename provided by the user.
2. Never trust the MIME type alone.
3. Validate the actual file content.
4. Set file-size and file-count limits.
5. Authenticate users.
6. Verify file ownership before allowing downloads or deletion.
7. Keep private files outside publicly accessible directories.
8. Clean up files when database operations fail.
9. Back up both database metadata and the actual file storage.
10. Avoid buffering large files entirely in RAM.

Also remember that storing a file in MySQL doesn't automatically make that file safe.

# **11. Complete Learning Summary**

**What we've learned**

1. **File bytes**

   An image or PDF consists of binary data.
2. **Multer memoryStorage**

   Gives us file bytes through `req.file.buffer`.
3. **MySQL BLOB**

   Stores actual binary file contents.
4. **Multer diskStorage**

   Writes actual files to the filesystem.
5. **Database metadata**

   Stores information such as filename, size, owner and storage location.
6. **Cloud object storage**

   Stores files separately from the application database.

# **12. Practice Assignment**

Build a small file-management API.

Your application should support:

| Endpoint            | Functionality         |
| ------------------- | --------------------- |
| `POST /files`       | Upload a file         |
| `GET /files`        | Get all file metadata |
| `GET /files/:id`    | Retrieve a file       |
| `DELETE /files/:id` | Delete a file         |

Requirements:

- Support PNG, JPEG and PDF.
- Save file metadata in MySQL.
- Implement one storage strategy first.
- Associate every file with a user.
- Implement authorization.
- Handle missing files.
- Clean up storage when a file is deleted.

## **Knowledge check**

**Test your understanding**

0/5

**1. What does a BLOB column store?**

Only filenames

Actual binary data

Only URLs

Only text



**2. What does req.file.buffer contain?**

File URL

Database ID

Actual file bytes

Original filename



**3. In diskStorage, what does MySQL usually store?**

The entire image

The file path and metadata

Browser cache

Nothing



**4. Do we need separate tables for PNG, PDF and MP3?**

Yes, always

No, a general files table can handle them

Only for images

Only for audio



**5. Why use cloud storage?**

To replace Express

To store files separately from the application database

To eliminate authentication

To convert every file into JSON


That will connect everything we've learned into one complete backend system.

# Experiment 7 & 8: Create, Insert and Update a Social Media Post Using MongoDB

## Aim

To create a NoSQL database for a social media website using MongoDB, insert a post, display the post and update its details.

## 1. Introduction

MongoDB is a NoSQL database that stores data in document format (BSON).

In this experiment, we perform the following operations:

1. Connect to MongoDB.
2. Create or select a database.
3. Create a collection.
4. Insert a social media post.
5. Display the inserted post.
6. Update the post.
7. Display the updated post.

## 2. MongoDB Commands

### Step 1: Open MongoDB Shell

```javascript
mongosh
```

### Step 2: Create or Select Database

```javascript
use SocialMedia
```

### Step 3: Create Collection

```javascript
db.createCollection("posts")
```

### Step 4: Insert a Social Media Post

```javascript
db.posts.insertOne({
    postid: 101,
    name: "Yuvraj",
    comment: "Hello",
    likes: 23
})
```

### Step 5: Display the Post

```javascript
db.posts.find({postid: 101}).pretty()
```

### Step 6: Update the Post

```javascript
db.posts.updateOne(
    {postid: 101},
    {$set: {comment: "Hello again", likes: 45}}
)
```

### Step 7: Display the Updated Post

```javascript
db.posts.find({postid: 101}).pretty()
```

## 3. Complete Code

Copy and execute all commands in MongoDB Shell:

```javascript
mongosh

use SocialMedia

db.createCollection("posts")

db.posts.insertOne({
    postid: 101,
    name: "Yuvraj",
    comment: "Hello",
    likes: 23
})

db.posts.find({postid: 101}).pretty()

db.posts.updateOne(
    {postid: 101},
    {$set: {comment: "Hello again", likes: 45}}
)

db.posts.find({postid: 101}).pretty()
```

## 4. Expected Output

### After Inserting the Post

```javascript
{
    postid: 101,
    name: "Yuvraj",
    comment: "Hello",
    likes: 23
}
```

### After Updating the Post

```javascript
{
    postid: 101,
    name: "Yuvraj",
    comment: "Hello again",
    likes: 45
}
```


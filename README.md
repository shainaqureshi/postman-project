# JSONPlaceholder API - Complete End-to-End Postman Collection

## 🎯 Overview
A comprehensive Postman collection for learning and practicing API testing using **JSONPlaceholder**, a free fake REST API perfect for testing and prototyping.

## 📦 What's Included

### Collection File
- **JSONPlaceholder-Complete.postman_collection.json** - Main collection with 25+ requests

### Environment File
- **JSONPlaceholder.postman_environment.json** - Pre-configured environment variables

## 🚀 Getting Started

### Step 1: Import into Postman
1. Open Postman
2. Click **Import** button (top left)
3. Drag and drop both files or click **Upload Files**
4. Select both `.json` files
5. Click **Import**

### Step 2: Select Environment
1. In Postman, look for the environment dropdown (top right)
2. Select **JSONPlaceholder Environment**
3. You're ready to go!

### Step 3: Run Requests
- Click on any request in the collection
- Click the blue **Send** button
- View response and test results below

## 📚 Collection Structure

The collection is organized into 5 main folders:

### 1️⃣ **Users** (6 requests)
- Get All Users
- Get User by ID
- Create New User (POST)
- Update User - PUT (full replacement)
- Update User - PATCH (partial update)
- Delete User

### 2️⃣ **Posts** (7 requests)
- Get All Posts (100 posts)
- Get Posts by User (filtered)
- Get Post by ID
- Create New Post (POST)
- Update Post - PUT
- Update Post - PATCH
- Delete Post

### 3️⃣ **Comments** (4 requests)
- Get All Comments (500 comments)
- Get Comments by Post (query params)
- Get Comments for Post (nested route)
- Create New Comment (POST)

### 4️⃣ **Todos** (5 requests)
- Get All Todos (200 todos)
- Get Todos by User
- Get Completed Todos (filtering)
- Create New Todo (POST)
- Update Todo Status (PATCH)

### 5️⃣ **Advanced Filtering** (3 requests)
- Get User's Posts and Comments Combined
- Filter Posts by Title (partial matching)
- Pagination - Limit and Page

## ✅ Features You'll Learn

### CRUD Operations
- ✅ **GET** - Read data from API
- ✅ **POST** - Create new resources
- ✅ **PUT** - Replace entire resources
- ✅ **PATCH** - Partially update resources
- ✅ **DELETE** - Remove resources

### Advanced Techniques
- ✅ Query parameters for filtering
- ✅ Nested routes (e.g., `/posts/1/comments`)
- ✅ Pagination with `_limit` and `_page`
- ✅ Search with `title_like`
- ✅ Multiple query parameters

### Test Scripts (160+ automated tests)
Each request includes comprehensive tests:
- Status code validation
- Response time checks
- JSON structure verification
- Data type validation
- Email format validation
- Array length checks
- Property existence checks
- Response data comparison

### Environment Variables
The collection automatically manages these variables:
- `baseUrl` - API base URL
- `userId` - Current user ID
- `postId` - Current post ID
- `commentId` - Current comment ID
- `todoId` - Current todo ID
- `userName` - Stored user name
- `newUserId` - Newly created user ID
- `newPostId` - Newly created post ID

## 🏃 Using Collection Runner

Run all requests in sequence to see the full workflow:

1. Click on the collection name
2. Click **Run** button (or right-click → Run collection)
3. Select requests to run (or keep all selected)
4. Click **Run JSONPlaceholder Complete API Collection**
5. Watch the magic happen! 🎉

### Collection Runner Benefits
- Executes requests in order
- Shows pass/fail for all tests
- Displays summary statistics
- Perfect for regression testing
- Great for demos

## 📊 Test Results

After running requests, you'll see:
- ✅ Passed tests (green checkmarks)
- ❌ Failed tests (red X marks)
- Response time for each request
- Total tests passed/failed
- Console logs with detailed info

## 🔧 Environment Variables Explained

### Default Values (pre-set)
```
baseUrl: https://jsonplaceholder.typicode.com
userId: 1
postId: 1
commentId: 1
todoId: 1
```

### Dynamic Values (auto-populated by tests)
These get filled in as you run requests:
- `userName` - Saved from Get All Users
- `newUserId` - Saved from Create New User
- `newPostId` - Saved from Create New Post

### How to View/Edit Environment Variables
1. Click the eye icon (👁️) next to environment dropdown
2. Click **Edit** to modify values
3. Or let the test scripts auto-populate them!

## 💡 Pro Tips

### 1. Start with GET requests
Get familiar with the data structure before creating/updating.

### 2. Check the Tests tab
After each request, click the **Tests** tab to see what's being validated.

### 3. View Console
Enable Postman Console (`View → Show Postman Console`) to see detailed logs.

### 4. Use Collection Runner for workflows
Run multiple requests in sequence to simulate real user workflows.

### 5. Modify request bodies
Edit the JSON in POST/PUT/PATCH requests to experiment with different data.

### 6. Try different IDs
Change `userId`, `postId` values in the environment to test with different data.

## 🎓 Learning Path

### Beginner
1. Run all GET requests to understand responses
2. Try POST requests to create resources
3. Check test results to see validations

### Intermediate
4. Experiment with PATCH vs PUT
5. Use query parameters for filtering
6. Run Collection Runner for full workflow

### Advanced
7. Modify test scripts to add custom validations
8. Chain requests using environment variables
9. Create custom workflows with specific data

## 📖 API Endpoints Reference

| Resource | Endpoint | Count |
|----------|----------|-------|
| Users | `/users` | 10 |
| Posts | `/posts` | 100 |
| Comments | `/comments` | 500 |
| Todos | `/todos` | 200 |
| Albums | `/albums` | 100 |
| Photos | `/photos` | 5000 |

## ⚠️ Important Notes

### This is a Fake API
- POST requests appear to create resources, but don't persist
- PUT/PATCH requests appear to update, but don't actually modify data
- DELETE requests appear to delete, but resources remain
- All requests return realistic responses as if changes happened

### Why Use a Fake API?
- ✅ Perfect for learning without breaking anything
- ✅ No authentication required
- ✅ Always available and fast
- ✅ Predictable data for testing
- ✅ Free to use

## 🔗 Useful Links

- **JSONPlaceholder Guide**: https://jsonplaceholder.typicode.com/guide/
- **Postman Learning Center**: https://learning.postman.com/
- **HTTP Status Codes**: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status

## 🎉 Next Steps

Once you're comfortable with this collection:

1. **Try other public APIs** mentioned in the list (OpenWeather, NASA, etc.)
2. **Create your own collections** for APIs you use
3. **Build CI/CD integration** with Newman (Postman CLI)
4. **Share collections** with your team
5. **Explore Postman Mock Servers** to simulate APIs

## 🆘 Troubleshooting

### Tests are failing
- Make sure you selected the correct environment
- Check if environment variables are populated
- Run GET requests first to populate IDs

### Can't see environment variables
- Click the eye icon (👁️) next to environment dropdown
- Ensure "JSONPlaceholder Environment" is selected

### Collection Runner not working
- Make sure requests are in the correct order
- Check for any disabled requests
- View console for detailed error messages

## 🌟 Collection Highlights

- **25+ requests** covering all major HTTP methods
- **160+ automated tests** with meaningful assertions
- **8 environment variables** for dynamic workflows
- **Complete documentation** for every request
- **Real-world patterns** like pagination and filtering
- **Beginner-friendly** with detailed descriptions

## 📝 Feedback

This collection is designed to teach API testing fundamentals. Practice with each request, read the test scripts, and experiment with modifications. The best way to learn is by doing!

Happy Testing! 🚀

---

**Created for learning purposes using JSONPlaceholder API**
**No authentication required • Always free • Perfect for beginners**

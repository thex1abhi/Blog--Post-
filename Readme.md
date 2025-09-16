 Blog  Post
 
 A  blog website built with Express.js and JWT (JSON Web Token) , to learn about cookies ,session , password hashing , creating protected routes , multer to learn about uploading and saving file
 

Features :
- Upload Profile Photo : You can upload profile photo fo your choice 
                          ( used multer for this purpose)
- User Authentication: Secure registration and login system using JWT tokens
- Blog Management:   Create, Like/Unlike, update, blog posts
- User Authorization: Role-based access control for different user types
- Password Security: Encrypted password storage using bcrypt
- Token-based Sessions: Stateless authentication with JWT

 Tech :
- Backend: Node.js, Express.js
- Authentication: JSON Web Tokens (JWT)
- Database: MongoDB with Mongoose 
- Password Hashing: bcrypt

 Authentication Flow :
1. Registration: User creates account with email and password
2. Password Hashing: Password is hashed using bcrypt before storage
3. Login: User provides credentials, receives JWT token upon successful authentication
4. Token Usage: JWT token must be included in Authorization header for protected routes
5. Token Verification: Middleware validates JWT token on each protected request
  

 ![Screenshot](./Screenshot1.jpg) 

 
# Deployment of Full-Stack Application (Spring Boot + React)

## Overview

This project demonstrates the deployment of a full-stack application consisting of a React frontend and a Spring Boot backend. The deployment process includes building the frontend, packaging the backend, configuring environment variables, and hosting the application.

## Technologies Used

* React.js
* Spring Boot
* Maven
* Axios
* Nginx (optional)

## Deployment Steps

### 1. Build React Application

```
cd frontend
npm install
npm run build
```

### 2. Configure Environment Variables

Create a `.env` file:

```
REACT_APP_API_URL=http://localhost:8080
```

### 3. Package Backend

```
cd backend
mvn clean package
```

### 4. Run Backend

```
java -jar target/backend-0.0.1-SNAPSHOT.jar
```

### 5. Deploy Frontend

#### Option A: Using Spring Boot Static Folder

Copy build files:

```
cp -r frontend/build/* backend/src/main/resources/static/
```

Rebuild and run backend:

```
mvn clean package
java -jar target/backend-0.0.1-SNAPSHOT.jar
```

#### Option B: Using Nginx

```
sudo cp -r frontend/build/* /var/www/html/
sudo systemctl restart nginx
```

## Testing

* Open browser: http://localhost:8080
* Verify CRUD operations:

  * Add student
  * View students
  * Update student
  * Delete student

## Expected Outcome

* Frontend and backend integrated successfully
* Application accessible via browser
* All CRUD operations working correctly

## Conclusion

This deployment demonstrates how to prepare and host a full-stack application. It highlights the importance of environment configuration, build processes, and integration testing.

## Note

This project is for academic purposes.

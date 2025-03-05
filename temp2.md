# How to Run

## Prerequisites

### Docker
Ensure Docker is installed and running on your machine.

[Download Docker](https://www.docker.com/get-started)

### Ports
Ensure ports `8080`, `8081`, and `5432` are available on your machine.

## Steps to Run the Project

### Run Docker Compose:

Use the provided `docker-compose.yml` file to start the application:

```
docker-compose up --build
```

This will:

- Start the frontend server at http://localhost:8081/.
- Start the backend server at http://localhost:8080/.
- Start the PostgreSQL database at localhost:5432.

### Access the Application:

Open your browser and navigate to:

- Login Page: http://localhost:8081/pages/login.html
- Guest Reservation: http://localhost:8081/pages/selection.html

**Default Manager Credentials**:

- `Username: admin`
- `Password: admin`

### Stop the Application:

To stop the application, press Ctrl+C in the terminal where Docker Compose is running, or run:
```
docker-compose down
```

### Project Structure

**Frontend**
- Served at http://localhost:8081/.
- Contains HTML, CSS, and JavaScript files for the user interface.
- Static files are served by the frontend server.

**Backend**
- Served at http://localhost:8080/.
- Java Spring Boot application handling API requests, authentication, and database interactions.

**Database**
- PostgreSQL running at localhost:5432.
- Stores user data, reservations, and other application data.

# Troubleshooting

**Port Conflicts**:
- Ensure no other services are using ports 8080, 8081, or 5432.
- If conflicts occur, stop the conflicting services or update the ports in the docker-compose.yml file.

**Docker Issues**:
- Ensure Docker is running and has sufficient resources (CPU, memory).
- Restart Docker if the containers fail to start.

**Database Connection Issues**:
- Verify that the PostgreSQL container is running.
- Check the backend logs for connection errors.

**Frontend/Backend Communication**:
- Ensure the frontend is correctly pointing to the backend API at http://localhost:8080.
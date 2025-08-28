# Docker DevOps Practice Lesson

## Overview
This repository contains a simple Python Flask application that fetches weather data and stores it in a PostgreSQL database using Docker and Docker Compose. It demonstrates how to connect multiple containers and persist data using Docker volumes.

## Features
- **Python Flask Application**: Fetches weather data and writes it to PostgreSQL.
- **PostgreSQL Database**: Stores weather data.
- **Docker Compose**: Manages multiple containers.
- **Docker Volumes**: Ensures persistent data storage.
- **Networking**: Uses a custom bridge network for container communication.

## Prerequisites
- [Docker](https://www.docker.com/) installed
- [Docker Compose](https://docs.docker.com/compose/) installed

## Running Containers Manually with Docker CLI
If you want to start the containers manually instead of using Docker Compose, follow these steps:

### Start the PostgreSQL Database Container
```sh   
sudo docker run -d --name postgres_db \
  -e POSTGRES_DB=weather_db \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=securepassword \
  -v pg_data:/var/lib/postgresql/data \
  --network weather_network \
  postgres:15
```

### Start the Flask Application Container
```sh
sudo docker build -t weather_app .
sudo docker run -d --name weather_app \
  -e DATABASE_URL=postgresql://postgres:securepassword@postgres_db:5432/weather_db \
  -p 8080:8081 \
  --network weather_network \
  weather_app
```

## Running with Docker Compose
To start the containers using Docker Compose, run:
```sh
sudo docker-compose up --build -d
```

To stop and remove the containers:
```sh
sudo docker-compose down
```

## Testing the Application
After starting the containers, test the database connection and application functionality with the following commands:

### Access the PostgreSQL Database
```sh
sudo docker exec -it postgres_db psql -U postgres -d weather_db
```

### Query the Weather Table
```sql
SELECT * FROM weather;
```

### Check Application Health
```sh
curl http://localhost:8080/health
```

### Fetch Weather Data for a City
Use the web interface or send a request using:
```sh
curl -X POST -d "city=London,UK" http://localhost:8080/
```

## File Structure
```
.
├── app.py                  # Flask application code
├── Dockerfile               # Dockerfile for building the Flask app
├── docker-compose.yml       # Docker Compose file for multi-container setup
├── requirements.txt         # Python dependencies
├── README.md                # Documentation
```

## Conclusion
This project demonstrates how to set up and run a multi-container application using Flask and PostgreSQL with Docker. It covers best practices for using Docker volumes, networking, and container orchestration with Docker Compose. Feel free to modify and expand this project as needed!

## License
This project is licensed under the MIT License.


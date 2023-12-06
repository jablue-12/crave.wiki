## Docker commands

This page contains all the commands needed to execute the project from DockerHub.

### All repositories
DockerHub repositories are located at: 
```
https://hub.docker.com/repositories/jablue12
```

### Frontend

Frontend repository:
```
https://hub.docker.com/repository/docker/jablue12/crave-frontend/general
```

Pulling the repository for frontend:
```
docker pull jablue12/crave-frontend:1.0
```

Command Execution:
```
docker run -d -p 3000:80 --name crave-frontend jablue12/crave-frontend:1.0
```

### Backend

Backend repository:
```
https://hub.docker.com/repository/docker/jablue12/crave-backend/general
```

Pulling the repository from the backend:
```
docker pull jablue12/crave-backend:1.0
```

Command execution:
```
docker run -d -e DB_URL=jdbc:postgresql://crave-postgres-container:5432/crave -e DB_USERNAME=postgres -e DB_PASSWORD=crave --name crave-backend jablue12/crave-backend:1.0
```
New
```
docker run -d -e DB_URL=jdbc:postgresql://crave-postgres-container:5432/crave -e DB_USERNAME=postgres -e DB_PASSWORD=crave -e SPRING_PROFILES_ACTIVE=docker -e SECRET_KEY=your_secret_key_value --name crave-backend jablue12/crave-backend:1.0

```

Note that when running the backend, you must first run the postgresDB. See instructions below.


### Postgres

Pulling the latest postgres:
```
docker pull postgres:latest
```

Command execution:
```
docker run -d --name crave-postgres-container -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=crave -e POSTGRES_DB=crave -p 5432:5432 postgres:latest
```


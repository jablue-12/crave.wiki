## Docker commands

This page contains all the commands needed to execute the project from DockerHub.

**Side note:**
> There are some data already generated for you when you run the application i.e. dishes, and accounts.
> The created accounts will be userdemo@gmail.com and admindemo@gmail.com, both containing the password `demo`. You are still able to create your own account but by default, the created account will have the `USER` as the role. The `ADMIN` role is not available on the frontend, but it is on the backend through using Postman to make a post request.
> The difference between the two roles is that `USER` is allowed to order dishes on the menu whereas `ADMIN` can create the dishes they want to display on the menu.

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
docker run -d -p 3000:3000 --name crave-frontend jablue12/crave-frontend:1.0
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

The given SECRET_KEY value is a temporary key and not used in production. Feel free to change it to your own key value.
```
docker run -d -p 8080:8080 --link crave-postgres-container:crave-postgres-container -e DB_URL=jdbc:postgresql://crave-postgres-container:5432/crave -e DB_USERNAME=postgres -e DB_PASSWORD=crave -e SPRING_PROFILES_ACTIVE=docker -e SECRET_KEY=b9064b1d7f784aedc4b0f14db10ac33dfc0b1679c6cb8c12c0a2c367f6f32a30d86a399ca9c7f6d854f105f162c96c88cc8a24d781ea9f61bf10750cb7bf4bafab84849a8b6a5e1d2f0e3a2c9f --name crave-backend jablue12/crave-backend:1.0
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

[OPTIONAL] Connecting to the database:
```
docker exec -it crave-postgres-container psql -U postgres -d crave
```

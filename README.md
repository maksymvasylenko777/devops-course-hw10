# HW10: Docker And Docker Compose

## Structure

```text
HW10/
  task1-nginx-copy/
    Dockerfile
    index.html
  task2-nginx-env/
    Dockerfile
  task3-wordpress-compose/
    docker-compose.yml
```

## Task 1: Nginx With Custom Page

Build the image:

```bash
cd HW10/task1-nginx-copy
docker build -t hw10-nginx-copy .
```

Run the container:

```bash
docker run --rm -p 8081:80 hw10-nginx-copy
```

Open:

```text
http://localhost:8081
```

## Task 2: Nginx With Build Argument And Environment Variable

Build the image:

```bash
cd HW10/task2-nginx-env
docker build --build-arg CURRENT_ENVIRONMENT=development -t hw10-nginx-env .
```

Run the container:

```bash
docker run --rm -p 8082:80 hw10-nginx-env
```

Open:

```text
http://localhost:8082
```

Build with another environment value:

```bash
docker build --build-arg CURRENT_ENVIRONMENT=production -t hw10-nginx-env .
```

## Task 3: WordPress And MySQL

Start services:

```bash
cd HW10/task3-wordpress-compose
docker compose up -d
```

Open:

```text
http://localhost:8083
```

Restart services:

```bash
docker compose restart
```

Stop services without deleting the database volume:

```bash
docker compose down
```

Delete services and database volume:

```bash
docker compose down -v
```

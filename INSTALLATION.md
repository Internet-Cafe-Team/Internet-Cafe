
# NetZone Installation Guide

This guide explains how to install and run the NetZone application using Docker.

## 1. Requirements

Before starting, make sure you have installed:

- Git
- Docker Desktop
- Docker Compose

## 2. Clone the Repository

Open your terminal and run:

```bash
git clone https://github.com/mellvaanasta/Internet-Cafe.git
```

Go to the project directory:

```bash
cd Internet-Cafe
```

## 3. Configure Environment Variables

Create a `.env` file by copying the example file:

```bash
cp .env.example .env
```

Open the `.env` file and configure the database settings:

```env
DB_NAME=netzone
DB_USER=root
DB_PASSWORD=your_password
```

Replace `your_password` with your own database password.

## 4. Build and Run the Application

Run the following command:

```bash
docker compose up -d --build
```

This command builds the application image and starts the PHP and MySQL containers.

## 5. Access the Application

Open your web browser and visit:

```text
http://localhost:8080
```

The NetZone application should now be accessible.

## 6. Stop the Application

To stop the running containers, use:

```bash
docker compose down
```

To stop the containers without removing them, use:

```bash
docker compose stop
```

## 7. Troubleshooting

If the application cannot connect to the database, check the following:

- Make sure the Docker containers are running.
- Check the database environment variables in the `.env` file.
- Make sure the database container is ready.
- Check the container logs using:

```bash
docker compose logs
```

---

**NetZone - Internet Cafe Booking Application**

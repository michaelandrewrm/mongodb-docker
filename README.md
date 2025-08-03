# MongoDB with Docker

A simple Docker Compose setup for running MongoDB in a containerized environment for development and testing purposes.

## Overview

This project provides a quick and easy way to spin up a MongoDB instance using Docker Compose. It's perfect for local development, testing, or as a starting point for MongoDB-based applications.

## Features

- **MongoDB 6**: Uses the latest stable MongoDB 6 image
- **Persistent Data**: Data is persisted using Docker volumes
- **Standard Port**: Accessible on the default MongoDB port (27017)
- **Auto-restart**: Container automatically restarts unless manually stopped
- **Simple Configuration**: Minimal setup required

## Prerequisites

Before you begin, ensure you have the following installed:
- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

## Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/michaelandrewrm/mongodb-with-docker.git
   cd mongodb-with-docker
   ```

2. **Start MongoDB**
   ```bash
   docker-compose up -d
   ```

3. **Verify it's running**
   ```bash
   docker-compose ps
   ```

4. **Connect to MongoDB**
   ```bash
   # Using MongoDB shell (if installed locally)
   mongosh mongodb://localhost:27017
   
   # Or using Docker
   docker exec -it mongo-playground-db mongosh
   ```

## Usage

### Starting the Database
```bash
docker-compose up -d
```

### Stopping the Database
```bash
docker-compose down
```

### Viewing Logs
```bash
docker-compose logs mongodb
```

### Accessing MongoDB Shell
```bash
docker exec -it mongo-playground-db mongosh
```

## Configuration

The Docker Compose configuration includes:

- **Container Name**: `mongo-playground-db`
- **Port Mapping**: `27017:27017` (host:container)
- **Volume**: `mongo_data` for persistent storage
- **Restart Policy**: `unless-stopped`

To modify the configuration, edit the `docker-compose.yml` file according to your needs.

## Data Persistence

Data is automatically persisted using a Docker volume named `mongo_data`. This means your data will survive container restarts and removals.

To completely remove all data:
```bash
docker-compose down -v
```

## Connection String

For applications, use the following connection string:
```
mongodb://localhost:27017
```

## Troubleshooting

### Port Already in Use
If port 27017 is already in use, you can change it in the `docker-compose.yml` file:
```yaml
ports:
  - "27018:27017"  # Use port 27018 instead
```

### Container Won't Start
Check the logs for detailed error information:
```bash
docker-compose logs mongodb
```

### Data Recovery
If you need to backup or restore data, you can use MongoDB's built-in tools:
```bash
# Backup
docker exec mongo-playground-db mongodump --out /backup

# Restore
docker exec mongo-playground-db mongorestore /backup
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

If you encounter any issues or have questions, please open an issue on the GitHub repository.
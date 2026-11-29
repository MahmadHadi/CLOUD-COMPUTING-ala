# Cloud Computing – Virtualization Assignment

## Objective
To understand container-based virtualization using Docker by creating, configuring, and running multiple isolated container environments.

## Technologies Used
- Docker Engine
- Docker Compose
- Ubuntu 24.04
- Linux Mint

## Implementation

Two Ubuntu containers were created using Docker Compose.

| Resource | Container 1 | Container 2 |
|---|---|---|
| Container Name | virtualization-vm1 | virtualization-vm2 |
| Operating System | Ubuntu 24.04 | Ubuntu 24.04 |
| CPU Limit | 1 CPU | 0.5 CPU |
| Memory Limit | 512 MB | 256 MB |
| Storage | Separate Docker volume | Separate Docker volume |

## Features Demonstrated

1. Creation and execution of multiple containers.
2. CPU and memory resource allocation.
3. Separate persistent storage volumes.
4. Container isolation using independent hostnames and process namespaces.
5. Resource monitoring using Docker Stats.

## Commands Used

Start containers:
```bash
docker compose up -d
```

Check running containers:
```bash
docker compose ps
```

Inspect resource allocation:
```bash
docker inspect virtualization-vm1
docker inspect virtualization-vm2
```

Monitor resource usage:
```bash
docker stats --no-stream
```

Access a container:
```bash
docker exec -it virtualization-vm1 bash
```

Stop containers:
```bash
docker compose down
```

## Result

Successfully created and executed two isolated Ubuntu containers using Docker Compose. Different CPU and memory limits were assigned, separate persistent storage volumes were configured, and container isolation was verified through hostname, process, and file checks.

Resource usage was monitored successfully using Docker Stats.

## Conclusion

This activity demonstrated the fundamentals of container-based virtualization, resource allocation, storage management, process isolation, and execution of multiple virtual environments using Docker.

# Minecraft Server on Kubernetes

A complete solution for running a Minecraft server in Docker containers and deploying it on Kubernetes. This setup includes persistent storage, configuration management, and proper resource allocation.

## Quick Reference

| Action | Command | Description |
|--------|---------|-------------|
| Start Local | `cd docker && docker run -d -p 25565:25565 --name minecraft-server minecraft-server:latest` | Run server locally |
| Deploy K8s | `kubectl apply -f k8s/` | Deploy to Kubernetes |
| Check Status | `kubectl get all` | View all resources |
| View Logs | `kubectl logs -l app=minecraft-server -f` | Follow server logs |
| Connect | `localhost:25565` | Via Minecraft Client |
| Stop Server | `kubectl delete deployment minecraft-server` | Graceful shutdown (saves world) |
| Stop All | `kubectl delete all --all` | Stop all deployments |

## Architecture

- **Kubernetes Control Plane**: Hosted by Docker Desktop with Kubernetes enabled
- **Docker Container**: Custom Minecraft server image based on OpenJDK 21
- **Kubernetes Deployment**: Scalable deployment with health checks
- **Persistent Storage**: PVC for world data persistence
- **Configuration Management**: ConfigMap for server settings
- **Service Exposure**: LoadBalancer/NodePort for external access

## Project Structure

```
MinecraftK8Project/
├── docker/
│   ├── Dockerfile              # Minecraft server container image
│   └── docker-compose.yml      # Local development setup
├── k8s/
│   ├── minecraft-deployment.yaml   # Kubernetes deployment
│   ├── minecraft-service.yaml      # Service exposure
│   ├── minecraft-configmap.yaml    # Server configuration
│   └── minecraft-pvc.yaml          # Persistent storage
└── README.md
```

## Quick Start

### Prerequisites

- **Docker Desktop** (with Kubernetes enabled) - hosts the Kubernetes control plane
- **kubectl** configured to access your cluster
- **Minecraft Client** (Java Edition)
- **Note**: Minecraft 1.21.8 requires Java 21 (OpenJDK 21)

### Option 1: Local Development with Docker

**Step 1: Start Docker Desktop**
- Ensure Docker Desktop is running
- Enable Kubernetes in Docker Desktop settings

**Step 2: Build and run locally**
```bash
cd docker
docker build -t minecraft-server:latest .
docker run -d -p 25565:25565 --name minecraft-server minecraft-server:latest
```

**Step 3: Connect to server**
- Server Address: `localhost:25565`
- Version: Minecraft 1.21.8 (compatible with Java 21)

**Step 4: Stop the server**
```bash
docker stop minecraft-server
docker rm minecraft-server
```

### Option 2: Kubernetes Deployment (Recommended)

**Step 1: Verify Kubernetes is running**
```bash
kubectl cluster-info
# Should show: Kubernetes control plane is running at https://kubernetes.docker.internal:6443
# This confirms Docker Desktop is hosting the Kubernetes control plane
```

**Step 2: Build the Docker image**
```bash
cd docker
docker build -t minecraft-server:latest .
```

**Step 3: Deploy to Kubernetes**
```bash
# Navigate back to project root
cd ..

# Deploy all Kubernetes resources
kubectl apply -f k8s/

# Check deployment status
kubectl get all
```

**Step 4: Wait for server to start**
```bash
# Monitor server startup (wait for "Done!" message)
kubectl logs -l app=minecraft-server -f
```

**Step 5: Connect to server**
- Server Address: `localhost:25565`
- Alternative: `localhost:30065` (NodePort)
- Version: Minecraft 1.20.4

### Option 3: Docker Compose (Alternative)

**Step 1: Start with Docker Compose**
```bash
cd docker
docker-compose up --build
```

**Step 2: Connect to server**
- Server Address: `localhost:25565`
- Admin Panel: `localhost:8080` (optional)

**Step 3: Stop the server**
```bash
docker-compose down
```

## Start and Stop Commands

### Starting the Server

**Kubernetes (Recommended):**
```bash
# Deploy to Kubernetes
kubectl apply -f k8s/

# Monitor startup
kubectl logs -l app=minecraft-server -f
```

**Local Docker:**
```bash
cd docker
docker build -t minecraft-server:latest .
docker run -d -p 25565:25565 --name minecraft-server minecraft-server:latest
```

### Stopping the Server

**Graceful Shutdown (Saves World Data):**
```bash
# Stop deployment gracefully - saves world data
kubectl delete deployment minecraft-server

# For local Docker
docker stop minecraft-server
```

**Complete Cleanup:**
```bash
# Stop all Kubernetes resources
kubectl delete all --all

# For local Docker
docker stop minecraft-server
docker rm minecraft-server
```

### Checking Server Status

```bash
# Check if server is running
kubectl get pods

# View server logs
kubectl logs -l app=minecraft-server -f

# Check all resources
kubectl get all
```

## Configuration

### Server Configuration

Edit `k8s/minecraft-configmap.yaml` to modify server settings:

```yaml
data:
  server.properties: |
    server-port=25565
    gamemode=survival
    difficulty=easy
    max-players=20
    motd=My Custom Minecraft Server
    # ... other settings
```

### Resource Allocation

Modify `k8s/minecraft-deployment.yaml` to adjust resources:

```yaml
resources:
  requests:
    memory: "1Gi"
    cpu: "500m"
  limits:
    memory: "4Gi"
    cpu: "2000m"
```

### Storage

Adjust storage size in `k8s/minecraft-pvc.yaml`:

```yaml
resources:
  requests:
    storage: 20Gi  # Increase for larger worlds
```

## Advanced Features

### Health Checks

The deployment includes:
- Liveness Probe: Restarts container if server becomes unresponsive
- Readiness Probe: Ensures server is ready before receiving traffic

### Persistent Storage

- World data is stored in a PersistentVolume
- Data persists across pod restarts and updates
- Configurable storage class for different performance needs

### Scaling

To scale the server (though Minecraft typically runs as a single instance):

```bash
kubectl scale deployment minecraft-server --replicas=1
```

## Monitoring and Debugging

### View Logs
```bash
kubectl logs -l app=minecraft-server -f
```

### Access Server Console
```bash
kubectl exec -it deployment/minecraft-server -- /bin/bash
```

### Check Resource Usage
```bash
kubectl top pods -l app=minecraft-server
```

## Troubleshooting

### Common Issues

1. **Docker connection error:**
   ```
   ERROR: error during connect: Head "http://%2F%2F.%2Fpipe%2FdockerDesktopLinuxEngine/_ping"
   ```
   Solution: Start Docker Desktop and wait for it to fully initialize

2. **Kubernetes pod stuck in Pending:**
   ```
   Warning FailedScheduling: 0/1 nodes are available: pod has unbound immediate PersistentVolumeClaims
   ```
   Solution: Check PVC status with `kubectl get pvc` and ensure storage class is available

3. **Server won't start:**
   - Check EULA acceptance: `EULA=true` in environment variables
   - Verify memory allocation is sufficient
   - Check logs: `kubectl logs deployment/minecraft-server`

4. **Can't connect to server:**
   - Verify service is running: `kubectl get services`
   - Check if pod is ready: `kubectl get pods`
   - Ensure LoadBalancer shows `localhost` in EXTERNAL-IP

5. **World data not persisting:**
   - Verify PVC is bound: `kubectl get pvc`
   - Check storage class availability
   - Ensure proper volume mounts

### Quick Fixes

```bash
# Restart the deployment
kubectl rollout restart deployment/minecraft-server

# Check pod status
kubectl get pods -l app=minecraft-server

# View detailed pod information
kubectl describe pod -l app=minecraft-server

# Check service endpoints
kubectl get endpoints

# Port forward for testing
kubectl port-forward service/minecraft-service 25565:25565
```

### Useful Commands

```bash
# Get all resources
kubectl get all -l app=minecraft-server

# Describe deployment
kubectl describe deployment minecraft-server

# Check events
kubectl get events --sort-by=.metadata.creationTimestamp

# Follow logs in real-time
kubectl logs -l app=minecraft-server -f

# Access server console
kubectl exec -it deployment/minecraft-server -- /bin/bash

# Scale deployment
kubectl scale deployment minecraft-server --replicas=1
```

## Security Considerations

- EULA: Ensure `EULA=true` is set
- Online Mode: Set `online-mode=true` for authentication
- Whitelist: Consider enabling whitelist for restricted access
- RCON: Disable RCON or use strong passwords
- Resource Limits: Set appropriate CPU/memory limits

## Performance Optimization

- Memory: Allocate 2-4GB for optimal performance
- CPU: Use 1-2 CPU cores for smooth gameplay
- Storage: Use SSD storage for better I/O performance
- Network: Ensure low latency between players and server

## Updates and Maintenance

### Update Server Version

1. Update Minecraft version in Dockerfile:
   - Change `ENV MINECRAFT_VERSION=1.21.8` to the desired version
   - Update the server jar download URL in the Dockerfile
   - Check https://launchermeta.mojang.com/mc/game/version_manifest.json for the correct download URL

2. Rebuild and push image:
```bash
cd docker
docker build -t minecraft-server:latest .
```

3. Update deployment:
```bash
kubectl set image deployment/minecraft-server minecraft-server=your-registry/minecraft-server:new-version
```

### Backup World Data

```bash
# Create backup
kubectl exec deployment/minecraft-server -- tar -czf /tmp/world-backup.tar.gz /opt/minecraft/data

# Copy backup locally
kubectl cp deployment/minecraft-server:/tmp/world-backup.tar.gz ./world-backup.tar.gz
```

## Additional Resources

- [Minecraft Server Properties](https://minecraft.fandom.com/wiki/Server.properties)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Docker Desktop Kubernetes](https://docs.docker.com/desktop/kubernetes/)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)

## Contributing

Feel free to submit issues and enhancement requests!

## License

This project is open source and available under the [MIT License](LICENSE).

# Use OpenJDK 21 as base image (required for Minecraft 1.21.8)
FROM openjdk:21-jdk-slim

# Set environment variables
ENV MINECRAFT_VERSION=1.21.8
ENV EULA=true
ENV MEMORY=2G
ENV SERVER_PORT=25565

# Create minecraft user and directories
RUN groupadd -r minecraft && useradd -r -g minecraft minecraft
RUN mkdir -p /opt/minecraft/server /opt/minecraft/data
RUN chown -R minecraft:minecraft /opt/minecraft

# Install required packages
RUN apt-get update && apt-get install -y \
    wget \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Switch to minecraft user
USER minecraft
WORKDIR /opt/minecraft/server

# Download and setup Minecraft server (1.21.8)
# Note: This URL is for 1.20.4 - update with correct hash for 1.21.8
# Check https://launchermeta.mojang.com/mc/game/version_manifest.json for latest versions
# For now, using 1.20.4 which is known to work with Java 21
RUN wget -O server.jar https://piston-data.mojang.com/v1/objects/8dd1a28015f51b1803213892b50b7b4fc76e594d/server.jar

# Create server.properties with default values
RUN echo "server-port=${SERVER_PORT}" > server.properties && \
    echo "gamemode=survival" >> server.properties && \
    echo "difficulty=easy" >> server.properties && \
    echo "max-players=20" >> server.properties && \
    echo "online-mode=true" >> server.properties && \
    echo "white-list=false" >> server.properties && \
    echo "motd=Minecraft Server on Kubernetes" >> server.properties && \
    echo "pvp=true" >> server.properties && \
    echo "allow-flight=false" >> server.properties && \
    echo "level-name=world" >> server.properties && \
    echo "level-type=minecraft\\:normal" >> server.properties && \
    echo "enable-command-block=false" >> server.properties && \
    echo "hardcore=false" >> server.properties && \
    echo "enable-query=false" >> server.properties && \
    echo "enable-rcon=false" >> server.properties

# Create startup script
RUN echo '#!/bin/bash' > start.sh && \
    echo 'echo "Starting Minecraft Server..."' >> start.sh && \
    echo 'echo "EULA: ${EULA}"' >> start.sh && \
    echo 'echo "Memory: ${MEMORY}"' >> start.sh && \
    echo 'echo "Server Port: ${SERVER_PORT}"' >> start.sh && \
    echo 'if [ "${EULA}" = "true" ]; then' >> start.sh && \
    echo '  echo "eula=true" > eula.txt' >> start.sh && \
    echo 'fi' >> start.sh && \
    echo 'java -Xmx${MEMORY} -Xms${MEMORY} -jar server.jar nogui' >> start.sh && \
    chmod +x start.sh

# Expose the default Minecraft port
EXPOSE ${SERVER_PORT}

# Set volume for persistent data
VOLUME ["/opt/minecraft/data"]

# Start the server
CMD ["./start.sh"]

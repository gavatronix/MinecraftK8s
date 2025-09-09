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
RUN wget -O server.jar https://piston-data.mojang.com/v1/objects/6bce4ef400e4efaa63a13d5e6f6b500be969ef81/server.jar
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

# Create backup of server files (won't be overwritten by volume mounts)
RUN mkdir -p /opt/minecraft/server-backup && \
    cp /opt/minecraft/server/* /opt/minecraft/server-backup/

# Create startup script in a location that won't be overwritten by volume mounts
RUN echo '#!/bin/bash' > /opt/minecraft/start.sh && \
    echo 'echo "Starting Minecraft Server..."' >> /opt/minecraft/start.sh && \
    echo 'echo "EULA: ${EULA}"' >> /opt/minecraft/start.sh && \
    echo 'echo "Memory: ${MEMORY}"' >> /opt/minecraft/start.sh && \
    echo 'echo "Server Port: ${SERVER_PORT}"' >> /opt/minecraft/start.sh && \
    echo 'cd /opt/minecraft/server' >> /opt/minecraft/start.sh && \
    echo '# Copy server files if they dont exist (for first run)' >> /opt/minecraft/start.sh && \
    echo 'if [ ! -f server.jar ]; then' >> /opt/minecraft/start.sh && \
    echo '  echo "Copying server files to volume..."' >> /opt/minecraft/start.sh && \
    echo '  cp /opt/minecraft/server-backup/* .' >> /opt/minecraft/start.sh && \
    echo 'fi' >> /opt/minecraft/start.sh && \
    echo 'if [ "${EULA}" = "true" ]; then' >> /opt/minecraft/start.sh && \
    echo '  echo "eula=true" > eula.txt' >> /opt/minecraft/start.sh && \
    echo 'fi' >> /opt/minecraft/start.sh && \
    echo 'java -Xmx${MEMORY} -Xms${MEMORY} -jar server.jar nogui' >> /opt/minecraft/start.sh && \
    chmod +x /opt/minecraft/start.sh


# Expose the default Minecraft port
EXPOSE ${SERVER_PORT}

# Set volume for persistent data
VOLUME ["/opt/minecraft/data"]

# Start the server
CMD ["/opt/minecraft/start.sh"]

# gateway-service - Dockerfile
# Lightweight official Node.js LTS base image
FROM node:22-alpine

# Set the working directory inside the container
WORKDIR /usr/src/app

# Copy dependency manifests first to take advantage of layer caching
COPY package*.json ./

# Install production dependencies only
RUN npm install --omit=dev && npm cache clean --force

# Copy the application source code
COPY . .

# Run as the non-root 'node' user provided by the base image
USER node

# Port the service listens on
EXPOSE 3003

# Start the service
CMD ["node", "app.js"]

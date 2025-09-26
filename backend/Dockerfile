# Stage 1: Build stage
FROM node:20-alpine AS build

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install all dependencies (dev + prod)
RUN npm install

# Copy the rest of the backend code
COPY . .

# Optional: build step if using TypeScript or bundler
# RUN npm run build

# Stage 2: Production stage
FROM node:20-alpine AS production

WORKDIR /app

# Copy only production dependencies
COPY package*.json ./
RUN npm install --only=production

# Copy backend code from build stage
COPY --from=build /app ./

# Expose backend port
EXPOSE 5000

# Start the backend server
CMD ["node", "server.js"]

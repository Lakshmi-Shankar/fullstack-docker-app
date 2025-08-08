# backend/Dockerfile
FROM node:14-alpine

# Create app directory
WORKDIR /app

# Install dependencies
COPY package.json ./
RUN npm install

# Copy app files
COPY . .

# Expose backend port
EXPOSE 5000

# Start command
CMD ["npm", "start"]

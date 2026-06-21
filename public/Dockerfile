# Stage 1: Use an official lightweight Node.js image as the base
FROM node:18-alpine

# Stage 2: Set the working directory inside the container
WORKDIR /app

# Stage 3: Copy package.json files first (for better build caching)
COPY package*.json ./

# Stage 4: Install dependencies
RUN npm install

# Stage 5: Copy the rest of the application code into the container
COPY . .

# Stage 6: Tell Docker which port the app listens on
EXPOSE 3000

# Stage 7: Define the command that runs when the container starts
CMD ["node", "server.js"]
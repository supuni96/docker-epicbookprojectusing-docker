# Backend Dockerfile for EpicBook
FROM node:18-alpine

WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm install --production

# Copy app source
COPY . .

# The manual doc says app listens on 8080
ENV PORT=8080
EXPOSE 8080

CMD ["node", "server.js"]


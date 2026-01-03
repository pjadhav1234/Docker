# 1. Use Node official image
FROM node:18
# 2. Create app directory inside container
WORKDIR /app

# 3. Copy package.json first
COPY package.json .

# 4. Install dependencies (even if none now)
RUN npm install

# 5. Copy rest of the files
COPY .  /app 

# 6. Expose the port
EXPOSE 3000

# Set environment variable
ENV NAME docker-app

# 7. Command to run app
CMD ["npm", "start"]

FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

# Clean any cached/old installs and force fresh install
RUN npm cache clean --force \
    && rm -rf node_modules package-lock.json \
    && npm install --force

COPY . .

EXPOSE 3000
CMD ["npm", "start"]

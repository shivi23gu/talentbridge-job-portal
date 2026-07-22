FROM node:20-alpine

WORKDIR /app

# Install dependencies first (better layer caching)
COPY package*.json ./
RUN npm install --omit=dev

# Copy application source
COPY . .

# Directory where multer stores uploaded files (mounted as a volume via compose)
RUN mkdir -p uploads

EXPOSE 5000

CMD ["node", "server.js"]

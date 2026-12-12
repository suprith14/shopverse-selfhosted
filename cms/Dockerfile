
# Stage 1: Prepare CMS application
FROM node:24-bookworm-slim

WORKDIR /app

# Install required system dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    openssl \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Copy package definitions
COPY package*.json ./

# Install Node.js dependencies
RUN npm ci

# Copy CMS application source code
COPY . .

# Generate Prisma Client
RUN npm run build

# CMS application port
EXPOSE 4100

# Run database migrations, then start CMS
CMD ["sh", "-c", "npm run db:deploy && npm start"]

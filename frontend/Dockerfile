
# =====================================================
# Stage 1: Build Application
# =====================================================

FROM node:18-alpine AS builder

# Application metadata
LABEL stage="builder"
LABEL application="React Application"

# Set working directory
WORKDIR /app

# Copy dependency manifests for better layer caching
COPY package.json package-lock.json ./

# Install dependencies
RUN npm ci --prefer-offline

# Copy application source
COPY . .

# Build production application
RUN npm run build


# =====================================================
# Stage 2: Production Nginx Server
# =====================================================

FROM nginx:1.25-alpine AS production

# Image metadata
LABEL maintainer="DevOps Team"
LABEL application="React Application"
LABEL version="1.0"
LABEL environment="production"
LABEL technology="React, Node.js, Nginx"
LABEL org.opencontainers.image.title="React Application"
LABEL org.opencontainers.image.description="React application served through Nginx"

# Remove default Nginx content
RUN rm -rf /usr/share/nginx/html/*

# Copy custom Nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy production build from builder stage
COPY --from=builder /app/dist /usr/share/nginx/html

# Set working directory
WORKDIR /usr/share/nginx/html

# Expose HTTP port
EXPOSE 80

# Health check
HEALTHCHECK --interval=30s \
            --timeout=5s \
            --start-period=10s \
            --retries=3 \
            CMD wget -q -O /dev/null http://127.0.0.1/ || exit 1

# Start Nginx
CMD ["nginx", "-g", "daemon off;"]

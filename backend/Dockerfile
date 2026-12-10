
# =====================================================
# Stage 1: Install Dependencies
# =====================================================

FROM node:18-alpine AS builder

# Application metadata
LABEL stage="builder"
LABEL application="Node.js Backend"

# Set working directory
WORKDIR /app

# Copy package manifests
COPY package.json package-lock.json ./

# Install production dependencies
RUN npm ci --omit=dev --prefer-offline

# Copy application source
COPY . .


# =====================================================
# Stage 2: Production Runtime
# =====================================================

FROM node:18-alpine AS production

# Image metadata
LABEL maintainer="DevOps Team"
LABEL application="Node.js Backend Application"
LABEL version="1.0"
LABEL environment="production"
LABEL technology="Node.js"
LABEL org.opencontainers.image.title="Node.js Backend"
LABEL org.opencontainers.image.description="Production Node.js backend application"

# Set working directory
WORKDIR /app

# Set production environment
ENV NODE_ENV=production

# Create non-root user and group
RUN addgroup -S appgroup && \
    adduser -S appuser -G appgroup

# Copy application files from builder
COPY --from=builder --chown=appuser:appgroup /app /app

# Switch to non-root user
USER appuser

# Expose backend application port
EXPOSE 8080

# Container health check
HEALTHCHECK --interval=30s \
            --timeout=5s \
            --start-period=10s \
            --retries=3 \
            CMD node -e "require('http').get('http://127.0.0.1:8080/health', r => process.exit(r.statusCode === 200 ? 0 : 1)).on('error', () => process.exit(1))"

# Start Node.js application
CMD ["node", "server.js"]

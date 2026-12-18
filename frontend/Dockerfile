# ==============================================================================
# Stage 1: Build Angular 18 Production Bundle
# ==============================================================================
FROM node:22-alpine AS build

WORKDIR /build

# Copy package manifests first to leverage Docker dependency layer caching.
# Use npm ci when package-lock.json is present; fall back to npm install when absent.
COPY package*.json ./
RUN if [ -f package-lock.json ]; then \
        npm ci --no-audit --no-fund; \
    else \
        npm install --no-audit --no-fund; \
    fi

# Copy application source and run production build
COPY . .
RUN npm run build -- --configuration=production \
    && test -f /build/dist/food-ui/browser/index.html

# ==============================================================================
# Stage 2: Minimal Nginx Runtime
# ==============================================================================
FROM nginx:1.27-alpine AS runtime

# Remove default Nginx static assets and configuration
RUN rm -rf /usr/share/nginx/html/*

# Copy custom Nginx server configuration and compiled Angular browser bundle
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /build/dist/food-ui/browser /usr/share/nginx/html

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://127.0.0.1:80/ || exit 1

CMD ["nginx", "-g", "daemon off;"]

# ============================================
# Frontend Dockerfile — Production Ready
# Multi-stage: Node build + Nginx serve
# ============================================

# --- Stage 1: Build ---
FROM node:22-alpine@sha256:1314fb30ec37592d5845e5a160d522c0e680972aa534549940b8d73bde88481a AS builder

RUN apk upgrade --no-cache

WORKDIR /app

COPY package.json package-lock.json* ./
RUN npm ci --no-audit --no-fund

COPY . .

# Build-time API URL (nginx proxy'leyecegi icin /api yeterli)
ENV VITE_API_URL=/api
RUN npm run build

# --- Stage 2: Serve ---
FROM nginx:1.31-alpine@sha256:7fc0fb4af7bf006aeb31aea88069976060f8f0a0a86b667126742cc17f4e31ae

RUN apk upgrade --no-cache

# Custom nginx config + SPA guvenlik basliklari snippet'i (2026-10-08)
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY guvenlik_basliklari.conf /etc/nginx/snippets/guvenlik_basliklari.conf

# Copy built assets
COPY --from=builder /app/dist /usr/share/nginx/html

# Non-root user (nginx alpine bunu destekler)
RUN chown -R nginx:nginx /usr/share/nginx/html && \
    chown -R nginx:nginx /var/cache/nginx && \
    chown -R nginx:nginx /var/log/nginx && \
    touch /var/run/nginx.pid && \
    chown -R nginx:nginx /var/run/nginx.pid

EXPOSE 3000

USER nginx

CMD ["nginx", "-g", "daemon off;"]

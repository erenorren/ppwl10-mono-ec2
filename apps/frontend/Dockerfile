# Stage 1: build
FROM oven/bun:1 AS builder
WORKDIR /app

ARG VITE_BACKEND_URL
ENV VITE_BACKEND_URL=$VITE_BACKEND_URL

COPY package.json bun.lock ./
COPY apps/frontend/package.json ./apps/frontend/
COPY packages/shared/package.json ./packages/shared/

RUN bun install

COPY apps/frontend ./apps/frontend
COPY packages/shared ./packages/shared

WORKDIR /app/apps/frontend

RUN bun run build

# Stage 2: serve dengan nginx
FROM nginx:alpine
COPY --from=builder /app/apps/frontend/dist /usr/share/nginx/html
COPY apps/frontend/nginx.conf /etc/nginx/conf.d/default.conf

# Pastikan nginx berjalan di port 80 (bisa diubah ke 5173 jika perlu)
EXPOSE 80

CMD sh -c "echo '🦊 Frontend → http://100.53.182.9:5173' && nginx -g 'daemon off;'"

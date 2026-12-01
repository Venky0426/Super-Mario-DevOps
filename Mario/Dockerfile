FROM node:22-alpine AS builder
WORKDIR /app
RUN npm install -g typescript@1.6.2
COPY Source/ ./Source/
WORKDIR /app/Source
RUN tsc --target ES5 --out FullScreenMario.js FullScreenMario.ts
FROM nginx:alpine
COPY --from=builder /app/Source/ /usr/share/nginx/html/
EXPOSE 80

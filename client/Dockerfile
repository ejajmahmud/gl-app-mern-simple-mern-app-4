# ---------- Etapa 1: Build ----------
FROM node:18-alpine AS build
WORKDIR /app

# Instalamos pnpm globalmente
RUN npm install -g pnpm

COPY package*.json pnpm-lock.yaml* ./
RUN pnpm install

COPY . .
RUN pnpm run build

# ---------- Etapa 2: Servir con Nginx ----------
FROM nginx:alpine

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
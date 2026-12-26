# --- Build ---
FROM node:26-alpine AS build
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci
COPY . .
RUN npm run build

# --- Runtime: nginx sirve el build estático ---
FROM nginx:1.30-alpine AS runtime
# La imagen base tarda en recoger los parches de Alpine (busybox, openssl…): cada build los aplica.
RUN apk upgrade --no-cache
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
# El healthcheck vive en docker-compose.yml (la orquestación es su sitio),
# igual que en el servicio api. Imagen agnóstica del despliegue.

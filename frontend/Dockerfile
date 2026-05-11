# ETAPA 1: Desarrollo / Construcción

# Usamos Node en versión Alpine para instalar dependencias
# y construir la aplicación React + Vite.
FROM node:24-alpine AS desarrollo

# Definimos el directorio de trabajo dentro del contenedor.
WORKDIR /app

# Copiamos primero los archivos de dependencias.
# Esto permite aprovechar la caché de Docker.
COPY package*.json ./

# Instalamos las dependencias del frontend.
RUN npm install

# Copiamos el resto del código fuente del frontend.
COPY . .

# Construimos la aplicación para producción.
# Vite generará la carpeta dist/.
RUN npm run build


# ETAPA 2: Producción / Nginx

# Usamos nginx como servidor web para servir el frontend.
FROM nginx:alpine AS produccion

# Copiamos la configuración personalizada de nginx.
# Esta configuración permite servir React y redirigir /api hacia el backend.
COPY nginx/default.conf /etc/nginx/conf.d/default.conf

# Copiamos los archivos estáticos generados por Vite.
COPY --from=desarrollo /app/dist /usr/share/nginx/html

# Exponemos el puerto interno de nginx.
EXPOSE 80

# Ejecutamos nginx en primer plano.
CMD ["nginx", "-g", "daemon off;"]
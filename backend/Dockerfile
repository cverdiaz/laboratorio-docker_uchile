# ETAPA 1: Construcción del backend

# Usamos Node en versión Alpine porque es una imagen más liviana.
FROM node:24-alpine AS desarrollo

# Definimos el directorio de trabajo dentro del contenedor.
WORKDIR /app

# Copiamos primero los archivos de dependencias.
# Esto permite aprovechar la caché de Docker si el código cambia,
# pero las dependencias no.
COPY package*.json ./

# Instalamos todas las dependencias, incluidas las de desarrollo,
# porque NestJS necesita compilar TypeScript.
RUN npm install

# Copiamos los archivos de configuración necesarios para compilar.
COPY nest-cli.json ./
COPY tsconfig*.json ./

# Copiamos el código fuente del backend.
COPY src ./src

# Compilamos la aplicación NestJS.
# Esto genera la carpeta dist/.
RUN npm run build


# ETAPA 2: Imagen final de ejecución

# Esta imagen final será más liviana, porque solo tendrá lo necesario
# para ejecutar la aplicación ya compilada.
FROM node:24-alpine AS produccion

# Definimos el entorno como producción.
ENV NODE_ENV=production

# Definimos el directorio de trabajo.
WORKDIR /app

# Copiamos solo los archivos de dependencias.
COPY package*.json ./

# Instalamos únicamente dependencias de producción.
RUN npm install --omit=dev

# Copiamos desde la etapa desarrollo la aplicación compilada.
COPY --from=desarrollo /app/dist ./dist

# Exponemos el puerto usado por NestJS.
EXPOSE 3000

# Comando final para levantar el backend.
CMD ["node", "dist/main"]
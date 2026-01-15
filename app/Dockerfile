# Usamos una imagen base de Node LTS (Long Term Support)
FROM node:lts-alpine

# Creamos el usuario nodeapp y su grupo
# Alpine usa addgroup/adduser en lugar de useradd
RUN addgroup -S nodeapp && adduser -S nodeapp -G nodeapp

# Establecemos el directorio de trabajo
WORKDIR /opt/nodeapp/app

# Copiamos los archivos de dependencias primero (para aprovechar caché de Docker)
COPY package*.json ./

# Instalamos dependencias
RUN npm install

# Copiamos el resto del código de la aplicación
COPY . .

# Ajustamos permisos para que el usuario nodeapp sea dueño
RUN chown -R nodeapp:nodeapp /opt/nodeapp

# Cambiamos al usuario nodeapp (equivalente a sudo -u nodeapp)
USER nodeapp

# Exponemos el puerto 4200
EXPOSE 4200

# Comando de arranque
# IMPORTANTE: --host 0.0.0.0 es vital para que Docker escuche fuera del contenedor
CMD ["npm", "run", "start", "--", "--host", "0.0.0.0", "--port", "4200"]
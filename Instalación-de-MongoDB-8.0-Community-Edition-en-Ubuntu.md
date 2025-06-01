# Instalación de MongoDB 8.0 Community Edition en Ubuntu

## Paso 1:

Instalar dependencias necesarias (gnupg y curl)si no están ya instalados:

![image](https://github.com/user-attachments/assets/92a78477-dcc7-4060-8895-37ae95f66ac0)

## Paso 2:

Importar la clave pública GPG de MongoDB


![image](https://github.com/user-attachments/assets/0f1ac0c6-1b14-43b0-b34b-7975113fcda9)

## Paso 3:

Crear el archivo de repositorio, según tu versión de Ubuntu, ejecuta uno de los siguientes comandos:

Ubuntu 22.04

echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list

Ubuntu 24.04

echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list

## Paso 4:

Actualiza repositorios locales

![image](https://github.com/user-attachments/assets/a2bb0bbd-d02f-4e02-abf1-36cdb08c90b2)


## paso 5:

Instala MongoDB 8.0 con:

![image](https://github.com/user-attachments/assets/e4d169d4-1405-4432-a223-6717dcc16677)

## Paso 6:

Iniciar el servicio de MongoDB

![image](https://github.com/user-attachments/assets/75fdf4fe-850e-44c6-be64-2f3a40384e23)

Si recibes el error "Unit mongod.service not found", primero recarga los servicios:

![image](https://github.com/user-attachments/assets/c343ce6e-0f5f-41a4-a15f-ec7047920376)

## Paso 7:

Verificar que MongoDB está corriendo

![image](https://github.com/user-attachments/assets/0e784374-c65a-4ae1-a774-655a7d63cecd)

## Paso 8:

Habilitar MongoDB al iniciar el sistema

![image](https://github.com/user-attachments/assets/da0282c6-4c4d-450d-b242-d311ba49c768)

## Paso 9:

Conéctate con el shell de MongoDB:

![image](https://github.com/user-attachments/assets/36ea68dd-726f-41a2-882b-9fc21d2c472a)



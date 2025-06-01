# Instalación de MongoDB 8.0 Community Edition en Ubuntu

## Requisitos

Verifica tu versión de Ubuntu con:

![Captura de pantalla 2025-05-31 193607](https://github.com/user-attachments/assets/0daf1b49-726b-404c-988a-e2fd4afb0c0b)

Asegúrate de tener una versión LTS de 64 bits (x86_64 o ARM64): 24.04 (Noble), 22.04 (Jammy) o 20.04 (Focal).

## Paso 1:
Instalar dependencias necesarias (gnupg y curl)si no están ya instalados:

![image](https://github.com/user-attachments/assets/92a78477-dcc7-4060-8895-37ae95f66ac0)

## Paso 2:

Importar la clave pública GPG de MongoDB


![image](https://github.com/user-attachments/assets/0f1ac0c6-1b14-43b0-b34b-7975113fcda9)

Paso 3:

Crear el archivo de repositorio

Ubuntu 22.04

echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list

Ubuntu 24.04

echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list




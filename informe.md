# Práctica Servidor Web con Docker  
**WordPress + MySQL + phpMyAdmin con Docker Compose**

---

## 1. Título  
**Implementación de un servidor web basado en WordPress utilizando contenedores Docker y Docker Compose**

---

## 2. Tiempo de duración  
**120 minutos**  
Incluye la instalación, configuración, ejecución y pruebas de los contenedores.

---

## 3. Fundamentos  

Esta práctica tiene como propósito comprender el funcionamiento de contenedores mediante Docker y su orquestación con Docker Compose para implementar un servidor web real utilizando WordPress como CMS y MySQL como gestor de base de datos.  

Docker es una tecnología de virtualización ligera que permite empaquetar aplicaciones junto con todas sus dependencias dentro de contenedores aislados. Esto facilita la portabilidad, evita conflictos entre versiones y simplifica el despliegue de aplicaciones en cualquier entorno. A diferencia de las máquinas virtuales tradicionales, los contenedores comparten el kernel del sistema operativo, lo que los hace más rápidos, livianos y eficientes.

Por otro lado, Docker Compose es una herramienta que permite definir y ejecutar múltiples contenedores como una sola aplicación usando un archivo YAML. En esta práctica se utiliza para levantar simultáneamente tres servicios: WordPress, MySQL y phpMyAdmin. Cada servicio tiene configuradas sus variables de entorno, puertos de acceso, red interna y volúmenes persistentes.

WordPress es un sistema de gestión de contenido ampliamente usado para la creación de sitios web y blogs. Requiere una base de datos MySQL para almacenar publicaciones, usuarios y configuraciones. Por ello se implementa también un contenedor con MySQL y otro con phpMyAdmin, una herramienta gráfica para administrar la base de datos de forma más amigable.

El uso de una red interna en Docker permite que los contenedores se comuniquen entre sí usando únicamente sus nombres de servicio, sin exponer puertos innecesarios hacia el exterior. Además, el volumen configurado garantiza que la información almacenada en MySQL no se pierda aunque el contenedor se detenga o sea eliminado.

En conjunto, estos componentes permiten simular un entorno profesional de servidores web moderno y modular.  

**Ejemplo de arquitectura:**  

![Arquitectura Docker](https://i.imgur.com/7oS1tN0.png)  
_Figura 1-1. Diagrama de contenedores (máx. 800px)._

---

## 4. Conocimientos previos  

Para realizar esta práctica el estudiante debe conocer:

- Comandos básicos de Linux  
- Manejo de terminal (PowerShell, CMD o Bash)  
- Iniciar/Detener contenedores Docker  
- Navegación en carpetas  
- Manejo básico de un navegador web  
- Edición de archivos YAML  
- Conceptos fundamentales de servidores web

---

## 5. Objetivos a alcanzar  

- Implementar contenedores con WordPress utilizando Docker.  
- Implementar un contenedor de base de datos MySQL.  
- Administrar la base de datos mediante phpMyAdmin.  
- Manipular archivos de configuración en formato `docker-compose.yml`.  
- Crear redes y volúmenes para garantizar comunicación y persistencia.  
- Levantar toda la aplicación con un solo comando.  

---

## 6. Equipo necesario  

- Computador Windows / Linux / Mac  
- Docker Desktop o Docker Engine  
- Docker Compose versión 3.8 o superior  
- Editor de texto (VS Code recomendado)  
- Acceso a internet  
- Cuenta en Docker Hub (opcional)

---

## 7. Material de apoyo  

- Documentación oficial de Docker  
- Guía de la asignatura  
- Docker Cheat Sheet  
- Documentación de WordPress y MySQL  

---

## 8. Procedimiento  

### **Paso 1: Crear la carpeta del proyecto**  

mkdir practica-wordpress-docker
cd practica-wordpress-docker

### **Paso 2: Crear el archivo docker-compose.yml**

![Creando y editando el archivo YAML](creando-editando-yml.png)
_Figura 1-1. Creación y edición del archivo `docker-compose.yml`._

version: "3.8"

services:
  db:
    image: mysql:8.0
    container_name: mysql_wp
    restart: always
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpresspass
      MYSQL_ROOT_PASSWORD: rootpass
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - wp_network

  wordpress:
    image: wordpress:latest
    container_name: wordpress_app
    restart: always
    depends_on:
      - db
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpresspass
      WORDPRESS_DB_NAME: wordpress
    networks:
      - wp_network

  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    container_name: phpmyadmin_wp
    restart: always
    depends_on:
      - db
    ports:
      - "8081:80"
    environment:
      PMA_HOST: db
      PMA_USER: root
      PMA_PASSWORD: rootpass
    networks:
      - wp_network

volumes:
  db_data:

networks:
  wp_network:


### **Paso 3: Levantar los contenedores**
docker-compose up -d

![Levantando contenedores con Docker Compose](levantando-docker.png)
_Figura 1-2. Ejecución del comando `docker-compose up -d` para iniciar servicios._


### **Paso 4: Acceder a los servicios**

WordPress: http://localhost:8080

phpMyAdmin: http://localhost:8081


![Instalación inicial de WordPress](wordpress.png)
_Figura 1-3. Pantalla de configuración inicial de WordPress._

![Interfaz phpMyAdmin](phpMyAdmin.png)
_Figura 1-4. Acceso a la interfaz phpMyAdmin desde el navegador._


### 9. Resultado

Al final

Los tres contenedores se encuentren en ejecución.

Wor

phpMyAdmin permita visualizar la base de datos wordpress.

El volumen persista los datos aunque los contenedores se reinicien.

![Comprobación de contenedores](comprobacion-de-contenedores.png)
_Figura 1-5. Comprobación del estado de los contenedores con `docker ps`._




### 10. Bibliografia

Docker Inc. (2023). Docker Dohttps ://do

Fundación WordPress. (2023). WordPrehttps ://wordpress

Oracle MySQL. (2023). MySQLhttps ://d
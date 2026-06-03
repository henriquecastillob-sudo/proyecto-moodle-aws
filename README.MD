# Sistema LMS Moodle en AWS EC2

Este repositorio contiene la configuración y documentación de la arquitectura utilizada para desplegar una plataforma educativa Moodle en la nube de AWS.

## 🛠️ Stack Tecnológico
- **Infraestructura:** AWS EC2 (Ubuntu Server 24.04 LTS)
- **Servidor Web:** Apache2
- **Base de Datos:** MariaDB
- **Entorno de Ejecución:** PHP 8.3

## ⚙️ Optimizaciones Aplicadas
- Configuración de variables de entorno en `php.ini` (`max_input_vars = 5000`).
- Integración de almacenamiento de datos seguro en `/var/www/moodledata`.

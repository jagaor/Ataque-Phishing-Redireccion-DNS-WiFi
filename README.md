# Taller de Hacking Ético: Redirección de URL y Captura de Credenciales

## 📝 Descripción General
Este proyecto forma parte del módulo de "Hacking Ético" y tiene como objetivo demostrar, en un entorno de laboratorio controlado, cómo los atacantes pueden manipular la resolución de nombres de red para redirigir a los usuarios hacia sitios web fraudulentos. A través de la configuración de un Punto de Acceso Falso (Rogue AP) y técnicas de envenenamiento DNS (DNS Spoofing), se ilustra el ciclo completo de un ataque de Phishing dirigido a la captura de credenciales.

## 🎯 Objetivos del Proyecto
* Configurar un adaptador de red inalámbrico externo en una máquina virtual para emitir una red WiFi maliciosa.
* Implementar un servidor DNS local configurado para resolver dominios legítimos hacia una dirección IP controlada por el atacante.
* Clonar un portal cautivo o página de inicio de sesión para engañar a las víctimas (Ingeniería Social).
* Capturar, registrar y analizar las peticiones HTTP (método POST) para extraer credenciales de acceso en texto plano.
* Comprender las limitaciones técnicas de interceptar tráfico cifrado (HTTPS) frente al tráfico no cifrado (HTTP) en ataques de intermediario (MitM).

## 🛠️ Tecnologías y Herramientas
* **Sistema Operativo**: Kali Linux (Máquina Virtual).
* **Hardware**: Adaptador de red WiFi USB (con soporte para modo monitor e inyección de paquetes).
* **Servicios de Red**: Servidor DNS (dnsmasq u homólogos) y Servidor Web (Apache/PHP) para alojar el portal clonado.
* **Técnicas**: Rogue Access Point, DNS Spoofing, Phishing.

## ⚙️ Detalles de Implementación Destacados
* **Despliegue del Entorno WiFi**: Se configuró la máquina virtual para tomar el control de una tarjeta de red inalámbrica USB, levantando un punto de acceso abierto que simula ser una red legítima o pública para atraer a las víctimas.
* **Redirección Forzada (DNS Spoofing)**: Se manipuló la resolución de nombres para que, cuando el usuario conectado intentase navegar a un sitio web específico, la consulta DNS lo redirigiera a la dirección IP del servidor web local alojado en la máquina del atacante.
* **Captura de Credenciales**: El servidor web malicioso fue configurado para procesar los formularios de inicio de sesión de las víctimas. Los datos introducidos fueron interceptados y volcados en un archivo de texto local (`/tmp/credenciales.txt`), demostrando la vulnerabilidad de las transmisiones no cifradas.
* **Limitaciones Criptográficas**: Durante la prueba, se evidenció que la clonación directa de dominios bajo HTTPS presenta advertencias de seguridad insalvables en navegadores modernos debido a la falta de un certificado firmado por una Autoridad Certificadora (CA) confiable, razón por la cual el ejercicio se demostró utilizando el protocolo HTTP.

## 📄 Documentación Completa
Para revisar el procedimiento técnico paso a paso, los comandos ejecutados en la terminal para levantar el servidor y visualizar las evidencias de las contraseñas capturadas en los logs, puedes consultar la memoria completa del taller:

👉 [Enlace al Informe Técnico en Google Drive](https://docs.google.com/document/d/18uUxOdJ-8hbh0K4Gkwq2tqbkoJV9RjlZ9TnQ76N8NJs/edit?usp=sharing)

## ⚠️ Aviso Legal / Ética
*Este taller se ha realizado en un entorno de laboratorio estrictamente controlado y con dispositivos propios. Las técnicas de interceptación de red y phishing demostradas tienen fines puramente académicos y de concienciación sobre ciberseguridad. Su uso fuera de un entorno autorizado es ilegal.*

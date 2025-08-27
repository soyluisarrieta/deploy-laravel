# Desplegar proyecto de Laravel con Hostinger + SSH

Fuente: https://youtu.be/dpJDV25tptw  

Este documento resume los pasos para desplegar una aplicación **Laravel** en un hosting compartido (Hostinger) con dominio y certificado SSL.

## 🚀 Pasos de despliegue

1. **Descargar cliente SSH PuTTY:**
    - Ingresar a la [documentación oficial de PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html).
    - Descargar el instalador según el sistema operativo y la arquitectura de bits. Para Windows 64 bits, descárguelo aquí:
       <img alt="Página web de descarga de PuTTY" src="https://github.com/user-attachments/assets/c9412740-8ee6-4dd3-a8d6-3c292a4a965a" />
    - Mientras se descarga, continúe con los siguientes pasos.

2. **Crear sitio web:**
    - Adquirir un dominio o crear un subdominio.
    - En el menú lateral, ingresar en "Lista de sitios web".
    - Añadir un sitio web y configurarlo como PHP/HTML vacío.
    - Ingresar al sitio web para comprobar que fue configurado; debería verse algo como esto:
       <img alt="Página por defecto que genera Hostinger" src="https://github.com/user-attachments/assets/11ebc387-d934-449c-9800-99fa9bde7f30" />
    - (Opcional) Este es un buen momento para instalar un certificado SSL en el dominio.
   
3. **Configurar versión de PHP:**
    - En el menú lateral, ingresar en "Lista de sitios web".
    - Buscar el dominio o subdominio creado.
    - Presionar en "Tablero".
    - Desplegar la pestaña "Avanzado".
    - Ingresar en "Configuración PHP".
    - Seleccionar la versión necesaria (se recomienda la más actualizada).
    - Presionar en "Actualizar".

4. **Habilitar acceso SSH:**
    - Dentro del tablero, desplegar nuevamente la pestaña "Avanzado".
    - Ingresar en "Acceso SSH".
    - Verificar que el "Estado de SSH" se encuentre activado.
    - En la sección de "Detalles de SSH", presionar en "Cambiar" la contraseña.
    - Ingresar una nueva contraseña válida para conectar vía SSH.

5. **Ingresar al servidor vía SSH:**
    - Una vez descargado PuTTY, ejecutar el instalador, continuar con las configuraciones predeterminadas y abrir PuTTY.
    - En el panel de acceso SSH de Hostinger, en "Detalles de SSH", se encuentran las credenciales necesarias para PuTTY. Rellenar de la siguiente manera:
        - IP = "Host Name (or IP address)"
        - Puerto = Port
        - Presionar en "Open" en PuTTY.
    - Se debe abrir una terminal como la siguiente:
       <img alt="Terminal que dice Login as" src="https://github.com/user-attachments/assets/b594e689-44d2-40a3-8101-d207d35ddfe2" />
       - Para "Login as:", ingresar el "Nombre de usuario" que aparece en los "Detalles SSH" y presionar Enter.
       - Para "Password:", ingresar la contraseña que creó anteriormente y presionar Enter.
       - Si todo se realizó correctamente, aparecerá el logo de Hostinger indicando que la conexión fue exitosa:
          <img alt="Logo Hostinger en ASCII" src="https://github.com/user-attachments/assets/911292a0-a7d4-4706-89a4-a5b535b97b59" />   
          En este documento, revise la sección [Comandos útiles](#-comandos-útiles) para conocer algunas acciones básicas.

> [!NOTE]  
> No pude seguir documentando el proceso debido a que ya tengo todo instalado y configurado.  
> A continuación, dejo las marcas de tiempo clave del video:
> - [06:49](https://youtu.be/dpJDV25tptw?t=410) - Limpiar el repositorio  
> - [07:32](https://youtu.be/dpJDV25tptw?t=452) - Instalar Composer 2  
> - [08:47](https://youtu.be/dpJDV25tptw?t=527) - Clonar repositorio de GitHub  
> - [09:11](https://youtu.be/dpJDV25tptw?t=551) - Configurar versión de Composer  
> - [09:50](https://youtu.be/dpJDV25tptw?t=590) - Instalar dependencias y configurar proyecto  
> - [10:42](https://youtu.be/dpJDV25tptw?t=642) - Crear enlace simbólico de la carpeta `public`  
> - [11:17](https://youtu.be/dpJDV25tptw?t=677) - Crear y configurar base de datos

6. **Desplegar build: (sólo starter kit Laravel+React)**
    - Crear y configurar `.env.production` principalmente en: APP_HOST, "https" en APP_URL, VITE_FACEBOOK_APP_ID y VITE_INSTAGRAM_APP_ID
    - Generar build del frontend con vite: `npm run build`
    - En Hostinger, dentro del tablero, ingresar a "Vista general".
    - Presionar en "Administrador de archivos".
    - Ingresar a la carpeta "public".
    - Presionar en el botón de flecha arriba para subir la carpeta "build" que se generó en "public".

## 📔 Comandos útiles

||Comando|Descripción|
|-|-|-|
|01|`ls -la`|Ver directorios detalladamente.|
|02|`cd <name-dir>`|Ingresar a un directorio.|
|03|`cd ..`|Retroceder un directorio.|
|04|`cd ~`|Ir al directorio raíz.|
|05|`mkdir <name-dir>`|Crear un directorio.|
|06|`rm -rf <name-dir>`|❗Eliminar un directorio.|
|07|`pwd`|Ver el directorio actual.|
|08|`mv <name-dir1> <name-dir2>`|Mover de origen (dir1) a destino (dir2).|
|09|`cp <name-file> <new-name>`|Duplicar un archivo con otro nombre.|
|10|`vim <name-file>`|Abrir un archivo con el editor Vim.|
|11|Atajo: `Shift` + `zz`|Salir y guardar en Vim.|
|12|Atajo: `Shift` + `zq`|Salir sin guardar en Vim.|
|13|Atajo: `i`|Activar modo de edición en Vim.|
|14|Atajo: `Esc`|Salir de cualquier modo activo en Vim.|
|15|Seleccionar con el mouse|Copiar al portapapeles lo seleccionado.|
|16|Clic derecho del mouse|Pegar lo que hay en el portapapeles.|

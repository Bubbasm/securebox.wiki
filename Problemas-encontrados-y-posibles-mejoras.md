# Introducción

En esta sección presentamos los problemas más relevantes que nos hemos encontrado durante el desarrollo de la práctica, junto con la solución que les hemos dado.

# Problemas encontrados

### Autenticación del usuario
Encontramos un caso problemático donde un actor malicioso con acceso al ordenador del usuario podría modificar la información de algún contenedor, dejándolo inutilizable y sin que dicho usuario se diera cuenta.

#### Solución
Decidimos que era necesario crear un [MAC](https://es.wikipedia.org/wiki/C%C3%B3digo_de_autenticaci%C3%B3n_de_mensaje) (código de autenticación de mensaje, o _message authentication code_ en inglés) para comprobar la integridad de los contenedores antes de descifrarlos. Este método funciona ya que el MAC es una firma digital pero con claves simétricas, y el actor malicioso no puede recrear el MAC de los datos modificados puesto que no dispone de la clave. En este caso hemos optado por usar [HMAC](https://es.wikipedia.org/wiki/HMAC), puesto que podemos verificar tanto la integridad de los datos como la autenticación del usuario.


### Copia de seguridad en la nube: credenciales de la API
La API de Google que controla la comunicación con Google Drive requiere de la generación de unas credenciales en Google Cloud Console. En concreto, tal y como se especifica en la [guía](https://developers.google.com/drive/api/quickstart/python):
> To authenticate end users and access user data in your app, you need to create one or more OAuth 2.0 Client IDs.

El problema surge a la hora de compartir estas credenciales en el repositorio, ya que contienen los parámetros `client_id` y `client_secret`. Con estos parámetros, cualquiera podría usar las APIs configuradas en nuestro proyecto haciéndose pasar por nuestra aplicación. Esto puede ser problemático sobre todo si las APIs que se utilizan son de pago, ya que el cargo iría a cargo del propietario de la cuenta asociada a esas credenciales.

#### Solución
En un principio habíamos considerado subir un archivo `credentials.json` que contuviese las credenciales necesarias, ya que a este repositorio sólo tenemos acceso los desarrolladores y el profesor. Aún así, decidimos añadirle un paso al proceso: en vez de subir las credenciales en texto plano, se incluyen en el _vault_ de prueba del repositorio, en el contenedor con ID -1. De esta forma, además de evitar tener las credenciales en texto plano en el repositorio, también se evita tenerlas en texto plano en el propio disco. 

Este mecanismo se ha utilizado también para guardar en el contenedor con ID -2 el token de usuario (generado tras hacer _login_ en el navegador).

Estos contenedores no son accesibles mediante la GUI/TUI, evitando así que el usuario los modifique sin querer.

# Posibles mejoras

- Incluir la posibilidad de editar la configuración desde la CLI/TUI/GUI, en lugar de tener que editar directamente el archivo de configuración.
- Dar opción al usuario de descargar la _backup_ de Google Drive si se detecta que hay algún fallo en la integridad, en lugar de tener que hacerlo manualmente con la CLI.
- Añadir opción para vaciar completamente la _vault_ y dejar la configuración con los valores por defecto.



<br>

---
<b>[Página principal](home) |  [Siguiente sección](Conclusiones)

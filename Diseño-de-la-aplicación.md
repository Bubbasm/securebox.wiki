# Especificación de Requisitos Software

Aquí se incluyen los requisitos básicos que creemos que debía seguir el proyecto.

## Funcionales

- La aplicación deberá autenticar al usuario y cifrar y autenticar la BD de secretos.
- El usuario podrá autenticarse en la aplicación, utilizando su master password.
- La aplicación deberá soportar el almacenamiento de la BD en una nube, tipo Google Drive.
  - La aplicación deberá soportar la recuperación de la BD desde dicha nube, en caso de pérdida de la BD local.
- Entre otras, las operaciones básicas que debe soportar el sistema son las siguientes:
  - Crear, editar o borrar contenedores.
  - Visualizar el contenido de un contenedor desde la línea de comandos.
  - Configurar los parámetros necesarios para almacenamiento de la BD en la nube.

## No funcionales

### Implementación y mantenibilidad

- La aplicación deberá implementarse en Python.
- El código seguirá el estándar PEP 8.
- El código estará correctamente estructurado (orientado a objetos) y comentado.

### Seguridad

- La BD permanecerá cifrada en disco en todo momento.
- El diseño de la BD debe hacerse de forma que sea resistente a todo tipo de ataques de fuerza bruta offline.
- La autenticidad de la BD debe ser comprobada en cada ejecución.

# Diseño

Como ya se ha mencionado, hemos seguido el patrón de desarrollo Modelo-Vista-Controlador (MVC) para la realización de este proyecto. Además, el modelo que hemos seguido es orientado a objetos. A continuación se ilustra el modelo en detalle:

![diagrama de clases](https://git.eps.uam.es/ciber/2324/2472/07/securebox/-/raw/6528282003cb675c85115c628b621e0a04425532/diagrams/models_class_diagram.png)

Al seguir el patrón MVC hemos podido implementar múltiples vistas, correspondientes a una GUI (graphical user interface), una TUI (terminal user interface) y una CLI (command line interface). Los controladores correspondientes a cada interfaz se encuentran en el archivo principal, `securebox.py`, y heredan de una clase `Application` abstracta. A continuación podemos ver la jerarquía de clases:

![jerarquía de controladores](https://git.eps.uam.es/ciber/2324/2472/07/securebox/-/raw/6528282003cb675c85115c628b621e0a04425532/diagrams/others_class_diagram.png)

# Base de datos

Para mantener la simplicidad en la implementación hemos decidido utilizar como base de datos un simple archivo en formato json.

## Cifrado de datos

Para cifrar los datos de forma efectiva hemos utilizado claves simétricas [AES256](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard). Hemos decidido cifrar los datos de cada contenedor con claves distintas. Para ello utilizamos la clase definida como `SymmetricKey`, que nos proporciona una cadena de bytes aleatoria para la generación de la clave, llamada _salt_. Esta _salt_ la utilizamos para generar la clave simétrica AES. Para ello utilizamos el algoritmo de generación de claves basadas en contraseñas [PBKDF2](https://en.wikipedia.org/wiki/PBKDF2). Además, para el cifrado como tal de la información, generamos un vector de inicialización aleatorio _iv_ para luego poder utilizar AES en modo [CBC](https://www.educative.io/answers/what-is-cbc). Ambas cadenas de bytes aleatorias son públicas, y no proporcionan información alguna de la clave utilizada para cifrar/descifrar el contenido, y por tanto no se puede extraer información de ellas.

### Resistencia a ataques de fuerza bruta

En caso de querer aplicar un ataque de fuerza bruta, el atacante tendría dos posibles vectores de ataque.

1. **Fuerza bruta de claves AES**: La seguridad ante este método nos la proporciona el propio algoritmo de cifrado. Como hemos utilizado la variante más segura, con claves de 256 bits, se estima que el tiempo requerido sería de [10^32 años](https://www.ubiqsecurity.com/128bit-or-256bit-encryption-which-to-use/).
2. **Fuerza bruta de la contraseña**: Aunque el algoritmo de generación de claves basados en contraseñas genere una clave AES no predecible, la seguridad de los datos dependerá de la contraseña utilizada. Es común no utilizar contraseñas altamente seguras, o incluso contraseñas muy comunes como "password". Si se utilizan contraseñas de menor tamaño que 32 caractéres, teóricamente el subespacio de posibles claves generadas tiene menos elementos que una clave AES256 aleatoria. Sin embargo, este método tampoco sería viable para un atacante, puesto que la generación de claves es relativamente costosa (decenas de milisegundos en un ordenador de sobremesa con un procesador Ryzen 5 5600X). Se estima que la cantidad de claves posibles con una contraseña alfanumérica de 20 caracteres es [2^103.4](https://security.stackexchange.com/questions/61346/how-long-would-it-take-to-bruteforce-an-aes-128-protected-pdf-knowing-the-key-is).

### Formato de los datos

A continuación vemos un ejemplo de la estructura del _vault_ en disco:

```json
{
    "containers": {
        "0": {
            "ciphertext": "lvEbF3S71Lqo2wXNqFrVUEEtvXb9qkO4ktudrICDMm+NiyqnAfN+7hLZ0z5BSDHSfkGYrvNo37HAkMaXLomGZCCXFD19N0uKXNO1ZZR75+goc8NDo8J1qyBKUsFMjapLJYBVsx+VGl/UBmA6yPP+ON+Ag9hVV5dIrI9dZP+kvFE=",
            "mac": "69420f8e7d1470d9a5030a13ad1475a0deb035f145edc60bf814c2a7e9032151",
            "key": {
                "salt": "pItiJIsQDb2jpLJwKxyh2JpuGvua/hJA0Pf+mMFsxPU=",
                "iv": "gey9rxlJmeml/XQnu670xg=="
            }
        },
        ...
    },
    "key": {
        "salt": "UfxGJAzjeSZZKAfk+3oD4DQ7uNrys/eQ7s3/TKEX1Mo=",
        "iv": "Kbo3e0sNYUIb9G4AThM/Fg=="
    },
    "mac": "13e734e9070728eda32f7ba12d214e84c6a19f3d25e5f6e99261f71464b455f2"
}
```

Nuestra implementación del guardado de datos cifrados en el archivo consiste en tener presente el `id` de un contenedor, que tiene asociada la información del nombre y el contenido cifrados, junto a los valores de la clave utilizada para el cifrado simétrico y también una [MAC](https://en.wikipedia.org/wiki/Message_authentication_code), que nos permite verificar la integridad del contenedor en particular. El campo `ciphertext` consiste en el cifrado del diccionario `{"name": "...", "data": ""}`. Tras ser cifrados los datos, los codificamos en base64 para su guardado en formato json en un archivo. De igual forma, los campos de la clave simétrica, al ser cadenas de bytes, se codifican en base64 para su guardado.

La decisión de mantener el `id` público ha sido por una cuestión de comodidad y eficiencia al descifrar contenedores específicos. Se ofrece una opción por línea de comandos que permite visualizar el contenido de un contenedor, mediante `--view <container-id>`. Al usar esta opción, el programa busca en el archivo directamente por el identificador especificado, sin tener que descifrar todo el vault.

## Autenticación e integridad

Para garantizar la integridad de cada contenedor guardamos su MAC, que tiene en consideración el `id` del contenedor y el `ciphertext` y utiliza la clave AES propiamente utilizada para cifrar los datos para "firmar" el mensaje. El proceso de descifrado genera la clave en base a la _salt_ y la contraseña introducida. Tanto si la _salt_ se modifica o si la contraseña es incorrecta, la clave AES generada será incorrecta. Esto se detectará al comparar el MAC que está descrito en el archivo con el MAC que se computa con los datos y la clave. De esta forma, el MAC computado también se verá modificado si se cambia algo tanto en el campo `id` o en el `ciphertext`. Por último, aunque un atacante modifique el MAC para forzar que esta comprobación sea correcta, al utilizar una clave distinta de la real, el descifrado de los datos no será exitoso.

Por el proceso descrito anteriormente, esta implementación también nos proporciona autenticación del usuario, ya que únicamente con la contraseña correcta se puede descifrar los datos correctamente.

Sin embargo, un atacante podría tener la intención maliciosa de únicamente borrar algún contenedor, para hacer la información accesible. Para ello comprobamos también la integridad de la vault completa. Conseguimos esto calculando la MAC del mensaje compuesto por una cadena de caracteres que representa el contenedor. Hemos optado por usar la propia MAC del contenedor como dicha cadena representativa del contenedor. De esta forma, si al leer la base de datos completa falta algún contenedor, la MAC computada será distinta, y la verificación de la integridad del vault completo fallará.

Con este proceso conseguimos también la autenticación del usuario por la misma razón descrita antes.

---

[**Página principal**](home) | [**Siguiente sección**](Problemas%20encontrados%20y%20posibles%20mejoras)

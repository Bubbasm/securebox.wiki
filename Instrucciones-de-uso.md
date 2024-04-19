[[_TOC_]]

# Requisitos previos

## Python
- `python >= 3.9` con los siguientes módulos:
  - `pycryptodome`
  - `pyfiglet`
  - `py_curses_editor`
  - `google-api-python-client` 
  - `google-auth-httplib2`
  - `google-auth-oauthlib`
  - `xdg-base-dirs`

Estos módulos se pueden instalar fácilmente con el siguiente comando:
```sh
$ pip install -r requirements.txt
```

## Permisos
Como requisito adicional, será necesario poder modificar el directorio `$HOME/.config/securebox/` y `$HOME/.local/share/securebox/`, ya que se utilizarán ambos directorios para guardar diferentes archivos de la aplicación (siguiendo la especificación [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-0.6.html)).


# Cómo ejecutar el programa

Una vez instalados los módulos necesarios, bastará con ejecutar el siguiente comando:

```sh
$ python src/securebox.py
```

## Argumentos del programa

Para que la aplicación pueda realizar alguna funcionalidad, será necesario pasarle los argumentos de entrada correspondientes. Todos los argumentos están descritos en la ayuda de la propia aplicación:

```sh
$ python src/securebox.py --help
usage: securebox.py [--tui | --gui]
                    (--create | --view CONTAINER_ID | --edit CONTAINER_ID | --delete CONTAINER_ID | --verify-integrity | --upload | --download | --change-password | --regenerate-keys | --set-credentials FILE | --sign-out | --print-paths | -h)
                    [--name NAME] [--text TEXT]

SecureBox: a local password manager written in python.

Application mode:
  Run the TUI/GUI versions instead of the default CLI. If these are provided any other arguments will be ignored.

  --tui                 run the application in text mode
  --gui                 run the application in graphical mode

CLI Options:
  --create              create new container (see --name/--text options below)
  --view CONTAINER_ID   view container contents (full vault integrity not verified)
  --edit CONTAINER_ID   edit container (see --name/--text options below)
  --delete CONTAINER_ID
                        delete container
  --verify-integrity    verify the integrity of the vault
  --upload              upload backup to the cloud (see --set-credentials)
  --download            download backup from the cloud (see --set-credentials)
  --change-password     change the master password of the vault
  --regenerate-keys     regenerate all derived keys
  --set-credentials FILE
                        set Google Cloud credentials (OAuth 2.0) for backups
  --sign-out            remove the token associated to your personal Google account (not the Google Cloud credentials)
  --print-paths         print the paths of the save file and the configuration file
  -v, --version         print version and exit
  -h, --help            print help message and exit

Options for --create, --edit:
  --name NAME           Name for the container
  --text TEXT           Text for the container
```

Los argumentos principales son `--tui` y `--gui`, que permiten interactuar con la aplicación en un modo más _user-friendly_. Si no se provee ninguno de estos argumentos, entonces la aplicación funcionará en modo CLI (por línea de comandos), y las operaciones deberán especificarse entonces con los argumentos que se mencionan en la ayuda.


# Configuración de usuario

Algunos parámetros de la aplicación pueden ser controlados editando el archivo de configuración. Dicho archivo se crea en la primera ejecución de la aplicación con el siguiente contenido:
```
[securebox]
SAVE_FOLDER = /home/user/.local/share/securebox
AUTO_UPLOAD = False
```

Como se ha mencionado antes, la aplicación sigue la especificación de XDG para guardar los archivos. Si el usuario desea que la base de datos con el contenido cifrado se guarde en una ruta en específico, basta con editar el parámetro `SAVE_FOLDER` de la configuración.

Por otra parte, el parámetro `AUTO_UPLOAD` controla la subida automática de una copia de seguridad de la base de datos a Google Drive (únicamente en los modos TUI y GUI; en CLI se puede realizar con el argumento `--upload`). Si el parámetro `AUTO_UPLOAD` es `True`, la aplicación intenta subir la copia de seguridad a la nube al finalizar la ejecución de la aplicación. 

## Configurando Google Drive
Para poder utilizar las opciones `--upload`, `--download` de la CLI, o la subida automática de la TUI/GUI, será necesario configurar la aplicación con las credenciales OAuth 2.0 de Google Console.

Para conseguir dichas credenciales, basta con seguir la [guía que proporciona Google](https://developers.google.com/drive/api/quickstart/python) y en el paso [Configure the OAuth consent screen](https://developers.google.com/drive/api/quickstart/python#configure_the_oauth_consent_screen) seleccionar el permiso `.../auth/drive.file`.

Una vez tengamos las credenciales de la aplicación (en un archivo como `credentials.json`), podemos añadirlas a la aplicación con el siguiente comando:
```sh
$ python securebox.py --set-credentials credentials.json
```

---
<b>[Página principal](home) |  [Siguiente sección](Organización del proyecto)

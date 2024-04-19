[[_TOC_]]

# Estructura del proyecto
El proyecto consta de los siguientes archivos:
```
.
├── LICENSE
├── README.md
├── coverage.txt
├── requirements.txt
├── src
│   ├── imgs/
│   ├── config.py
│   ├── interface.py
│   ├── models.py
│   └── securebox.py
└── tests
    └── test_models.py
```

Adicionalmente, la aplicación crea dos archivos al ejecutarse. El primero es `securebox.json`, que contiene el volcado de datos que se han guardado en la _vault_, además de los datos necesarios para realizar el cifrado y la verificación de la integridad. El segundo archivo es `securebox.conf`, que contiene la configuración personal del usuario para la aplicación.

La ruta en la que se guardan estos dos archivos sigue el convenio [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-0.6.html). Esto significa que por defecto los archivos se guardarán en `~/.local/share/securebox/securebox.json` y en `~/.config/securebox/securebox.conf`.

# Reparto de funcionalidades
Cada uno de los archivos `.py` se encarga de una parte diferente de la práctica. Como veremos ahora, se ha seguido un patrón de diseño del estilo Modelo-Vista-Controlador (MVC).

### Modelo
El archivo `models.py` contiene las clases relativas a los modelos de la aplicación. En este caso serían `SymmetricKey`, `Vault` y `Container`. También contiene la clase auxiliar `GDrive`.

#### Test unitarios de los modelos
El archivo `test_models.py` contiene los test unitarios de los modelos de la aplicación, con un coverage mayor del 90%. Los resultados de la ejecución de coverage pueden verse en `coverage.txt`.

### Vista
El archivo `interface.py` es el que contiene las funcionalidades necesarias para hacer funcionar la TUI. Toda esta funcionalidad está agrupada en la clase `TUI`, que actúa como _wrapper_ de la librería `pycurses`. Cabe destacar que no hay clase correspondiente a la GUI ya que todo el código necesario para dicha funcionalidad se encuentra ya implementado en la librería  `tkinter`.

### Controlador
La lógica de la aplicación está implementada principalmente en el archivo `securebox.py`. El patrón de diseño MVC nos ha permitido implementar tres modos de ejecución distintos (CLI, TUI y GUI) sin necesidad de cambiar la implementación de los modelos. Cada uno de estos modos de ejecución va asociado a su clase correspondiente: `CLIApplication`, `TUIApplication` y `GUIApplication`. Todas estas clases heredan de la clase abstracta `Application`. A continuación podemos ver la jerarquía de clases:

![jerarquía de controladores](https://git.eps.uam.es/ciber/2324/2472/07/securebox/-/raw/6528282003cb675c85115c628b621e0a04425532/diagrams/others_class_diagram.png)

### Otros
El archivo `config.py` contiene algunas constantes utilizadas en la aplicación (autores, versión, nombre del _save file_, etc.). También es el encargado de leer el archivo de configuración y actuar acorde a su contenido.

---
<b>[Página principal](home) |  [Siguiente sección](Diseño de la aplicación)

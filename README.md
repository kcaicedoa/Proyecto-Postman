# Reto Técnico Postman

Proyecto de automatización de pruebas de API mediante **Postman** y **Newman**. El repositorio organiza las colecciones, los entornos y los reportes de ejecución en dos proyectos independientes.

## Tecnologías

- **Postman:** diseño y validación de solicitudes HTTP.
- **Newman:** ejecución de colecciones desde la terminal.
- **Node.js y npm:** gestión de dependencias y herramientas de ejecución.

## Estructura del proyecto

```text
RetoTecnicoPostmanGit/
├── Proyecto1/
│   ├── newman/                                  # Reportes de ejecución
│   ├── node_modules/                            # Dependencias locales
│   ├── Coleccion_Libro.postman_collection.json
│   ├── Variables_Libro.postman_environment.json
│   ├── package.json
│   └── package-lock.json
├── Proyecto2/
│   ├── newman/                                  # Reportes de ejecución
│   ├── node_modules/                            # Dependencias locales
│   ├── Coleccion_Personajes.postman_collection.json
│   ├── Variables_Personajes.postman_environment.json
│   ├── package.json
│   └── package-lock.json
├── .gitignore
└── README.md
```

> Las carpetas `node_modules/` se generan al instalar las dependencias y normalmente no se incluyen en Git. La carpeta `.idea/` corresponde a la configuración local del IDE y no es necesaria para ejecutar las pruebas.

## Requisitos previos

- [Node.js](https://nodejs.org/) con **npm** y **npx** disponibles.
- **Postman** (opcional, para abrir o editar las colecciones).

Verifica la instalación:

```bash
node --version
npm --version
npx --version
```

## Instalación

Desde la raíz del repositorio, instala las dependencias de cada proyecto:

```bash
cd Proyecto1
npm install
```

Para el segundo proyecto, vuelve a la raíz y ejecuta:

```bash
cd Proyecto2
npm install
```

> Ejecuta cada comando desde la carpeta correspondiente. Si Newman no figura entre las dependencias del proyecto, puedes ejecutarlo mediante `npx newman` (npx puede solicitar descargarlo).

## Ejecución de las pruebas

Ubícate en la carpeta del proyecto que deseas ejecutar.

### Proyecto 1: Libros

```bash
cd Proyecto1
npx newman run "Coleccion_Libro.postman_collection.json" -e "Variables_Libro.postman_environment.json"
```

### Proyecto 2: Personajes

```bash
cd Proyecto2
npx newman run "Coleccion_Personajes.postman_collection.json" -e "Variables_Personajes.postman_environment.json"
```

Los comandos anteriores suponen que partes desde la raíz del repositorio. Si ya estás dentro de `Proyecto1` o `Proyecto2`, omite el `cd`.

### Reportes HTML (opcional)

Si el reporter está instalado en el proyecto, puedes generar un reporte HTML con:

```bash
npx newman run "Coleccion_Personajes.postman_collection.json" -e "Variables_Personajes.postman_environment.json" -r cli,htmlextra
```

Si no está instalado, ejecuta dentro del proyecto:

```bash
npm install --save-dev newman newman-reporter-htmlextra
```

El reporter `htmlextra` genera normalmente los archivos en la carpeta `newman/`.

## Configuración de entornos

Cada proyecto incluye un archivo `*.postman_environment.json` con las variables que utiliza su colección.

Antes de ejecutar las pruebas:

1. Revisa las variables y sus valores en el entorno correspondiente.
2. Asegúrate de que las URL base estén completas y correctamente formadas.
3. Comprueba que los nombres de variables coincidan con los utilizados en la colección.
4. Evita subir tokens, contraseñas u otros datos sensibles al repositorio.

Puedes sobrescribir una variable durante la ejecución con:

```bash
npx newman run "Coleccion_Personajes.postman_collection.json" -e "Variables_Personajes.postman_environment.json" --env-var "URL API=https://rickandmortyapi.com/api"
```

## Resultados

Newman muestra en consola las solicitudes ejecutadas, las validaciones y los errores encontrados. Si se habilita el reporter HTML, permite revisar el detalle de la ejecución en un navegador.

## Buenas prácticas

- Mantener las colecciones y entornos separados por proyecto.
- Actualizar las variables antes de cada ejecución.
- No versionar `node_modules/` ni archivos con información sensible.
- Revisar los reportes para identificar fallos de configuración y de validación.

## Autor

Kevin Caicedo Alvarez

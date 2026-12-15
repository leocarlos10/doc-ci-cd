# 🚀 Crear nuestro primer flujo de trabajo con GitHub Actions

En esta clase aprendemos a estructurar un **workflow** (flujo de trabajo) de GitHub Actions, dónde debe ubicarse dentro del repositorio y cómo ejecutarlo automáticamente cuando ocurren determinados eventos.

Aunque el ejemplo es muy sencillo, sirve para comprender todos los conceptos fundamentales que utilizaremos más adelante.

---

## 📁 La carpeta especial de GitHub Actions

Todos los flujos de trabajo deben almacenarse dentro de una estructura de carpetas específica:

```text
.github/
└── workflows/
```

GitHub detecta automáticamente cualquier archivo YAML que se encuentre dentro de esta carpeta y lo interpreta como un workflow.

> ⚠️ Si el archivo no está dentro de `.github/workflows`, GitHub no lo detectará ni lo ejecutará.

---

## 📄 Crear el primer workflow

El primer workflow se crea mediante un archivo YAML, por ejemplo:

```text
.github/workflows/01-hello.yml
```

La extensión puede ser `.yml` o `.yaml`, ya que GitHub Actions utiliza YAML como formato de configuración.

### Nombre del workflow

```yaml
name: 01 Hello
```

Este nombre será el que aparezca dentro de la pestaña **Actions** de GitHub.

---

## 🛠️ Extensión oficial de GitHub Actions para VS Code

Para trabajar cómodamente con workflows se recomienda instalar la extensión oficial de **GitHub Actions** para Visual Studio Code.

Proporciona:

- Autocompletado
- Validación de sintaxis
- Detección de errores
- Ayuda contextual
- Panel específico para GitHub Actions

Gracias a ello es mucho más sencillo escribir workflows complejos sin cometer errores de configuración.

---

## ⚡ Definir cuándo debe ejecutarse

Todo workflow necesita especificar qué evento disparará su ejecución. En este ejemplo se utilizará un `push` sobre la rama principal:

```yaml
on:
  push:
    branches:
      - main
```

Esto significa que el workflow se ejecutará automáticamente cada vez que alguien haga `push` sobre la rama `main`.

> Si el push ocurre en otra rama, el workflow no se ejecutará.

---

## 🧩 Definir los trabajos (Jobs)

Una vez definido el evento de activación, especificamos los trabajos que se ejecutarán:

```yaml
jobs:
  hello:
```

El identificador `hello` es simplemente el nombre interno del job. Podemos utilizar cualquier nombre que tenga sentido para nuestro proyecto.

---

## 🖥️ Elegir el runner

Cada job necesita ejecutarse en una máquina. GitHub proporciona runners preconfigurados para distintos sistemas operativos:

```yaml
runs-on: ubuntu-24.04
```

> 💡 **Recomendación:** evita utilizar siempre `ubuntu-latest`. Aunque pueda parecer conveniente, una actualización futura podría introducir cambios incompatibles que provoquen errores inesperados. Es preferible fijar explícitamente la versión que deseas utilizar.

---

## 👣 Crear los pasos del workflow

Dentro de cada job se definen los pasos (`steps`) que se ejecutarán secuencialmente.

### Primer paso

```yaml
steps:
  - name: Saludar
    run: echo "Hola desde GitHub Actions"
```

Este comando simplemente imprime un mensaje en la consola del runner.

### Ejecutar varios pasos

Un workflow puede contener tantos pasos como sea necesario:

```yaml
- name: Ver fecha del runner
  run: date
```

```yaml
- name: Ver archivos disponibles
  run: ls
```

Cada paso se ejecuta en orden y GitHub mostrará el resultado individual de cada uno.

---

## ⚠️ La importancia de la indentación en YAML

Uno de los aspectos más importantes de YAML es que **la indentación tiene significado**.

A diferencia de JSON:

- No utiliza llaves
- No utiliza paréntesis
- No utiliza delimitadores visuales complejos

Por ello, los espacios determinan la estructura del documento. Es fundamental mantener una indentación consistente durante todo el archivo; un error en los espacios puede provocar que GitHub no interprete correctamente el workflow.

> 🔎 Error típico: dentro de un ítem de lista como `- name: Saludar`, las claves hermanas (`run:`) deben alinearse con `name:`, no quedar más indentadas.

---

## 📂 Ubicación correcta del workflow

Durante la clase se produce un error muy común: crear el workflow inicialmente dentro de una carpeta del proyecto en lugar de la raíz del repositorio.

GitHub no detecta workflows fuera de:

```text
.github/workflows
```

Después de moverlo a la ubicación correcta, GitHub lo reconoce automáticamente y comienza a ejecutarlo.

---

## ▶️ Ejecutar el workflow

Una vez creado el archivo, basta con:

1. Hacer `commit`
2. Hacer `push`
3. Esperar a que GitHub detecte el cambio
4. Al producirse el push sobre `main`, GitHub inicia automáticamente la ejecución

Desde la pestaña **Actions** del repositorio podremos seguir todo el proceso.

---

## 🎨 Estados de ejecución

GitHub Actions utiliza distintos estados visuales:

| Color | Estado | Significado |
|-------|--------|-------------|
| 🟡 Amarillo | En ejecución | El workflow está corriendo |
| 🟢 Verde | Correcto | El workflow terminó sin errores |
| 🔴 Rojo | Error | El workflow falló |

Esto permite identificar rápidamente si el workflow se ha ejecutado correctamente.

---

## 🔍 Inspeccionar la ejecución

Al abrir una ejecución concreta podemos consultar:

- Cada job ejecutado
- Los pasos individuales
- El tiempo empleado
- Los logs completos
- Las variables del entorno
- La configuración del runner

Esto resulta fundamental para depurar errores.

---

## 🖥️ Qué incluye el runner de GitHub

Cuando GitHub ejecuta un workflow, crea una máquina completa para nosotros. Por ejemplo, el runner Ubuntu incluye:

- Node.js
- npm
- Python
- pip
- PHP
- AWS CLI
- Navegadores
- Herramientas de desarrollo
- Entornos de ejecución adicionales

Muchas veces podremos utilizar estas herramientas directamente sin necesidad de instalarlas manualmente.

---

## 📌 Ideas clave de esta clase

- Los workflows deben ubicarse en `.github/workflows`
- GitHub Actions utiliza archivos YAML
- El campo `name` define el nombre visible del workflow
- Los eventos (`on`) determinan cuándo se ejecuta
- Los `jobs` contienen el trabajo principal
- Los `steps` representan acciones individuales
- Es recomendable fijar versiones concretas del runner
- YAML depende de la indentación correcta
- Los workflows se ejecutan automáticamente tras un push
- La pestaña **Actions** permite monitorizar y depurar las ejecuciones

---

## 🧪 Workflow completo de ejemplo

```yaml
name: 01 Hello

on:
  push:
    branches:
      - main

jobs:
  hello:
    runs-on: ubuntu-24.04
    steps:
      - name: Saludar
        run: echo "Hola desde GitHub Actions"

      - name: Ver fecha del runner
        run: date

      - name: Ver archivos disponibles
        run: ls
```

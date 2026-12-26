# 🎮 Flujo de trabajo manual (`workflow_dispatch`)

Hasta ahora los workflows de GitHub Actions suelen ejecutarse automáticamente cuando ocurre un evento determinado, como un `push` o la creación de una pull request.

Sin embargo, existen situaciones donde resulta útil lanzar una automatización únicamente cuando un usuario lo decide. Para ello GitHub proporciona el evento **`workflow_dispatch`**.

---

## 🚀 ¿Qué es `workflow_dispatch`?

`workflow_dispatch` permite ejecutar un workflow **manualmente** desde la interfaz de GitHub.

En lugar de esperar a que ocurra un evento automático, cualquier usuario con permisos adecuados puede iniciar la ejecución cuando lo necesite.

Esto resulta especialmente útil para:

- Despliegues bajo demanda.
- Tareas de mantenimiento.
- Procesos de validación manual.
- Ejecuciones de pruebas específicas.
- Automatizaciones administrativas.

---

## ⚙️ Configuración básica

Para habilitar la ejecución manual únicamente es necesario añadir el evento:

```yaml
on:
  workflow_dispatch:
```

Una vez definido, GitHub mostrará un botón **Run workflow** dentro de la pestaña **Actions** del repositorio. Desde allí será posible lanzar el workflow cuando sea necesario.

---

## 📝 Definiendo parámetros de entrada (`inputs`)

Una de las ventajas más interesantes de `workflow_dispatch` es que permite solicitar información al usuario antes de iniciar la ejecución. Estos datos se definen mediante **`inputs`**.

Por ejemplo:

```yaml
on:
  workflow_dispatch:
    inputs:
      log-level:
        description: 'Nivel de log'
        required: true
        default: 'info'
        type: choice
        options:
          - debug
          - info
          - warning
          - error

      environment:
        description: 'Entorno de despliegue'
        type: environment

      dry-run:
        description: 'Simular ejecución'
        required: false
        default: false
        type: boolean

      reason:
        description: 'Motivo de la ejecución'
        required: false
        default: 'Prueba de ejecución manual'
        type: string
```

Cuando se ejecute el workflow, GitHub mostrará un formulario para completar estos valores.

### Tipos de `inputs` más comunes

| Tipo | Descripción |
|------|-------------|
| `string` | Campo de texto libre |
| `boolean` | Casilla de verificación (`true` / `false`) |
| `choice` | Lista desplegable con opciones definidas en `options` |
| `environment` | Selector de entornos configurados en el repositorio |

---

## 🔍 Accediendo a los `inputs`

Los parámetros proporcionados por el usuario pueden utilizarse dentro del workflow mediante el contexto **`inputs`**:

```yaml
${{ inputs.log-level }}
${{ inputs.environment }}
${{ inputs.dry-run }}
${{ inputs.reason }}
```

Esto permite adaptar el comportamiento del workflow según los valores introducidos en cada ejecución.

> 💡 En workflows antiguos también es común ver `${{ github.event.inputs.<nombre> }}`, pero usar `${{ inputs.<nombre> }}` es la forma más corta y recomendada actualmente.

---

## 🧪 Mostrando los valores recibidos

Una forma sencilla de comprobar que los parámetros están llegando correctamente es pasarlos a variables de entorno y mostrarlos durante la ejecución:

```yaml
steps:
  - name: Mostrar todos los inputs
    env:
      LOG_LEVEL: ${{ inputs.log-level }}
      ENVIRONMENT: ${{ inputs.environment }}
      DRY_RUN: ${{ inputs.dry-run }}
      REASON: ${{ inputs.reason }}
    run: |
      echo "Nivel de log: $LOG_LEVEL"
      echo "Entorno de despliegue: $ENVIRONMENT"
      echo "Simular ejecución: $DRY_RUN"
      echo "Motivo de la ejecución: $REASON"
```

De esta manera es posible verificar rápidamente qué información recibió el workflow.

---

## 🎯 Casos de uso habituales

Los workflows manuales suelen utilizarse para tareas como:

- **🚢 Despliegues controlados:** permiten seleccionar el entorno de destino antes de iniciar una publicación.
- **🧹 Mantenimiento:** facilitan la ejecución de tareas administrativas cuando sea necesario.
- **🧪 Pruebas específicas:** posibilitan lanzar pruebas concretas sin necesidad de realizar commits adicionales.
- **🔄 Operaciones puntuales:** resultan ideales para acciones que no deben ejecutarse automáticamente.

---

## ❓ Preguntas y dudas de la clase

### 1. ¿Qué significa `dry-run`?

**`dry-run`** (en español, *ejecución en seco* o *simulación*) es una práctica muy común en CI/CD y herramientas de línea de comandos para **probar un proceso sin aplicar cambios reales**.

Cuando activas un `dry-run`:

- Se ejecutan las validaciones y se muestra qué acciones *se harían* (por ejemplo, qué archivos se borrarían o qué versión se desplegaría).
- **No** se modifica nada real (no despliega a producción, no borra datos, no envía correos, etc.).

En un workflow de GitHub Actions, un `input` booleano como `dry-run` por sí solo solo almacena `true` o `false`. Para que realmente funcione como simulación, hay que usarlo en un condicional:

- **A nivel de paso con `if:`:**

```yaml
- name: Deploy (solo si no es dry-run)
  if: ${{ !inputs.dry-run }}
  env:
    ENVIRONMENT: ${{ inputs.environment }}
  run: |
    echo "Desplegando en el entorno: $ENVIRONMENT"
```

- **Dentro de un script bash:**

```bash
if [ "$DRY_RUN" = "true" ]; then
  echo "[SIMULACIÓN] Se desplegaría en $ENVIRONMENT"
else
  echo "Desplegando realmente en $ENVIRONMENT..."
fi
```

---

### 2. ¿Para qué sirve el signo `|` en `run: |`?

En YAML, el signo **`|`** (*literal block scalar*) indica que el texto que sigue es un **bloque multilínea que conserva los saltos de línea** tal cual los escribes.

Por ejemplo:

```yaml
run: |
  echo "Nivel de log: $LOG_LEVEL"
  echo "Entorno de despliegue: $ENVIRONMENT"
  echo "Simular ejecución: $DRY_RUN"
  echo "Motivo de la ejecución: $REASON"
```

Al conservar cada salto de línea, cada `echo` se mantiene en su propia línea y se ejecuta como un comando separado, uno tras otro.

> 💡 **Comparación útil:** en YAML también existe **`>`** (*folded block scalar*), que **convierte los saltos de línea en espacios** (útil para textos largos que quieres tratar como una sola línea, no para comandos separados).
>
> Además, `|` es propio de YAML, así que no es exclusivo de `run:`: puedes usarlo en cualquier campo de texto largo como `description:` o `env:`.

---

## 📌 Ideas clave de esta clase

- `workflow_dispatch` permite ejecutar workflows manualmente.
- Los workflows pueden iniciarse desde la interfaz de GitHub (**Actions → Run workflow**).
- Es posible solicitar información al usuario mediante `inputs`.
- Los parámetros recibidos se acceden usando el contexto `inputs`.
- Los valores pueden utilizarse para personalizar la ejecución (por ejemplo, omitir pasos con `if:` cuando `dry-run` es `true`).
- El operador `|` de YAML permite escribir scripts multilínea conservando los saltos de línea.
- Los workflows manuales son ideales para despliegues y tareas bajo demanda.

---

## 🧪 Workflow completo de ejemplo

Basado en `.github/workflows/02-manual.yml`:

```yaml
name: 02-manual

on:
  workflow_dispatch:
    inputs:
      log-level:
        description: 'Nivel de log'
        required: true
        default: 'info'
        type: choice
        options:
          - debug
          - info
          - warning
          - error

      environment:
        description: 'Entorno de despliegue'
        type: environment

      dry-run:
        description: 'Simular ejecución'
        required: false
        default: false
        type: boolean

      reason:
        description: 'Motivo de la ejecución'
        required: false
        default: 'Prueba de ejecución manual'
        type: string

jobs:
  manual:
    runs-on: ubuntu-24.04
    steps:
      - name: Mostrar todos los inputs
        env:
          LOG_LEVEL: ${{ inputs.log-level }}
          ENVIRONMENT: ${{ inputs.environment }}
          DRY_RUN: ${{ inputs.dry-run }}
          REASON: ${{ inputs.reason }}
        run: |
          echo "Nivel de log: $LOG_LEVEL"
          echo "Entorno de despliegue: $ENVIRONMENT"
          echo "Simular ejecución: $DRY_RUN"
          echo "Motivo de la ejecución: $REASON"

      - name: Deploy (solo si no es dry-run)
        if: ${{ !inputs.dry-run }}
        env:
          ENVIRONMENT: ${{ inputs.environment }}
        run: |
          echo "Desplegando en el entorno: $ENVIRONMENT"
          # cambios de despliegue reales, como a un VPS en producción
```

---

## 🚀 Lo siguiente

Ahora que ya sabes cómo lanzar workflows manualmente y recibir parámetros de entrada, el siguiente paso es aprovechar esos datos para crear automatizaciones más flexibles y adaptables a distintos escenarios.

Los `inputs` permiten convertir un workflow estático en una herramienta reutilizable capaz de comportarse de forma diferente según las necesidades de cada ejecución.

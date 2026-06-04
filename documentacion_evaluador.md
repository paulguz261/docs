# Evaluador de Documentos — Documentación

## Tabla de Contenidos

1. [Visión General](#1-visión-general)
2. [Arquitectura](#2-arquitectura)
3. [Estructura de Carpetas](#3-estructura-de-carpetas)
4. [Guía de Configuración](#4-guía-de-configuración)
5. [Flujo de un Documento](#5-flujo-de-un-documento)
6. [Salida y Resultado](#6-salida-y-resultado)

---

## 1. Visión General

El evaluador es un sistema que, dado un documento (PDF, TIFF o imagen) y sus campos extraídos, utiliza un modelo de lenguaje (Gemini) para determinar si cada campo fue correctamente extraído.

Para cada campo el modelo asigna una de estas etiquetas:

| Etiqueta | Significado | Puntaje por defecto |
|---|---|---|
| `good` | El valor extraído coincide con el documento | 1.0 |
| `doubtful` | El valor extraído es parcial o incierto | 0.5 |
| `wrong` | El valor extraído no coincide con el documento | 0.0 |
| `not_found` | El campo no existe en el documento | `None` (excluido del puntaje) |

Los puntajes se agregan a nivel de grupo y luego a nivel de documento para producir un puntaje general.

---

## 2. Arquitectura

### Capas del sistema

```
core/                          ← infraestructura base, no se modifica
    agent_config.py            ← carga config.yaml de un agente
    gemini_client.py           ← cliente HTTP hacia la API de Gemini
    schema_builder.py          ← construye modelos Pydantic desde YAML

evaluator/                     ← paquete del evaluador
    group_config.py            ← wrapper de AgentConfig para un grupo
    evaluator_models.py        ← modelos de arquitectura del evaluador
    evaluator_config_loader.py ← carga y valida el YAML del evaluador
    group_evaluator.py         ← evalúa un grupo de campos
    document_evaluator.py      ← orquesta grupos y documentos en paralelo
    models.py                  ← modelos de salida (resultados)
    pdf_handler.py             ← prepara el documento para enviarlo a Gemini
```

### Dependencias entre archivos

```
agent_config.py
      ↓
group_config.py         ← FieldDefinition, GroupFieldsFile, FieldLabel
      ↓
evaluator_models.py     ← ScoringConfig, LoadedEvaluator
      ↓
evaluator_config_loader.py
      ↓
document_evaluator.py
      ↓
group_evaluator.py
      ↓
models.py               ← EvaluationResult, GroupResult, FieldResult
```

### Responsabilidad de cada archivo

**`group_config.py`**
Carga la configuración de un grupo desde su carpeta. Lee `config.yaml` mediante `AgentConfig`, carga `fields.yaml` con las definiciones de campos, y construye dinámicamente el `response_schema` Pydantic que se envía a Gemini.

**`evaluator_models.py`**
Define los modelos de configuración del evaluador: `ScoringConfig` (umbrales y pesos), `EvaluatorArchConfig` (estructura del YAML), y `LoadedEvaluator` (evaluador completamente resuelto listo para usar).

**`evaluator_config_loader.py`**
Lee el YAML del evaluador, instancia un `GroupConfig` por cada grupo, valida que los pesos referencien grupos existentes, filtra los grupos deshabilitados, y retorna un `LoadedEvaluator`.

**`group_evaluator.py`**
Construye el prompt, llama a Gemini con el esquema de respuesta del grupo, parsea la respuesta JSON, mapea las etiquetas a `FieldResult`, y agrega el puntaje del grupo.

**`document_evaluator.py`**
Orquesta la evaluación paralela de grupos por documento y de documentos en batch. También expone `results_to_dataframe()` para transformar los resultados en un DataFrame.

**`pdf_handler.py`**
Recibe los bytes del documento, lo recorta al rango de páginas indicado, y lo envuelve en un `google.genai.types.Part` para envío inline a Gemini.

**`models.py`**
Define los modelos de salida: `FieldResult`, `GroupResult`, y `EvaluationResult`. No importa nada de los archivos de configuración.

---

## 3. Estructura de Carpetas

```
proyecto/
│
├── core/
│   ├── agent_config.py
│   ├── gemini_client.py
│   ├── schema_builder.py
│   └── output_handler.py
│
├── evaluator/
│   ├── group_config.py
│   ├── evaluator_models.py
│   ├── evaluator_config_loader.py
│   ├── group_evaluator.py
│   ├── document_evaluator.py
│   ├── models.py
│   └── pdf_handler.py
│
└── evaluators/
    └── bank_format/
        ├── bank_format_evaluator.yaml   ← config principal del evaluador
        └── groups/
            ├── client_info/
            │   ├── config.yaml          ← config del agente LLM
            │   ├── system.txt           ← instrucción de sistema
            │   ├── prompt.txt           ← plantilla del prompt
            │   └── fields.yaml          ← definición de campos
            └── operation_info/
                ├── config.yaml
                ├── system.txt
                ├── prompt.txt
                └── fields.yaml
```

Cada tipo de documento tiene su propia carpeta dentro de `evaluators/`. Cada grupo tiene su propia subcarpeta dentro de `groups/` con los cuatro archivos necesarios.

---

## 4. Guía de Configuración

### 4.1 Archivos de configuración de un grupo

#### `config.yaml`
Configuración del agente LLM para este grupo. Sigue la misma convención que cualquier agente del sistema.

```yaml
name: client_info_evaluator
model: gemini-2.0-flash
auth_method: api_key
temperature: 0.0
max_output_tokens: 1024

system_instruction_file: system.txt
prompt_file: prompt.txt
```

> **Nota:** No se declara `response_schema` aquí. El esquema se construye automáticamente desde `fields.yaml`.

#### `fields.yaml`
Define los campos del documento que este grupo evalúa. Es la fuente única de verdad para los nombres de campos, descripciones y si son requeridos.

```yaml
group: client_info
description: "Campos de identificación del cliente"

fields:
  - name: client_name
    description: "Nombre completo del cliente"
    required: true

  - name: client_id
    description: "Número de identificación oficial"
    required: true

  - name: account_number
    description: "Número de cuenta bancaria"
    required: true
```

> **Nota:** El orden en que se declaran los campos aquí determina el orden de las columnas en el DataFrame de salida.

#### `system.txt`
Instrucción de sistema enviada a Gemini. Texto plano, sin placeholders.

```
Eres un evaluador estricto de documentos. Tu única tarea es determinar
si cada campo extraído coincide con lo que aparece en el documento.
Responde únicamente con la estructura JSON solicitada.
```

#### `prompt.txt`
Plantilla del prompt con placeholders que se llenan en tiempo de ejecución.

```
Estás evaluando un documento de tipo {document_type}.
Grupo: {group_name} — {group_description}

Para cada campo a continuación, asigna una de estas etiquetas:
  - good      : el valor extraído coincide con el documento
  - doubtful  : el valor extraído coincide parcialmente o es incierto
  - wrong     : el valor extraído no coincide con el documento
  - not_found : el campo genuinamente no existe en el documento

Proporciona un razonamiento breve para cada etiqueta.

{fields_block}
```

Los placeholders disponibles son:

| Placeholder | Origen |
|---|---|
| `{document_type}` | `document_type` en el YAML del evaluador |
| `{group_name}` | `group` en `fields.yaml` |
| `{group_description}` | `description` en `fields.yaml` |
| `{fields_block}` | generado automáticamente desde `fields.yaml` y el DataFrame |

El `{fields_block}` se ve así en tiempo de ejecución:

```
  - client_name (required): Nombre completo del cliente -> extracted: "JUAN PÉREZ"
  - client_id (required): Número de identificación oficial -> extracted: "123456789"
  - account_number (required): Número de cuenta bancaria -> extracted: "<not extracted>"
```

---

### 4.2 YAML principal del evaluador

```yaml
evaluator_name: bank_format_evaluator
document_type:  bank_format
version:        "1.0"
enabled:        true               # ← activa/desactiva el evaluador completo

scoring:
  thresholds:
    good:     0.85                 # puntaje >= 0.85 → etiqueta good
    doubtful: 0.5                  # puntaje >= 0.5  → etiqueta doubtful
  group_weights:
    client_info:    0.4            # peso del grupo en el puntaje final
    operation_info: 0.6            # los pesos deben sumar 1.0

groups:
  - config_dir: "groups/client_info"
    enabled:    true               # ← activa/desactiva este grupo

  - config_dir: "groups/operation_info"
    enabled:    true
```

> **Importante:** Si no se declaran `group_weights`, todos los grupos tienen el mismo peso. Si se declaran, deben sumar exactamente 1.0.

---

### 4.3 Cómo agregar un nuevo tipo de documento

1. Crear una carpeta nueva en `evaluators/`:
```
evaluators/
└── nuevo_tipo/
    ├── nuevo_tipo_evaluator.yaml
    └── groups/
```

2. Crear el YAML principal del evaluador siguiendo la estructura de `4.2`.

3. Crear una subcarpeta por grupo con sus cuatro archivos (`config.yaml`, `fields.yaml`, `system.txt`, `prompt.txt`).

4. En el código, instanciar el loader con la nueva ruta:
```python
loader = EvaluatorConfigLoader("evaluators/nuevo_tipo/nuevo_tipo_evaluator.yaml")
evaluator = loader.load()
```

---

### 4.4 Cómo agregar un nuevo grupo a un evaluador existente

1. Crear la carpeta del grupo con sus cuatro archivos.

2. Agregar la entrada en el YAML del evaluador:
```yaml
groups:
  - config_dir: "groups/nuevo_grupo"
    enabled:    true
```

3. Si se usan `group_weights`, agregar el nuevo grupo y ajustar los pesos para que sumen 1.0.

---

### 4.5 Cómo agregar un nuevo campo a un grupo

1. Agregar el campo en `fields.yaml` del grupo:
```yaml
fields:
  - name: nuevo_campo
    description: "Descripción del nuevo campo"
    required: true
```

2. Asegurarse de que el DataFrame de entrada tenga una columna con ese nombre.

> El `response_schema` y el `{fields_block}` se actualizan automáticamente. No se requiere ningún otro cambio en el código.

---

### 4.6 Cómo activar o desactivar un grupo

En el YAML del evaluador, cambiar el flag `enabled` del grupo:

```yaml
groups:
  - config_dir: "groups/client_info"
    enabled:    false    # ← grupo desactivado
```

El grupo se sigue validando al cargar pero no participa en la evaluación ni en el puntaje.

---

### 4.7 Cómo ajustar el scoring

En el YAML del evaluador, modificar los valores bajo `scoring`:

```yaml
scoring:
  thresholds:
    good:     0.90    # más estricto
    doubtful: 0.60
  group_weights:
    client_info:    0.3
    operation_info: 0.7
```

Los valores numéricos de cada etiqueta (`good=1.0`, `doubtful=0.5`, `wrong=0.0`) están definidos en `ScoringLabels` dentro de `evaluator_models.py` y tienen esos valores por defecto. Si se necesita cambiarlos, se pueden declarar explícitamente:

```yaml
scoring:
  labels:
    good:     1.0
    doubtful: 0.3    # penalización más fuerte para doubtful
    wrong:    0.0
```

---

## 5. Flujo de un Documento

Este es el recorrido completo de un documento a través del sistema:

```
DataFrame (una fila por documento)
      ↓
DocumentEvaluator.evaluate_batch()
      ↓ (paralelo por documento, controlado por max_doc_workers)
DocumentEvaluator.evaluate_document()
      ↓ (paralelo por grupo, controlado por max_group_workers)
      ├── Grupo 1: _evaluate_group_sync()
      │       ↓
      │   PdfHandler.prepare()
      │       Lee bytes del archivo
      │       Recorta al rango de páginas
      │       Envuelve en types.Part
      │       ↓
      │   GeminiClient.generate()
      │       Envía [Part, prompt] a la API
      │       Recibe respuesta JSON
      │       ↓
      │   GroupEvaluator.evaluate()
      │       Parsea JSON → modelo Pydantic
      │       Mapea etiquetas → FieldResult
      │       Agrega puntaje del grupo
      │       Retorna GroupResult
      │
      └── Grupo 2: (mismo flujo en paralelo)
            ↓
DocumentEvaluator.evaluate_document()
      Agrega puntajes de grupos → puntaje del documento
      Retorna EvaluationResult
      ↓
results_to_dataframe()
      Transforma lista de EvaluationResult → DataFrame
```

---

## 6. Salida y Resultado

### 6.1 Estructura del DataFrame

`results_to_dataframe(results, evaluator)` produce un DataFrame con una fila por documento evaluado. Las columnas siguen el orden declarado en el YAML del evaluador:

```
file_path | start_page | end_page | [campos grupo 1] | [campos grupo 2] | ... | [grupo_1]_score | [grupo_2]_score | ... | overall_score | not_found_fields
```

Ejemplo para `bank_format` con grupos `client_info` y `operation_info`:

| file_path | start_page | end_page | client_name | client_id | account_number | amount | date | client_info_score | operation_info_score | overall_score | not_found_fields |
|---|---|---|---|---|---|---|---|---|---|---|---|
| doc1.pdf | 1 | 3 | 1.0 | 1.0 | 0.5 | 0.0 | 1.0 | 0.833 | 0.5 | 0.633 | |
| doc2.pdf | 4 | 6 | 1.0 | 0.0 | None | 1.0 | 1.0 | 0.5 | 1.0 | 0.8 | account_number |

> **Nota:** `None` en una columna de campo indica que el LLM marcó ese campo como `not_found`. El campo no contribuye al puntaje del grupo.

### 6.2 Interpretación de puntajes

| Puntaje | Etiqueta | Significado |
|---|---|---|
| >= 0.85 | `good` | Extracción correcta |
| >= 0.50 | `doubtful` | Extracción parcial o incierta |
| < 0.50 | `wrong` | Extracción incorrecta |

### 6.3 Objeto `EvaluationResult`

Además del DataFrame, cada resultado es un objeto `EvaluationResult` que expone:

```python
result.file_path          # ruta del archivo evaluado
result.start_page         # página inicial
result.end_page           # página final
result.overall_score      # puntaje del documento
result.overall_label      # etiqueta del documento
result.groups             # dict de GroupResult por nombre de grupo
result.not_found_fields   # lista de campos ausentes (propiedad calculada)
result.all_fields         # vista plana de todos los FieldResult
```

Cada `GroupResult` expone:

```python
group_result.name               # nombre del grupo
group_result.score              # puntaje del grupo
group_result.label              # etiqueta del grupo
group_result.fields             # dict de FieldResult por nombre de campo
group_result.not_found_fields   # campos ausentes en este grupo
```

Cada `FieldResult` expone:

```python
field_result.label      # ScoreLabel: good, doubtful, wrong, not_found
field_result.score      # float o None si not_found
field_result.reasoning  # explicación del LLM
```

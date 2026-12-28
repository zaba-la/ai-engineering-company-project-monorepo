# Propuesta de arquitectura del backend — TrackFlow

| | |
| --- | --- |
| **Para** | Andrés Kim, CTO |
| **Estado** | Primera versión, pendiente de revisión |
| **Fecha** | 28 de diciembre de 2026 |
| **Alcance** | Estructura del backend. No incluye código |

## 1. Resumen

Propongo **una sola API FastAPI, dividida en módulos por dominio de negocio y con capas dentro de cada módulo** (un *monolito modular*). Vivirá en `services/api`.

- **Una sola API**, porque un equipo de siete personas no debería operar varios servicios cuando desplegar ya cuesta entre una y dos semanas.
- **Módulos por dominio**, porque inventario, transportistas y devoluciones tienen responsables, reglas y ritmos de cambio distintos.
- **Capas dentro de cada módulo**, porque hay que aislar las reglas de negocio de los sistemas que TrackFlow no controla: dos sistemas de almacén (SGA), un ERP antiguo y ocho relaciones con transportistas.

Empezaría por `carriers` y `tracking`. Son la base del portal público de seguimiento y del agente de Experiencia del Cliente (CX).

## 2. Qué condiciona la arquitectura

| Lo que sabemos de TrackFlow | Consecuencia para el backend |
| --- | --- |
| Los Ángeles usa un SGA comercial y Zaragoza una hoja de cálculo avanzada | El módulo de inventario ofrece un único modelo y esconde el origen de cada dato |
| Hay 8 relaciones transportista-país, cada una con su formato | Cada transportista necesita un adaptador que traduzca sus estados a los nuestros |
| Las devoluciones son el 18–25 % del volumen y las reglas cambian por marca | Las reglas se guardan como configuración por marca, fuera de los endpoints |
| El SLA es del 90 % de entregas a tiempo al mes, **por país** | `country` es obligatorio en los datos operativos y ningún cálculo mezcla países |
| Conviven dos monedas, dos husos horarios y dos marcos legales | Los importes llevan moneda, las fechas se guardan en UTC y los datos personales se limitan |
| El portal, el agente de CX y el dashboard de operaciones deben estar siempre disponibles | La caída de un transportista no puede tumbar el resto de la API |
| Los fallos se conocen por WhatsApp | Los errores, los logs y la comprobación de salud se definen desde el primer día |

## 3. Patrón elegido

### 3.1 Cómo funciona

Cada petición recorre las capas en una sola dirección:

```text
uis/website · uis/backoffice · agente de CX
                   │  HTTP + JSON
                   ▼
   router        recibe y valida la petición, y elige el código de respuesta
                   ▼
   service       aplica las reglas de negocio
              ┌────┴─────┐
              ▼          ▼
   repository        integrations
   datos propios     SGA, ERP y transportistas
```

**Ejemplo.** Una consumidora pide devolver un producto 35 días después de recibirlo:

1. El `router` comprueba que la petición tiene el formato correcto.
2. El `service` consulta la ventana de la marca. Si el contrato no fija otra, aplica 30 días y rechaza la solicitud. Si la devolución es internacional, la deriva a revisión manual.
3. El `repository` guarda la decisión y el motivo.

La regla está en un único sitio. Da igual que la solicitud llegue del backoffice o del agente de CX.

### 3.2 Alternativas descartadas

| Alternativa | Por qué no ahora | Cuándo la reconsideraría |
| --- | --- | --- |
| **MVC clásico** | La vista está en `uis/`, no en el backend. Además, agrupar solo por modelos y controladores mezclaría dominios con responsables distintos | Si el backend generase las páginas HTML |
| **Capas globales** (`routers/`, `services/` y `models/` para toda la app) | Es válida para una API pequeña. Con ocho dominios previstos, un cambio en devoluciones obligaría a tocar carpetas compartidas por todos | Si el alcance se quedase en dos o tres dominios |
| **Microservicios** | Suman despliegues, red y trazas distribuidas a un equipo sin telemetría centralizada | Si un módulo necesita escalar o desplegarse con un ritmo claramente distinto |
| **Serverless** | Encaja en tareas puntuales, pero reparte la lógica en funciones y añade arranques en frío a servicios de uso continuo | Para trabajos aislados, como procesar la foto de una devolución |

### 3.3 Qué coste aceptamos

- Todos los módulos se despliegan juntos: un error grave puede afectar a toda la API.
- La separación entre módulos depende de la disciplina del equipo, porque Python no impide importar lo que no se debe.
- Cada módulo tiene más archivos que una API mínima. Por eso **solo se crea un archivo cuando tiene contenido**.

## 4. Estructura de carpetas

```text
services/api/
├── README.md
├── pyproject.toml              # dependencias, gestionadas con uv
├── .env.example                # nombres de las variables, sin valores reales
├── app/
│   ├── main.py                 # crea la app, configura CORS e incluye los routers
│   ├── core/                   # piezas técnicas comunes, sin reglas de negocio
│   │   ├── config.py           # lee y valida las variables de entorno
│   │   ├── dependencies.py     # dependencias comunes, como el usuario actual
│   │   ├── errors.py           # formato único de error
│   │   └── logging.py
│   ├── modules/
│   │   ├── carriers/           # módulo de ejemplo, completo
│   │   │   ├── router.py       # endpoints
│   │   │   ├── schemas.py      # datos de entrada y salida (Pydantic)
│   │   │   ├── service.py      # reglas de negocio
│   │   │   ├── repository.py   # lectura y escritura de datos
│   │   │   └── models.py       # forma en que se guardan los datos
│   │   ├── tracking/
│   │   ├── inventory/
│   │   ├── orders/
│   │   ├── returns/
│   │   ├── clients/
│   │   ├── support/
│   │   └── reports/
│   └── integrations/           # un adaptador por sistema externo
│       ├── carriers/           # ups.py, seur.py, dhl_us.py, dhl_es.py…
│       ├── warehouses/         # los_angeles.py, zaragoza.py
│       └── erp/
└── tests/                      # misma división que app/modules
```

`schemas.py` y `models.py` están separados a propósito: lo que guardamos no es siempre lo que mostramos. Un envío guarda la dirección del destinatario, pero el portal público no debe devolverla.

### 4.1 Dominios

| Módulo | Responsabilidad | Área de referencia |
| --- | --- | --- |
| `carriers` | Transportistas por país, cobertura y recomendación | Carlos Vega |
| `tracking` | Envíos, eventos de seguimiento e incidencias | Carlos Vega |
| `inventory` | Stock por SKU y almacén, y alertas de stock bajo | Ana Whitfield |
| `orders` | Entrada y estado de los pedidos | Ana Whitfield |
| `returns` | Solicitudes, reglas por marca e inspección | Sofía Ramos |
| `clients` | Marcas, contratos y renovaciones | Miguel Torres |
| `support` | Tickets y escalados del agente de CX | Valentina Cruz |
| `reports` | Indicadores de solo lectura por país | Dirección |

**Personas (RR. HH.) queda fuera de esta versión.** Trata datos de empleados bajo dos marcos laborales y no comparte procesos con la operación logística. Merece su propio análisis de permisos.

### 4.2 Reglas entre módulos

1. Un `router` no contiene reglas de negocio ni accede a los datos.
2. Un módulo usa otro **solo a través de su `service`**. Nunca lee su `repository` ni sus `models`.
3. Las dependencias no forman ciclos. `returns` puede usar `tracking`, pero no al revés.
4. `reports` lee de los demás módulos y ninguno depende de él. Por eso el rendimiento de los transportistas está en `reports`: necesita datos de `carriers` y de `tracking`.
5. Solo `integrations/` conoce los formatos externos. El resto usa los estados de TrackFlow.
6. `core/` no importa nada de `modules/`.

## 5. Endpoints y routers

Cada módulo define su `APIRouter`, con su prefijo y su etiqueta, y `main.py` solo los incluye. Todas las rutas empiezan por `/api/v1`, para poder cambiar el contrato más adelante sin romper los frontends.

| Router | Rutas propuestas | Quién las usa |
| --- | --- | --- |
| `carriers` | `GET /carriers` · `POST /carriers/recommendations` | Backoffice |
| `tracking` (interno) | `GET /shipments` · `POST /shipments` · `GET /shipments/{shipment_id}` · `GET /shipments/{shipment_id}/events` · `POST /shipments/{shipment_id}/carrier-overrides` | Backoffice y agente de CX |
| `tracking` (público) | `GET /tracking/{tracking_code}` | Portal `/tracking` de la web |
| `inventory` | `GET /inventory/{sku}` · `GET /inventory/low-stock` | Backoffice |
| `orders` | `GET /orders` · `POST /orders` · `GET /orders/{order_id}` | Backoffice e ingesta de pedidos |
| `returns` | `GET /returns` · `POST /returns` · `GET /returns/{return_id}` · `POST /returns/{return_id}/inspections` | Backoffice y agente de CX |
| `clients` | `GET /clients` · `GET /clients/{client_id}` · `GET /clients/{client_id}/return-rules` · `PUT /clients/{client_id}/return-rules` | Backoffice |
| `support` | `GET /tickets` · `POST /tickets` · `POST /tickets/{ticket_id}/escalations` | Backoffice y agente de CX |
| `reports` | `GET /reports/sla` · `GET /reports/carrier-performance` | Backoffice |
| Sistema | `GET /health`, sin prefijo de versión | Monitorización |

### Criterios

- **Recursos en plural y en inglés.** La acción la expresa el método HTTP.
- **Filtros en la consulta.** Por ejemplo, `GET /shipments?country=ES&status=delayed`. No se duplican rutas por país.
- **Rutas fijas antes que variables.** `/inventory/low-stock` se declara antes que `/inventory/{sku}`. FastAPI evalúa las rutas en orden y, si no, tomaría `low-stock` por un SKU.
- **Lo público va en un router separado.** El seguimiento público devuelve solo estado, fechas y país. No incluye nombre, dirección ni teléfono, y el código no debe ser fácil de adivinar.
- **Las excepciones dejan rastro.** Un cambio manual de transportista registra el motivo y la aprobación de Carlos Vega.
- **Listados paginados** desde el principio.

## 6. Qué tomamos de la estructura habitual de FastAPI

FastAPI no impone una estructura. He comparado dos referencias:

| Convención | Fuente | Qué hacemos |
| --- | --- | --- |
| Paquete `app/` con `main.py` como punto de unión | [Bigger Applications][fa-big] | La adoptamos |
| Un `APIRouter` por recurso, con prefijo, etiquetas y dependencias | [Bigger Applications][fa-big] | La adoptamos, con un router por dominio |
| Dependencias compartidas en `dependencies.py` | [Bigger Applications][fa-big] | La adoptamos, dentro de `core/` |
| Todos los routers juntos en `routers/` | [Bigger Applications][fa-big] | **Nos desviamos:** cada router vive con su dominio |
| Carpeta por dominio con `router`, `schemas`, `models` y `service` | [FastAPI Best Practices][fa-bp] | La adoptamos y añadimos `repository` |
| Configuración tipada con `BaseSettings`, servida como dependencia y en caché | [Settings][fa-set] | La adoptamos en `core/config.py` |

La desviación tiene un motivo. La guía oficial muestra un ejemplo con pocos recursos. La segunda referencia, que es de la comunidad y no oficial, explica que organizar por tipo de archivo funciona en proyectos pequeños, pero les escaló mal en un monolito con muchos dominios. TrackFlow se parece más a este segundo caso.

## 7. Frontend y backend como sistemas separados

### 7.1 Un repositorio, despliegues independientes

Mantendría el monorepo actual: los frontends en `uis/` y la API en `services/api`. Un cambio de contrato y su adaptación en la interfaz se revisan en el mismo PR. Compartir repositorio **no** significa compartir código ni despliegue: los frontends solo conocen la API por HTTP.

### 7.2 Comunicación

- El intercambio es JSON sobre HTTP, y HTTPS fuera de local.
- El contrato es el esquema OpenAPI que genera FastAPI. Los tipos de `packages/shared` deben seguirlo.
- Los errores tienen siempre la misma forma: un código estable, un mensaje y un identificador de petición. El frontend traduce el código a español o inglés.
- Las fechas viajan en ISO 8601 y UTC. Los importes incluyen `USD` o `EUR`.

### 7.3 CORS

Para el navegador, un origen es la combinación de protocolo, dominio y puerto. En local, `localhost:3000` y `localhost:8000` ya son orígenes distintos, así que la API debe autorizar a los frontends.

- La lista de orígenes es explícita y cambia por entorno: solo la web y el backoffice.
- No se usa `*`. Según la [documentación de FastAPI][fa-cors], no es compatible con peticiones que llevan credenciales.
- **CORS no es seguridad de acceso.** Solo limita a los navegadores: un script puede llamar a la API igualmente. Los endpoints internos necesitan autenticación y permisos.

### 7.4 Variables de entorno

| Variable | Dónde | ¿Secreta? |
| --- | --- | --- |
| `ENVIRONMENT` | API | No |
| `ALLOWED_ORIGINS` | API | No |
| `DATABASE_URL` | API | **Sí** |
| Credenciales de transportistas y almacenes | API | **Sí** |
| URL base de la API | Frontends | No |

Todo lo que llega al navegador es visible, así que **un frontend nunca guarda secretos**. La API valida la configuración al arrancar: si falta una variable obligatoria, no arranca. Los archivos `.env` no se versionan; `.env.example` sí.

## 8. Decisiones técnicas iniciales

| Decisión | Motivo |
| --- | --- |
| Python 3.12 con `uv` | Ya es el entorno definido en el devcontainer |
| `country` obligatorio en los datos operativos | El SLA, las tarifas y la normativa dependen del país |
| Transportista modelado como pareja transportista-país | DHL opera en ambos países con coberturas distintas |
| Plazos, tarifas y umbrales en configuración o datos | Cambian por contrato y no deberían exigir tocar código |
| Tiempo máximo de espera en toda llamada externa | Un transportista lento no debe bloquear la API |
| Último estado conocido, con su fecha, si un transportista no responde | El portal sigue siendo útil y no aparenta estar al día |
| Pruebas centradas en los `service` | Es donde un error cuesta dinero: SLA, devoluciones y tarifas |

**Decisiones pendientes**, que no bloquean esta estructura:

- **Base de datos.** El acceso queda aislado en `repository.py`. Se registrará en un documento propio en `docs/`.
- **Autenticación.** Debe estar decidida antes de publicar cualquier endpoint interno.
- **Acceso a los SGA y al ERP.** Hay que averiguar si ofrecen API, exportaciones o acceso directo.

## 9. Riesgos y puntos de atención

| Riesgo si no se sigue la estructura | Qué pasaría en TrackFlow | Cómo lo evitamos |
| --- | --- | --- |
| **Reglas de negocio en los routers** | El backoffice y el agente de CX darían respuestas distintas sobre la misma devolución | Las reglas van en `service`, y se comprueba en cada PR |
| **Módulos que leen datos de otros** | Cambiar `tracking` rompería `returns` y `reports`. Volveríamos a las integraciones sin documentar de hoy | Acceso solo a través del `service` y sin ciclos |
| **Formatos externos fuera de `integrations/`** | Un cambio de SEUR obligaría a tocar toda la API | Un adaptador por transportista y estados propios |
| **Olvidar el país** | Una media global del 91 % podría ocultar que España está en el 86 % e incumple el SLA | `country` obligatorio e informes siempre por país |
| **Datos personales en el portal público** | Cualquiera con un código vería la dirección de otra persona | Router público con su propio esquema de salida |
| **Confundir CORS con autenticación** | Los endpoints internos quedarían abiertos fuera del navegador | Autenticación obligatoria antes de publicarlos |

**Dónde puede confundirse el equipo:**

- `agents/` contiene los agentes de IA y `services/api` los datos y las reglas. El agente de CX **llama a la API**; no replica su lógica.
- `schemas.py` es lo que entra y sale por la API. `models.py` es lo que se guarda.
- `core/` no es un cajón de sastre. Si algo menciona envíos o devoluciones, pertenece a un módulo.

## 10. Orden de construcción

1. **Base:** `main.py`, configuración, errores, logs, CORS y `/health`.
2. **`carriers` y `tracking`:** con un transportista por país, para validar el diseño de los adaptadores antes de hacer los ocho.
3. **`clients` y `returns`:** reglas por marca y revisión manual de las internacionales.
4. **`inventory` y `orders`:** cuando se conozca el acceso a los dos SGA.
5. **`support` y `reports`:** cuando existan datos que atender y medir.

Extraería un proceso aparte solo ante una necesidad demostrada. El primer candidato es la consulta periódica a los transportistas.

## 11. Qué necesito de ti

1. Tu visto bueno al monolito modular y al orden de construcción.
2. Una persona de contacto para el SGA de Los Ángeles, la hoja de Zaragoza y el ERP.
3. Una fecha para decidir la base de datos y la autenticación.

## Fuentes

**Internas:** [`BRIEFING.md`](../BRIEFING.md), [`domainRules.md`](../memory-bank/domainRules.md) y [`techContext.md`](../memory-bank/techContext.md).

**Externas**, consultadas el 28 de diciembre de 2026:

- [FastAPI — Bigger Applications][fa-big]
- [FastAPI — CORS][fa-cors]
- [FastAPI — Settings and Environment Variables][fa-set]
- [FastAPI Best Practices][fa-bp], guía de la comunidad

[fa-big]: https://fastapi.tiangolo.com/tutorial/bigger-applications/
[fa-cors]: https://fastapi.tiangolo.com/tutorial/cors/
[fa-set]: https://fastapi.tiangolo.com/advanced/settings/
[fa-bp]: https://github.com/zhanymkanov/fastapi-best-practices

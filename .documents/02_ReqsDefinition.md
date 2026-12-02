## DEFINICIÓN DE REQUERIMIENTOS

> 02_ReqsDefinition.md

---

### Diccionario de Lenguaje de Negocio (Opcional)

> Términos de alta relevancia dentro del contexto del negocio que participan en los procesos, funcionalidades y reglas descritas en este documento.

| Término | Definición | Observaciones |
| ------- | ---------- | ------------- |
| POS | Punto de Venta | Origen de la petición al módulo |
| LMS | Sistema que gestiona el programa de lealtad de los clientes | Se consulta mediante API REST |
| Club Comex | Programa de lealtad (tarjeta / perfil del cliente) | Su perfil se considera para evaluar la promoción |
| Promoción | Descuento del programa de lealtad, de acuerdo a los parámetros de la promoción | — |
| Cupón | Elemento del proceso de venta | Pendiente confirmar si llega al módulo |
| SKU | Identificador de artículo incluido en la venta | — |

---

### Matriz de Requerimientos Funcionales

> Flujo(s) e interacción de funciones, procedimientos y/o acciones requeridas para la solución.

> **Guía**

> **ID:** Nomenclatura Ejemplo `RF00`. | 
> **Nombre Módulo / Elemento:** Nombre del módulo, proceso, pantalla, integración o componente involucrado. |

> **Preexistencia y Funcionamiento Actual:** Descripción del comportamiento actual o referencia al sistema existente. |
> **Descripción:** Acción (Integrar / Modificar / Eliminar), indicando propósito(s), función(es) y objetivo(s).

> **Clasificación:** Nivel de impacto o complejidad (`Bajo`, `Medio`, `Alto`).

| ID   | Nombre Módulo / Elemento | Preexistencia y Funcionamiento Actual | Descripción                                                                          | Clasificación       |
| ---- | ------------------------ | ------------------------------------- | ------------------------------------------------------------------------------------ | ------------------- |
| RF01 | Módulo intermediario POS–LMS (aplicativo background, console .NET) | El POS valida la tarjeta Club Comex, los artículos, el cupón y la vigencia de la promoción, y aplica el descuento. | **Integrar** un módulo que reciba del POS los datos de la venta (id de cliente Club Comex y lista de SKUs). | Pendiente |
| RF02 | Integración con el LMS | El LMS gestiona el programa de lealtad de los clientes. | **Integrar** la consulta al LMS mediante API REST, con los datos recibidos del POS, para obtener la promoción aplicable. | Pendiente |
| RF03 | Respuesta al POS | El POS aplica el descuento a los artículos participantes. | **Integrar** la devolución al POS de una respuesta con la promoción para su aplicación. Si no existe promoción aplicable, responder "no hay promocion". | Pendiente |
| RF04 | Bitácora de transacciones | No documentado. | **Integrar** el registro de cada transacción en una bitácora. | Pendiente |

---

### Matriz de Reglas de Negocio

> Restricciones, validaciones y lógicas obligatorias que deben cumplirse dentro de la operación del negocio.

> **Guía**

> **ID:** Nomenclatura `NE00`. |
> **Nombre de la Regla:** Título representativo de la regla de negocio. |
> **Descripción Detallada de la Regla:** Explicación completa de la restricción, validación o comportamiento obligatorio.

| ID   | Nombre de la Regla | Descripción Detallada de la Regla |
| ---- | ------------------ | --------------------------------- |
| NE01 | Promoción según perfil del cliente | La promoción se evalúa considerando el perfil del cliente Club Comex asignado a la venta. |
| NE02 | Sin promoción aplicable | Si no existe una promoción aplicable, el módulo responde "no hay promocion". |
| NE03 | Registro de transacciones | Cada transacción se registra en una bitácora. |

> **Pendiente**: Reglas de vigencia, cupón y parámetros de la promoción (hoy validadas por el POS). No está confirmado si pasan al módulo.

---

### Matriz de Requerimientos No Funcionales

> Características de calidad y restricciones técnicas que debe cumplir la solución.

> **Guía**

> Categoria: Disponibilidad | Ejemplo :Tiempo de actividad esperado (*uptime*) y ventanas de mantenimiento.   

> Categoria: Escalabilidad: | Ejemplo :Capacidad para soportar el crecimiento de usuarios o carga de trabajo.  

> Categoria: Seguridad: | Ejemplo :Protección de la confidencialidad, integridad y disponibilidad de la información y del sistema. 

> Categoria: Trazabilidad: | Ejemplo : Monitoreo, auditoría y registro de eventos, transacciones y cambios relevantes.                

| Categoría | Requerimiento |
| --------- | ------------- |
| Disponibilidad | Pendiente de definir |
| Escalabilidad | Pendiente de definir |
| Seguridad | Pendiente de definir |
| Trazabilidad | Registrar cada transacción en una bitácora |

#### Disponibilidad

> Definir porcentaje de disponibilidad esperado.
> Especificar horarios permitidos para mantenimiento.

- Pendiente de definir.

#### Escalabilidad

> Definir capacidad proyectada de crecimiento.
> Considerar usuarios concurrentes, volumen de transacciones y almacenamiento.

- Pendiente de definir.

#### Seguridad

> Definir autenticación, autorización, cifrado y gestión de accesos.
> Considerar cumplimiento normativo y protección de datos.

- Pendiente de definir.

#### Trazabilidad

> Registrar eventos relevantes para auditoría.
> Mantener histórico de operaciones y cambios realizados.

- Cada transacción se registra en una bitácora.
- Pendiente de definir: contenido de la bitácora, retención y comportamiento ante falla o falta de respuesta del LMS.

---
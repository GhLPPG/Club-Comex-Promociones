# FORMATO ÚNICO DE REQUERIMIENTOS Y DISEÑO DE SOLUCIÓN

> "00_FURDS.md" - 
>  Formato Único de Requerimientos y Diseño de Solución

------------------------------------------------------------

## HISTORIA DE USUARIO
> 01_UserHistory.md

### HISTORIA Y PROPOSITO

> Definir el problema / necesidad desde la perspectiva del usuario 

- **Quien**: El usuario es el vendedor / cajero de la sucursal. El beneficiario final es el cliente Club Comex.
- **Que Quiere**: En base al cliente club comex que esta asignado a la venta, debe aplicar una promocion del programa de lealtad.
- **Para que**: Para que le aplique un descuento de acuerdo a los parametros de la promocion.

> **Siglas**: **POS** = Punto de Venta. **LMS** = Sistema que gestiona el programa de lealtad de los clientes.

#### Mapeo del Proceso Actual (**)

> Realizar un "walkthrough"" del proceso para conocer cómo funciona (****Opcional**) 

1. Llega el cliente y el cajero escanea la tarjeta de lealtad en el Punto de Venta
2. El sistema valida la tarjeta club comex. Devuelve la informacion del cliente / perfil club comex.
3. El vendedor ingresa los articulos al POS , ingresa el cupon y si los articulos tienen una promocion vigente aplica el descuento.
4. El POS valida que los articulos tengan una promocion, el cupon sea valido y la promocion este vigente.
5. Aplica el descuento en el POS a los articulos participantes.

> **Nota**: El cupon es parte de la nueva solucion. Pendiente confirmar si el modulo lo recibe del POS.

<br><br><br><br><br>

### OBJETIVO PRINCIPAL

> La metas funcionales concretas del proyecto

- Crear un modulo que actue como intermediario entre el POS y el LMS para poder aplicar una promocion en el POS evaluando y considerando el perfil del cliente.

#### Propuesta General de Solución (**)

> Resumen de ALTO nivel de cómo el equipo planea resolver ese problema  (****Opcional**) 

- Vamos a crear un aplicativo background (console .net) para que reciba los datos de la venta (id cliente club comex y lista sku´s) y en base a eso consulte mediante un API rest al sistema LMS y obtenga una respuesta con la promocion que a su vez devolvera al POS para su aplicacion.
- Si no existe una promocion aplicable, el componente respondera "no hay promocion".
- Cada transaccion se registrara en una bitacora.

<br><br><br><br><br>

### DETERMINAR ALCANCE

> Identificar Límites donde inicia y termina, y que se incluye y excluye explícitamente  

- **Inicia**: Cuando el modulo recibe una peticion del POS.
- **Termina**: Cuando el modulo devuelve al POS una respuesta con la promocion.
- **Incluye**: Pendiente de definir (omitido por el usuario).
- **Excluye**: Pendiente de definir (omitido por el usuario).

> **Pendientes / Supuestos**:
> - Definir lo que incluye y excluye el alcance.
> - Confirmar si el cupon llega al modulo.
> - Definir el comportamiento ante falla o falta de respuesta del LMS (solo se confirmo el caso "sin promocion").
> - No se definio una metrica de valor esperado.



------------------------------------------------------------
## DEFINICIÓN DE REQUERIMIENTOS
> 02_ReqsDefinition.md
### Diccionario de Lenguaje de Negocio (Opcional)
### Matriz de Requerimientos Funcionales
### Matriz de Reglas de Negocio
### Matriz de Requerimientos No Funcionales
#### Disponibilidad 
#### Escalabilidad
#### Seguridad
#### Trazabilidad



------------------------------------------------------------
## CRITERIOS DE ACEPTACIÓN
>  03_AcceptCriteria.md
### Escenarios "Happy Path"
### Escenarios "UnHappy Path"
### Criterios de Rechazo



------------------------------------------------------------
## DISEÑO TÉCNICO Y ESPECIFICACIONES DE LA SOLUCIÓN
> 04_TecDesign.md

### Contexto
#### Introducción
#### Interoperabilidad

### Lineamientos de Diseño y Arquitectura de Código
#### Tecnologías
#### Arquitectura
##### Separación de Responsabilidades por Capas

### Diseño UI
#### Modo de Creación de Controles
#### Estilo de Controles

### Aspectos Técnicos
#### [Datos]
##### Modelado y Almacenamiento
#### [Configuración]
###### Variables y Parámetros
#### [Interacción UI]
#### Diseño Visual y Navegación
#### [Seguridad]
##### Controles de Seguridad
#### [Manejo de Excepciones]
###### Estrategia de Gestión de Errores
#### [Procesos BackEnd]
###### Procesamiento y Servicios
#### [Integraciones Externas]
##### Integraciones con Terceros

### Flujo de Funcionamiento General
##### Diagrama de Flujo (Opcional)

### Avances
#### Estructura Actual de la Solución
#### Flujo del Funcionamiento Actual Implementado



------------------------------------------------------------
## PLAN DE DESARROLLO
> 05_PlanDev.md

### Plan de Desarrollo (Desarrollo)
#### Actividades
### Consideraciones
### Criterios para Inicio de Desarrollo
### Aprobación Técnica
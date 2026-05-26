# Especificación del Sistema de Actores de AmbientTalk

# Camilo Andres Tellez Sanguino
# 202312446
#############
# Eric
#



## Curso

ISIS-4220 Verificación de Software  
Proyecto de curso

## Tema
Sistema de actores de AmbientTalk

## Descripción del proyecto

Este proyecto presenta una especificación formal abstracta del sistema de actores que usa AmbientTalk. La idea es modelar los conceptos esenciales de su modelo de concurrencia basado en actores y verificar propiedades de seguridad sobre ese modelo usando Athena.

La especificación se enfoca en actores/vats, objetos, referencias, mensajes, buzones y estado local de los actores. El modelo captura la idea de que cada actor es dueño de sus objetos y su estado local, se comunica con otros actores a través de mensajes asíncronos, y procesa esos mensajes por turnos usando un buzón.



### `ambienttalk-core.ath`

Define el vocabulario básico del sistema de actores de AmbientTalk:

- `Actor`
- `Object`
- `Message`
- `Mailbox`
- `State`
- `Reference`

También define las funciones y predicados principales como:

- `owner-of`
- `mailbox-of`
- `state-of`
- `target-of`
- `sender-of`
- `receiver-of`
- `owns`
- `near-ref`
- `far-ref`
- `in-mailbox`
- `can-access-directly`
- `can-modify-directly`
- `addressed-to`

Este archivo tiene los axiomas básicos de propiedad, acceso local, modificación directa, referencias cercanas y lejanas, propiedad del buzón, y unicidad del estado y buzón de cada actor.

### `ambienttalk-messages.ath`

Extiende el modelo del core con el comportamiento de paso de mensajes.

Define:

- `Turn`
- `enqueue`
- `remove-message`
- `next-message`
- `sends`
- `pending-for`
- `processes`
- `processed-at`
- `before-in-mailbox`

Este archivo especifica cómo se encolan los mensajes, cómo los mensajes pendientes se relacionan con los buzones de los actores, cómo los envíos por referencia lejana meten el mensaje en el buzón del actor receptor, y cómo los actores procesan mensajes por turnos.

### `ambienttalk-properties.ath`

Tiene las propiedades verificadas principales de la especificación.

Las propiedades verificadas son:

- Los mensajes pendientes le pertenecen al actor dueño del objeto receptor.
- Los mensajes procesados van dirigidos al actor que los procesa.
- Un mensaje procesado apunta a un objeto que le pertenece al actor que lo procesa.
- Los mensajes enviados por referencias lejanas quedan en el buzón del actor receptor.
- Los mensajes enviados por referencias lejanas quedan pendientes para el actor receptor.
- Un actor procesa a lo sumo un mensaje por turno.
- Un mensaje lo procesa a lo sumo un actor en un turno dado.
- El orden del buzón solo relaciona mensajes que están dentro de ese buzón.

### `main.ath`

Archivo principal de ejecución. Carga el proyecto completo cargando `ambienttalk-properties.ath`, que a su vez carga los módulos de mensajes y del core.


## Módulos verificados

El proyecto está organizado en tres módulos de Athena:


AmbientTalk-Core
AmbientTalk-Messages
AmbientTalk-Properties

El orden de dependencias es:

AmbientTalk-Core
        ↓
AmbientTalk-Messages
        ↓
AmbientTalk-Properties
        ↓
main.ath


## Idea principal de la especificación

El modelo trata a los actores de AmbientTalk como entidades computacionales aisladas. Cada actor tiene su propio buzón y su estado local. Los objetos le pertenecen a exactamente un actor. Las referencias cercanas se usan para objetos locales, mientras que las referencias lejanas representan acceso a objetos de otro actor.

El acceso directo y la modificación directa están restringidos a objetos de propiedad local. La comunicación con objetos remotos se hace a través de paso de mensajes asíncrono. Cuando un actor manda un mensaje por una referencia lejana, el mensaje queda pendiente en el buzón del actor dueño del objeto receptor.

## Propiedades de seguridad

El proyecto verifica varias propiedades de seguridad del sistema de actores:

### Aislamiento de estado y objetos

Los actores no pueden acceder ni modificar directamente objetos que no son suyos. Esto captura el principio de aislamiento de la concurrencia basada en actores.

### Comunicación por referencia lejana

Una referencia lejana no da acceso directo a un objeto remoto. En cambio, hace que un mensaje quede en el buzón del actor dueño del objeto destino.

### Propiedad de mensajes

Si un mensaje está pendiente para un actor o es procesado por un actor, entonces el objeto receptor de ese mensaje le pertenece a ese actor.

### Procesamiento por turnos

El modelo establece que un actor puede procesar a lo sumo un mensaje por turno. Esto captura el estilo de event-loop de la ejecución de actores.

### Orden del buzón

La relación de orden del buzón solo aplica a mensajes que son miembros del mismo buzón.

## Notas

Esta es una especificación axiomática abstracta. No implementa el runtime completo de AmbientTalk ni la sintaxis y semántica completa del lenguaje. Solo se enfoca en los conceptos del sistema de actores necesarios para especificar y verificar propiedades relevantes para el proyecto del curso.


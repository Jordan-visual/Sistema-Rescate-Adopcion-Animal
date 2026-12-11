# Patrones de diseño y principios SOLID

## Singleton — GestorCasos
Mantiene una instancia coordinadora del servicio de casos dentro del proceso. Constructor privado y método `getInstance()`. No sustituye transacciones ni controles de concurrencia de la persistencia.

## Observer — NotificadorRescate
`NotificadorRescate` mantiene suscriptores que implementan `SuscriptorRescate`. Al publicarse un nuevo caso o novedad, notifica a voluntarios y veterinarios suscritos.

## Factory Method — AnimalFactory
La fábrica abstracta declara `crearAnimal()`. Las fábricas concretas crean `Perro`, `Gato` o `FaunaSilvestre`, evitando condicionales de creación en el controlador.

## SOLID
- SRP: separar gestión de casos, notificaciones y creación.
- OCP: permitir nuevas especies mediante nuevas clases/fábricas.
- LSP: las especies concretas respetan el contrato `Animal`.
- ISP: interfaces pequeñas como `SuscriptorRescate`.
- DIP: `GestorCasos` depende de `CasoRepository`, no de una base concreta.

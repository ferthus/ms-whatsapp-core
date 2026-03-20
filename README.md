# ms-whatsapp-core
Microservicio que implementa la API de WhatsApp para gestionar la conversación con el cliente.

## 🏗️ Arquitectura
![Diagrama de Arquitectura](docs/architecture/images/Architecture.jpg)


## Qué sí hace

### Resolucion multi-tenant
- Identificar al cliente
- Validar el cliente y el número de origen

### Entrada de mensaje de WhatsApp API
- Recibir webhooks de WhatsApp
- Evitar mensajes duplicados

### Procesamiento de la conversación
- Iniciar una nueva conversaion o continuar con una existente
- Gestionar la ventana de 24hrs (regla de WhatsApp)
- Gestionar el estado de la conversación

### Enrutamiento interno
- Publicar el mensaje en la cola correspondiente
- Desacoplar el lógica de negocio

### Salida del mensaje hacia WhatsApp API
- Consumir la cola de mensajes a enviar
- Manejo de errores y reintos de envío
- Enviar mensajes a WhatsApp API.

### Datos estadísticos
- Marcar el tipo de conversación
- Estimar costo diario, semanal, mensual, por número, etc


## Qué no hace
- Implementacion de la lógica de negocio
- Prosamiento NLP
- Convertir de audio a texto.
- Procesamiento de imágenes (recortes, compresión, etc).

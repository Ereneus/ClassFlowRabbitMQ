# ClassFlow — Cluster RabbitMQ

Cluster RabbitMQ de **2 nodos** de ClassFlow, levantado con Docker Compose. Lleva los eventos punto a punto entre microservicios (mensaje creado, anuncio publicado y mensaje leído → notificación) por **3 colas, cada una con su DLQ**, usando un exchange **topic** y uno **direct**.

Los productores y consumidores están en el repositorio del backend ([ClassFlowBack](https://github.com/Ereneus/ClassFlowBack)). El streaming de eventos va por la plataforma Kafka ([ClassFlowKafka](https://github.com/Ereneus/ClassFlowKafka)), que complementa a RabbitMQ sin modificarlo.

## Arquitectura

| Componente | Imagen | Rol |
|---|---|---|
| `rabbitmq-1` | `rabbitmq:3.13-management-alpine` | Primer nodo del cluster. Panel en `http://<host>:15672`. |
| `rabbitmq-2` | `rabbitmq:3.13-management-alpine` | Se une al cluster cuando `rabbitmq-1` está sano. Panel en `http://<host>:15673`. |

- Los nodos forman el cluster con *peer discovery* `classic_config` ([rabbitmq/rabbitmq.conf](rabbitmq/rabbitmq.conf)) y comparten la Erlang cookie (`RABBITMQ_ERLANG_COOKIE`).
- `cluster_partition_handling = autoheal`: con 2 nodos ningún lado tiene mayoría tras una partición de red. `autoheal` deja seguir a ambos y, al reconectarse, reinicia el lado perdedor para volver a un solo estado.
- Los microservicios corren en otra instancia y conocen los 2 nodos por la IP privada de esta (`amqp://...@<IP>:5672,amqp://...@<IP>:5673`). Se conectan a uno al azar y se pasan al otro si cae.

**Topología** (la declaran `ms-message` y `ms-notification` al arrancar):

| Exchange (tipo) | Routing / binding key | Cola | DLQ | Uso |
|---|---|---|---|---|
| `classflow.events` (`topic`) | `message.created` | `classflow.messages.created` | `classflow.messages.dlq` | Mensaje nuevo: alerta al destinatario |
| `classflow.events` (`topic`) | publica `announcement.published`, enlaza `announcement.*` | `classflow.announcements.published` | `classflow.announcements.dlq` | Anuncio publicado: notificación del curso o general |
| `classflow.direct` (`direct`) | `message.read` | `classflow.messages.read` | `classflow.messages.read.dlq` | Mensaje leído: aviso al remitente |

Las tres colas de trabajo tienen `x-dead-letter-exchange=classflow.dlx` (exchange `topic`) y como `x-dead-letter-routing-key` el nombre de su DLQ. `ms-notification` confirma cada mensaje a mano: un evento inválido, o uno que falla dos veces, se rechaza y RabbitMQ lo mueve a la DLQ de su cola.

Son colas clásicas: cada una vive en el nodo donde se declaró y el otro nodo la expone a los clientes.

## Puesta en marcha

Requisitos: Docker con Docker Compose v2.

```bash
cp .env.example .env                              # y completar las claves
docker compose up -d
docker compose exec rabbitmq-1 rabbitmq-diagnostics cluster_status   # deben aparecer los 2 nodos
```

Variables de `.env`:

| Variable | Descripción |
|---|---|
| `RABBITMQ_USER` / `RABBITMQ_PASSWORD` | Usuario del broker y del panel. El backend debe usar los mismos valores. Clave: `openssl rand -hex 16` (solo letras y números, va dentro de la URL AMQP). |
| `RABBITMQ_ERLANG_COOKIE` | Secreto compartido por los nodos para formar el cluster. `openssl rand -hex 32`. |

### Despliegue en AWS EC2 (instancia propia)

El cluster corre solo en la instancia `classflow-rabbitmq` (t3.small basta para 2 nodos). El backend está en `classflow-back`, en la misma VPC, y entra por los puertos AMQP publicados.

| Puerto | Origen permitido (Security Group `classflow-rabbitmq-sg`) | Uso |
|---|---|---|
| `5672` | Security Group del backend (`classflow-back-sg`) | AMQP de `rabbitmq-1` |
| `5673` | Security Group del backend (`classflow-back-sg`) | AMQP de `rabbitmq-2` |
| `15672-15673` | IP del administrador | Paneles de administración |
| `22` | IP del administrador | SSH |

El tráfico Erlang entre nodos (`4369`, `25672`) no se publica: los 2 nodos se comunican por la red Docker local de la instancia. En el backend se configura `RABBITMQ_HOST=<IP privada de esta instancia>`.

Separar RabbitMQ en su propia instancia no cambia la topología: solo cambia dónde corre el cluster y por qué dirección llegan los clientes.

## Pruebas

- **Cluster:** en el panel, *Overview → Nodes* muestra los 2 nodos en ejecución.
- **Caída de un nodo:** `docker compose stop rabbitmq-2`. Los microservicios conectados a ese nodo (puerto 5673) se reconectan a `rabbitmq-1` (puerto 5672). Una cola que vivía en `rabbitmq-2` no está disponible hasta que el nodo vuelve con `docker compose start rabbitmq-2`.
- **DLQ:** desde el panel, *Exchanges → exchange → Publish message* con `content_type=application/json` y un payload incompleto. El mensaje termina en la DLQ de su cola (*Queues and Streams*, columna *Ready*; el header `x-death` indica la cola de origen):

  | Exchange | Routing key | Payload inválido | DLQ |
  |---|---|---|---|
  | `classflow.direct` | `message.read` | `{"messageId": 1, "subject": "prueba"}` | `classflow.messages.read.dlq` |
  | `classflow.events` | `announcement.published` | `{"announcementId": 1}` | `classflow.announcements.dlq` |
  | `classflow.events` | `message.created` | `{"messageId": 1, "subject": "x"}` | `classflow.messages.dlq` |

## Estructura

```
.
├── docker-compose.yml        # rabbitmq-1 y rabbitmq-2
├── rabbitmq/rabbitmq.conf    # Formación del cluster y manejo de particiones
├── .env.example              # Variables a copiar en .env
└── README.md
```

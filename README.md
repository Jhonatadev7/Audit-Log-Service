# 📋 Audit Log Service

Rastreamento imutável de ações do usuário com paginação, filtros e export CSV para compliance.

## 🛠 Tecnologias
- Kotlin + Spring Boot 3.2
- Apache Kafka (consumo de eventos)
- PostgreSQL (armazenamento imutável com índices)

## 📋 Funcionalidades
- Registro de ações via API direta ou consumo de eventos Kafka
- Histórico por usuário com paginação
- Histórico completo por entidade (ORDER, USER, PRODUCT...)
- Filtro por intervalo de datas
- Export de logs em CSV para compliance

## 🚀 Como rodar

```bash
docker-compose up -d
./gradlew bootRun
```

## 📡 Endpoints

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/audit/log` | Registra ação manualmente |
| GET | `/api/audit/user/{userId}` | Logs do usuário (paginado) |
| GET | `/api/audit/entity/{type}/{id}` | Histórico de uma entidade |
| GET | `/api/audit/range?from=&to=` | Logs por intervalo de data |
| GET | `/api/audit/export/{userId}` | Export CSV para compliance |

### Exemplo de registro
```json
POST /api/audit/log
{
  "userId": "user-123",
  "action": "DELETE",
  "entityType": "ORDER",
  "entityId": "order-456",
  "description": "Order cancelled by user",
  "ipAddress": "192.168.1.1"
}
```

---
> Projeto desenvolvido por **Jhonata Breno** — Estudante de ADS | Backend Developer

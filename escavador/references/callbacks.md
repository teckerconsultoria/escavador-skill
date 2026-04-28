# Callbacks — Listar, Validar, Configurar Webhooks

---

## Configurar URL de callback

1. Acessar https://api.escavador.com/callbacks no painel
2. Cadastrar URL HTTPS do seu servidor
3. Gerar token de segurança para validar autenticidade

O Escavador envia o token de segurança no header `Authorization` de cada callback.
Valide sempre se o token recebido bate com o token que você gerou.

---

## Listar callbacks recebidos

```http
GET /api/v2/callbacks
```

**Custo: Grátis**

### Parâmetros de filtro (todos opcionais)

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `data_minima` | datetime | Ex: `2024-01-01 00:00:00` (UTC) |
| `data_maxima` | datetime | Ex: `2024-12-31 23:59:59` (UTC) |
| `evento` | string | Tipo do evento. Ex: `resultado_busca_assincrona` |
| `item_tipo` | string | Tipo do item. Ex: `busca_assincrona` |
| `item_id` | integer | ID do item específico |
| `status` | string | `sucesso` ou `erro` |

```bash
curl -X GET "https://api.escavador.com/api/v2/callbacks?status=sucesso&data_minima=2024-01-01+00:00:00" \
  -H "Authorization: Bearer {token}" \
  -H "X-Requested-With: XMLHttpRequest"
```

```python
from escavador import Callback
import datetime

response = Callback().callbacks(
    data_minima=datetime.datetime(2024, 1, 1),
    status="sucesso"
)
```

### Resposta

```json
{
  "paginator": {
    "total": 2,
    "total_pages": 1,
    "current_page": 1,
    "per_page": 20
  },
  "links": { "prev": null, "next": null },
  "items": [
    {
      "id": 1,
      "uuid": "027efc36...",
      "evento": "resultado_processo_async",
      "url": "https://seu-servidor.com/webhook",
      "attempts": 1,
      "delivered_at": "2024-01-15 10:30:00",
      "status": "Sucesso",
      "resultado": { ... }
    }
  ]
}
```

---

## Eventos principais

| Evento | Quando ocorre |
|--------|---------------|
| `resultado_processo_async` | Atualização de processo concluída |
| `resultado_busca_assincrona` | Busca assíncrona finalizada (v1) |
| `diario_movimentacao_nova` | Nova movimentação em diário monitorado |
| `update_time` | Atualização de monitoramento de tribunal |

---

## Boas práticas para receber callbacks

```python
# Exemplo de endpoint Flask para receber callbacks
from flask import Flask, request, abort

app = Flask(__name__)
ESCAVADOR_TOKEN = "seu_token_de_seguranca"

@app.route("/webhook", methods=["POST"])
def webhook():
    # 1. Validar autenticidade
    auth = request.headers.get("Authorization", "")
    if auth != f"Bearer {ESCAVADOR_TOKEN}":
        abort(401)

    # 2. Processar o payload
    data = request.json
    evento = data.get("event")

    if evento == "resultado_processo_async":
        numero_cnj = data.get("numero_processo")
        status = data.get("status")
        # processar...

    # 3. Responder rápido (processar pesado em background)
    return "", 200
```

**Regras importantes:**
- Responder sempre HTTP 200, mesmo que não processe o evento
- O Escavador vai retentar em caso de falha
- Processar tarefas pesadas de forma assíncrona (fila, task worker)
- Implementar idempotência — o mesmo callback pode chegar mais de uma vez
- Registrar logs de recebimento para auditoria

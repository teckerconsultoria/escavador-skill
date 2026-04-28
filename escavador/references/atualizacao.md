# Atualização de Processos — Fluxo Assíncrono, Lote, Status

A atualização envia robôs diretamente aos sistemas dos tribunais. É assíncrona:
a resposta imediata é só um `id` e status `PENDENTE`. O resultado chega depois
via polling ou webhook.

Use também para **incluir na base** processos que retornam 404 na busca por CNJ.

---

## 1. Solicitar atualização de um processo

```http
POST /api/v2/processos/numero_cnj/{numero}/solicitar-atualizacao
```

### Parâmetros (body JSON — todos opcionais)

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `enviar_callback` | integer | `1` = notificar via webhook quando concluir |
| `documentos_publicos` | integer | `1` = baixar documentos públicos. Não combina com `autos=1` |
| `autos` | integer | `1` = baixar autos completos (restritos). Requer auth no tribunal |
| `utilizar_certificado` | boolean | `1` = usar certificado digital A1 cadastrado na conta |
| `certificado_id` | integer | ID do certificado específico. Se omitido, seleciona aleatoriamente |
| `usuario` | string | Usuário do tribunal. Alternativa ao certificado quando `autos=1` |
| `senha` | string | Senha do tribunal. Alternativa ao certificado quando `autos=1` |
| `documentos_especificos` | string | `INICIAIS` = só documentos da primeira data (reduz custo) |

```bash
# Atualização simples com callback
curl -X POST "https://api.escavador.com/api/v2/processos/numero_cnj/1234567-89.2023.8.26.0100/solicitar-atualizacao" \
  -H "Authorization: Bearer {token}" \
  -H "X-Requested-With: XMLHttpRequest" \
  -H "Content-Type: application/json" \
  -d '{"enviar_callback": 1}'

# Com download de autos via certificado
curl -X POST "https://api.escavador.com/api/v2/processos/numero_cnj/1234567-89.2023.8.26.0100/solicitar-atualizacao" \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{"autos": 1, "utilizar_certificado": 1, "enviar_callback": 1}'
```

### Resposta imediata (202)

```json
{
  "id": 125,
  "status": "PENDENTE",
  "numero_cnj": "1234567-89.2023.8.26.0100",
  "criado_em": "2023-05-10T19:09:43+00:00",
  "concluido_em": null
}
```

---

## 2. Consultar status da atualização

```http
GET /api/v2/processos/numero_cnj/{numero}/status-atualizacao
```

```bash
curl -X GET "https://api.escavador.com/api/v2/processos/numero_cnj/1234567-89.2023.8.26.0100/status-atualizacao" \
  -H "Authorization: Bearer {token}" \
  -H "X-Requested-With: XMLHttpRequest"
```

### Possíveis valores de `status`

| Status | Significado |
|--------|-------------|
| `PENDENTE` | Robôs ainda buscando no tribunal |
| `SUCESSO` | Dados atualizados, disponíveis na rota principal |
| `NAO_ENCONTRADO` | Processo não encontrado no tribunal (físico, segredo de justiça, arquivado) |
| `ERRO` | Falha ao tentar atualizar (tribunal instável, CAPTCHA, credenciais inválidas) |

### Resposta

```json
{
  "numero_cnj": "1234567-89.2023.8.26.0100",
  "data_ultima_verificacao": "2023-05-10T18:56:24+00:00",
  "tempo_desde_ultima_verificacao": "há 1 minuto",
  "ultima_verificacao": {
    "id": 125,
    "status": "SUCESSO",
    "criado_em": "2023-05-10T18:54:24+00:00",
    "concluido_em": "2023-05-10T18:56:33+00:00"
  }
}
```

---

## 3. Atualização em lote

Para múltiplos processos de uma só vez.

```http
POST /api/v2/processos/lote/solicitar-atualizacao
```

### Body

```json
{
  "processos": "[{\"numero_cnj\": \"0000000-00.0000.0.00.0000\"}, {\"numero_cnj\": \"1111111-11.1111.1.11.1111\"}]",
  "enviar_callback": 1,
  "ignorar_atualizados": 1
}
```

**Parâmetro `ignorar_atualizados`:** `1` = processos com atualização recente ou em
andamento são ignorados silenciosamente, sem gerar erro no lote.

**Cobrança:** individual por processo criado no lote.

### Consultar status do lote

```http
GET /api/v2/processos/lote/{id}/status
```

```bash
curl -X GET "https://api.escavador.com/api/v2/processos/lote/56/status" \
  -H "Authorization: Bearer {token}"
```

### Resposta do lote

```json
{
  "id": 56,
  "status_geral": "FINALIZADO",
  "criado_em": "2026-02-10T14:22:25+00:00",
  "total": 3,
  "pendente": 0,
  "sucesso": 2,
  "nao_encontrado": 0,
  "erro": 1,
  "processos": {
    "pendente": [],
    "sucesso": [
      {"numero_cnj": "08025173520198230010"},
      {"numero_cnj": "30012639320168060072"}
    ],
    "nao_encontrado": [],
    "erro": [
      {"numero_cnj": "10300069720158260114", "motivo": "LOGIN_INVALIDO"}
    ]
  }
}
```

**`status_geral`:** `PENDENTE` | `FINALIZADO`

---

## Fluxo recomendado: polling vs. webhook

**Webhook (recomendado para produção):**
1. Configurar URL de callback no painel (ver `references/callbacks.md`)
2. Passar `enviar_callback: 1` ao solicitar atualização
3. Receber POST no seu servidor quando concluir
4. Consultar os dados atualizados via `GET /processos/numero_cnj/{numero}`

**Polling (aceitável para scripts pontuais):**
```python
import time, requests

headers = {"Authorization": "Bearer {token}", "X-Requested-With": "XMLHttpRequest"}

# Solicitar
r = requests.post(
    "https://api.escavador.com/api/v2/processos/numero_cnj/1234567-89.2023.8.26.0100/solicitar-atualizacao",
    headers=headers
)

# Aguardar
while True:
    r = requests.get(
        "https://api.escavador.com/api/v2/processos/numero_cnj/1234567-89.2023.8.26.0100/status-atualizacao",
        headers=headers
    )
    status = r.json().get("ultima_verificacao", {})
    if status and status["status"] != "PENDENTE":
        break
    time.sleep(15)  # Respeitar rate limit
```

Evitar polling com intervalos menores que 10s — consome créditos e pode atingir rate limit.

# Core — Auth, Headers, Paginação, Créditos

## Autenticação

Toda requisição exige Bearer Token no header:

```http
Authorization: Bearer {seu_token}
X-Requested-With: XMLHttpRequest
```

Token gerado em: https://api.escavador.com/tokens
- Clicar em **+ Criar Token**, nomear, copiar imediatamente (exibido uma única vez)
- Token pode ser revogado a qualquer momento no painel

**Nunca expor o token em código client-side (frontend).** A API é server-to-server.

---

## Rate Limit

- **500 requisições por minuto**
- Header de resposta: `X-RateLimit-Limit` e `X-RateLimit-Remaining`
- Em caso de `429`, aguardar antes de retentar

---

## Créditos

Cada endpoint tem custo em créditos (centavos). O custo da requisição vem no header
de resposta:

```
Creditos-Utilizados: 600
```

Consultar saldo e recarregar: https://api.escavador.com/painel
Ver preços por rota: https://api.escavador.com/servicos

Endpoints marcados como **Grátis** na documentação não consomem créditos
(ex: `GET /api/v2/callbacks`).

---

## Paginação

A API v2 usa dois formatos de paginação dependendo do endpoint.

### Paginação por cursor (envolvidos, movimentações)

Resposta inclui `links.next` com cursor embutido:

```json
{
  "items": [...],
  "links": {
    "next": "https://api.escavador.com/api/v2/envolvido/processos?cursor=eyJ..."
  },
  "paginator": { "per_page": 20 }
}
```

Para paginar: fazer GET no valor de `links.next`. Parar quando `links.next` for `null`.

**Exemplo Python (SDK):**
```python
from escavador.v2 import Processo

envolvido, processos = Processo.por_cnpj(cnpj="00653149000170")
while processos:
    for p in processos:
        print(p.numero_cnj)
    processos = processos.continuar_busca()
```

### Paginação numerada (callbacks)

```json
{
  "paginator": {
    "total": 50,
    "total_pages": 2,
    "current_page": 1,
    "per_page": 20
  },
  "links": { "prev": null, "next": "...?page=2" }
}
```

---

## Exemplo de requisição completa (curl)

```bash
curl -X GET "https://api.escavador.com/api/v2/envolvido/processos?cpf_cnpj=00653149000170" \
  -H "Authorization: Bearer {token}" \
  -H "X-Requested-With: XMLHttpRequest" \
  -H "Accept: application/json"
```

---

## Configurar URL de callback (webhook)

Para receber notificações assíncronas:
1. Acessar https://api.escavador.com/callbacks no painel
2. Cadastrar a URL do seu servidor (deve ser HTTPS)
3. Gerar token de segurança para validar que callbacks vêm do Escavador
4. O Escavador envia o token no header `Authorization` de cada callback

Detalhes em `references/callbacks.md`.

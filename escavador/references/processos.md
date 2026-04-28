# Processos — Busca por CNJ, Movimentações, Documentos, Autos

---

## 1. Buscar processo por número CNJ

```http
GET /api/v2/processos/numero_cnj/{numero}
```

O número CNJ **deve** estar no formato `0000000-00.0000.0.00.0000`.

```bash
curl -X GET "https://api.escavador.com/api/v2/processos/numero_cnj/1234567-89.2023.8.26.0100" \
  -H "Authorization: Bearer {token}" \
  -H "X-Requested-With: XMLHttpRequest"
```

```python
from escavador.v2 import Processo
processo = Processo.por_numero("1234567-89.2023.8.26.0100")
```

**Retorna 404?** O processo não está na base do Escavador ainda. Use
`solicitar-atualizacao` (ver `references/atualizacao.md`) para que os robôs busquem
diretamente no tribunal e incluam na base.

**Campo `data_ultima_verificacao`:** indica quando os robôs verificaram o processo
pela última vez. Se for antiga, o processo pode estar desatualizado — solicite
atualização.

### Estrutura resumida da resposta

```json
{
  "numero_cnj": "1234567-89.2023.8.26.0100",
  "data_inicio": "2023-01-15",
  "data_ultima_movimentacao": "2023-11-20",
  "data_ultima_verificacao": "2023-11-20T10:30:00+00:00",
  "fontes": [
    {
      "id": 1,
      "nome": "Tribunal de Justiça de São Paulo",
      "sigla": "TJSP",
      "sistema": "ESAJ",
      "instancia": "PRIMEIRO_GRAU",
      "grau": 1,
      "segredo_justica": false,
      "arquivado": false,
      "capa": { ... },
      "envolvidos": [ ... ],
      "quantidade_movimentacoes": 8
    }
  ]
}
```

---

## 2. Movimentações de um processo

```http
GET /api/v2/processos/numero_cnj/{numero}/movimentacoes
```

Retorna movimentações ordenadas da mais recente para a mais antiga. Paginação por cursor.

```bash
curl -X GET "https://api.escavador.com/api/v2/processos/numero_cnj/1234567-89.2023.8.26.0100/movimentacoes" \
  -H "Authorization: Bearer {token}" \
  -H "X-Requested-With: XMLHttpRequest"
```

```python
from escavador.v2 import Processo

resultado = Processo.movimentacoes(numero_cnj="1234567-89.2023.8.26.0100")
while resultado:
    for mov in resultado:
        print(f"{mov.data} — {mov.tipo}: {mov.conteudo}")
    resultado = resultado.continuar_busca()
```

### Estrutura de cada movimentação

```json
{
  "id": 123,
  "data": "2023-11-20",
  "tipo": "Despacho",
  "conteudo": "Texto completo da movimentação",
  "fonte_id": 1
}
```

---

## 3. Documentos públicos

```http
GET /api/v2/processos/numero_cnj/{numero}/documentos-publicos
```

Lista documentos públicos disponíveis para download. Gratuitos, sem necessidade de
certificado digital.

```bash
curl -X GET "https://api.escavador.com/api/v2/processos/numero_cnj/1234567-89.2023.8.26.0100/documentos-publicos" \
  -H "Authorization: Bearer {token}" \
  -H "X-Requested-With: XMLHttpRequest"
```

---

## 4. Autos do processo (documentos restritos)

```http
GET /api/v2/processos/numero_cnj/{numero}/autos
```

Requer autenticação no tribunal via **certificado digital A1 (e-CPF)** cadastrado
previamente em https://api.escavador.com/certificados.

O dono do certificado **deve ser advogado** com CPF cadastrado no tribunal correspondente.

```bash
curl -X GET "https://api.escavador.com/api/v2/processos/numero_cnj/1234567-89.2023.8.26.0100/autos" \
  -H "Authorization: Bearer {token}" \
  -H "X-Requested-With: XMLHttpRequest"
```

A resposta retorna uma lista de documentos, cada um com um campo `links.api` para
download individual.

Para **solicitar** o download dos autos via atualização assíncrona, ver
`references/atualizacao.md` (parâmetros `autos=1` e `utilizar_certificado=1`).

---

## Formato CNJ

O número CNJ segue o padrão `NNNNNNN-DD.AAAA.J.TT.OOOO`:

| Segmento | Significado |
|----------|-------------|
| `NNNNNNN` | Número do processo (7 dígitos) |
| `DD` | Dígitos verificadores (2 dígitos) |
| `AAAA` | Ano de ajuizamento (4 dígitos) |
| `J` | Justiça (1=STF, 2=CNJ, 3=STJ, 4=Federal, 5=Trabalho, 6=Eleitoral, 7=Militar, 8=Estadual, 9=Militar Estadual) |
| `TT` | Tribunal (2 dígitos) |
| `OOOO` | Origem/vara (4 dígitos) |

Exemplos válidos: `1234567-89.2023.8.26.0100`, `0018063-19.2013.8.26.0002`

# Envolvidos — Busca de Processos por Pessoa ou Empresa

Endpoints para encontrar processos a partir de quem está envolvido neles.
Todos usam paginação por cursor. Ver `core.md` para detalhes de paginação.

**Base:** `GET /api/v2/envolvido/processos`

---

## Parâmetros de busca (mutuamente exclusivos)

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `nome` | string | Nome da pessoa física ou razão social |
| `cpf_cnpj` | string | CPF (11 dígitos) ou CNPJ (14 dígitos), com ou sem formatação |
| `oab_numero` | integer | Número da OAB do advogado |
| `oab_estado` | string | UF da OAB (obrigatório se `oab_numero` informado). Ex: `SP` |

## Parâmetros opcionais (para todos)

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `ordena_por` | string | `INICIO` ou `ULTIMA_MOVIMENTACAO` |
| `ordem` | string | `ASC` ou `DESC` |
| `tribunais` | string | Siglas separadas por vírgula para filtrar. Ex: `TJSP,TRF1` |
| `cursor` | string | Token de paginação (vem em `links.next` da resposta anterior) |

---

## Por nome

```bash
GET /api/v2/envolvido/processos?nome=Ministério%20Público%20Federal
```

```python
from escavador.v2 import Processo
envolvido, processos = Processo.por_nome(nome="João da Silva")
```

**Atenção com homônimos:** se o nome não é único no Brasil, podem retornar processos
de pessoas diferentes. Quando possível, prefira busca por CPF/CNPJ. Se só tiver o
nome, filtre por estado (`tribunais=TJSP` etc.) para reduzir falsos positivos.
Ver: https://suporte-api.escavador.com (artigo "Algoritmo de Match")

---

## Por CPF ou CNPJ

```bash
GET /api/v2/envolvido/processos?cpf_cnpj=03636198000192
```

```python
from escavador.v2 import Processo

# CNPJ — aceita com ou sem formatação
envolvido, processos = Processo.por_cnpj(cnpj="00.653.149/0001-70")

# CPF
envolvido, processos = Processo.por_cpf(cpf="123.456.789-00")
```

---

## Por OAB

```bash
GET /api/v2/envolvido/processos?oab_numero=12345&oab_estado=SP
```

```python
from escavador import CriterioOrdenacao, Ordem
from escavador.v2 import Processo

advogado, processos = Processo.por_oab(
    numero=12345,
    estado="SP",
    ordena_por=CriterioOrdenacao.INICIO,
    ordem=Ordem.DESC
)
```

---

## Estrutura da resposta

```json
{
  "envolvido_encontrado": {
    "nome": "João da Silva",
    "tipo_pessoa": "FISICA",
    "quantidade_processos": 42
  },
  "items": [
    {
      "numero_cnj": "1234567-89.2023.8.26.0100",
      "titulo_polo_ativo": "João da Silva",
      "titulo_polo_passivo": "Empresa XYZ Ltda",
      "ano_inicio": 2023,
      "data_inicio": "2023-01-15",
      "data_ultima_movimentacao": "2023-11-20",
      "quantidade_movimentacoes": 8,
      "fontes_tribunais_estao_arquivadas": false,
      "data_ultima_verificacao": "2023-11-20T10:30:00+00:00",
      "fontes": [
        {
          "nome": "Tribunal de Justiça de São Paulo",
          "sigla": "TJSP",
          "tipo": "TRIBUNAL",
          "grau": 1,
          "grau_formatado": "Primeiro Grau",
          "sistema": "ESAJ",
          "capa": {
            "classe": "PROCEDIMENTO COMUM CÍVEL",
            "assunto": "INDENIZAÇÃO POR DANO MORAL",
            "orgao_julgador": "1ª Vara Cível",
            "valor_causa": { "valor": "10000.00", "moeda": "R$" },
            "data_distribuicao": "2023-01-15"
          },
          "envolvidos": [...]
        }
      ]
    }
  ],
  "links": {
    "next": "https://api.escavador.com/api/v2/envolvido/processos?cursor=eyJ..."
  },
  "paginator": { "per_page": 20 }
}
```

**Campo `tipo_pessoa`:** `FISICA` | `JURIDICA`
**Campo `polo` dos envolvidos:** `ATIVO` | `PASSIVO` | `NENHUM` | `DESCONHECIDO` | `ADVOGADO`

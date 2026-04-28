# escavador — Claude Code Skill

Skill para Claude Code integrar com a **API v2 do Escavador** — a API brasileira de dados judiciais.

Cobre todos os tribunais do Brasil: estaduais, federais, trabalhistas e superiores.

---

## Instalação

### Via `.skill` (recomendado)

```bash
claude skill install escavador.skill
```

### Manual

Copie a pasta `escavador/` para `.claude/skills/` no seu projeto:

```bash
cp -r escavador/ .claude/skills/escavador/
```

---

## O que esta skill faz

Quando acionada, a skill guia o Claude Code a:

1. **Verificar credenciais** — checa memória → `$ESCAVADOR_API_KEY` → `.env` → pergunta ao usuário
2. **Rotear a tarefa** — decide automaticamente entre abordagem síncrona, assíncrona ou webhook
3. **Carregar a referência correta** — apenas o arquivo relevante para a tarefa
4. **Construir e executar** — chamada HTTP ou SDK Python, com tratamento de erros

### Casos de uso cobertos

| Tarefa | Abordagem |
|--------|-----------|
| Buscar processo por CNJ | GET síncrono |
| Buscar por CPF / CNPJ / OAB | Envolvidos + paginação cursor |
| Processo não está na base (404) | Solicitar atualização assíncrona |
| Receber resultado via webhook | Callbacks + validação |
| Baixar autos processuais | Atualização com certificado A1 |

---

## Triggers

A skill é acionada automaticamente quando o usuário menciona:

- Escavador, API Escavador
- Processos judiciais, CNJ, movimentações
- CPF, CNPJ, OAB, partes de processo
- Tribunais brasileiros (TJSP, TRF, TST, etc.)
- Callbacks/webhooks jurídicos
- Autos processuais, documentos públicos

---

## Autenticação

Token Bearer obtido em https://api.escavador.com/tokens

Configurar como variável de ambiente:

```bash
export ESCAVADOR_API_KEY="seu_token_aqui"
```

Ou no `.env` do projeto (`legal_gateway/.env` se usar este monorepo).

---

## Estrutura

```
escavador/
├── SKILL.md                    ← Skill principal (workflow + roteamento)
└── references/
    ├── core.md                 ← Auth, headers, paginação, créditos
    ├── processos.md            ← Busca por CNJ, movimentações, documentos, autos
    ├── envolvidos.md           ← Busca por CPF, CNPJ, OAB, nome
    ├── atualizacao.md          ← Fluxo assíncrono, lote, polling, certificado A1
    └── callbacks.md            ← Webhooks, validação, eventos
```

---

## Referências

- [Documentação API Escavador](https://api.escavador.com/docs)
- [Painel de tokens](https://api.escavador.com/tokens)
- [SDK Python](https://pypi.org/project/escavador/)

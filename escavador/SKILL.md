---
name: escavador
description: >
  Use esta skill para qualquer tarefa envolvendo a API v2 do Escavador — a API
  brasileira de dados judiciais. Acione sempre que o usuário mencionar Escavador,
  processos judiciais, consulta por CNJ, CPF, CNPJ, OAB, movimentações processuais,
  atualização de processos nos tribunais, documentos públicos, autos processuais,
  lote de processos, callbacks/webhooks jurídicos, ou queira integrar dados do
  judiciário brasileiro em código. Também acione para dúvidas sobre autenticação,
  créditos, rate limit, paginação ou SDK Python da API do Escavador. Acione mesmo
  que o usuário não mencione "Escavador" explicitamente — qualquer referência a
  dados judiciais brasileiros, tribunais, processos ou partes processuais deve
  disparar esta skill.
---

# Escavador API v2

API brasileira de dados judiciais. Cobre todos os tribunais do Brasil — estaduais,
federais, trabalhistas e superiores.

**Base URL:** `https://api.escavador.com/api/v2`
**Rate limit:** 500 req/min
**Custo:** header `Creditos-Utilizados` em cada resposta
**SDK Python:** `pip install escavador` → `from escavador.v2 import Processo`

---

## Quando usar

Acione esta skill quando a tarefa envolver **qualquer** um dos casos abaixo:

### Consultas a processos judiciais
- Busca de processo por número CNJ
- Movimentações processuais, histórico, datas
- Documentos públicos ou autos (requer certificado digital A1)
- Verificar se processo existe na base ou solicitar inclusão

### Busca por pessoa ou entidade
- Processos por CPF, CNPJ, nome ou OAB
- Paginação de resultados de envolvidos
- Contagem de processos de um advogado ou parte

### Operações assíncronas e monitoramento
- Atualização de processo nos tribunais (robôs)
- Acompanhamento de status de atualização (polling ou webhook)
- Lote de atualizações simultâneas
- Configurar e validar callbacks/webhooks jurídicos

### Integração e infraestrutura
- Configurar autenticação, créditos, rate limit
- Usar o SDK Python do Escavador
- Construir pipelines que consomem dados judiciais
- Dúvidas sobre endpoints, parâmetros ou formatos de resposta

---

## REGRA ESTRITA — Nunca invente dados processuais

Números CNJ, status de processos, nomes de partes, datas de movimentação e qualquer
dado judicial mudam constantemente e variam por tribunal. Dados de treinamento são
desatualizados e incorretos para esse domínio.

Se uma chamada à API não foi feita ainda, não tente responder com base em conhecimento
prévio. Informe que é necessário fazer a chamada e mostre como fazê-la.

> **Errado:** "O processo 1234567-89.2023.8.26.0100 provavelmente está no TJSP com
> status ativo..." (dado inventado)
>
> **Certo:** "Para consultar esse processo, use o endpoint de busca por CNJ. Aqui está
> o código..." + aponta o endpoint correto.

---

## Roteamento rápido

Use esta tabela para decidir a abordagem antes de construir qualquer código.

| Precisa de…                                    | Abordagem                                  | Referência                                              |
|------------------------------------------------|--------------------------------------------|---------------------------------------------------------|
| Buscar processo por CNJ                        | GET direto (síncrono)                      | `references/processos.md`                               |
| Buscar processos por pessoa (CPF/CNPJ/OAB)    | Envolvidos + paginação cursor              | `references/envolvidos.md`                              |
| Processo retorna 404 (não está na base)        | Solicitar atualização assíncrona           | `references/atualizacao.md`                             |
| Atualizar processo existente nos tribunais     | Atualização assíncrona + polling           | `references/atualizacao.md`                             |
| Receber resultado assíncrono automaticamente   | Webhook/callback                           | `references/callbacks.md`                               |
| Autos processuais (documentos restritos)       | Atualização com `autos=1` + certificado A1 | `references/atualizacao.md` + `references/processos.md` |
| Autenticação, créditos, paginação              | Core — ler sempre primeiro                 | `references/core.md`                                    |

---

## Workflow

Siga estes passos em ordem. Não pule etapas.

### Step 0 — Confirmar credenciais (BLOQUEANTE)

Antes de qualquer coisa, resolva autenticação. Siga esta ordem:

1. **Verificar memória** — cheque se o token foi salvo em sessões anteriores.
2. **Verificar env var** — execute `echo $ESCAVADOR_API_KEY` ou inspecione o `.env` do projeto.
   No `legal_gateway`, a variável padrão é `ESCAVADOR_API_KEY`.
3. **Se não encontrado** — pergunte ao usuário. Token obtido em: https://api.escavador.com/tokens
4. **Salvar em memória** — após confirmar, salve para evitar repetir nas próximas sessões.
5. **Avaliação de viabilidade** — avise antes de começar se a tarefa exige:
   - Certificado digital A1 (para autos processuais)
   - Webhook configurado (para operações assíncronas sem polling)
   - Saldo de créditos suficiente para lote grande

Leia `references/core.md` para configuração completa de auth, headers obrigatórios e créditos.

Não avance para o Step 1 sem token confirmado, ou sem o usuário dizer
explicitamente que só precisa de código de exemplo.

### Step 1 — Identificar o domínio da tarefa

Use o **Roteamento rápido** acima e o **Índice de referências** abaixo para
decidir qual(is) arquivo(s) carregar. Prefira o SDK Python quando disponível —
ele encapsula paginação, enums e headers corretamente.

### Step 2 — Carregar referência e construir a requisição

Leia o arquivo relevante e construa a chamada correta: método HTTP, path,
parâmetros obrigatórios/opcionais, formato de resposta esperado.

**SDK vs HTTP direto:**
- Use SDK (`from escavador.v2 import Processo`) ao integrar ao código Python do projeto.
- Use HTTP direto (`curl` / `httpx`) para scripts standalone, testes rápidos ou quando o SDK não cobre o endpoint.

### Step 3 — Executar e tratar erros

| Código / Status | Causa                            | Ação                                                           |
|-----------------|----------------------------------|----------------------------------------------------------------|
| `401`           | Token ausente ou inválido        | Verificar header `Authorization: Bearer {token}`               |
| `402`           | Saldo de créditos zerado         | Recarregar em https://api.escavador.com/painel                 |
| `404`           | Processo não está na base        | Usar `solicitar-atualizacao` — ver `references/atualizacao.md` |
| `429`           | Rate limit atingido              | Aguardar; limite é 500 req/min                                 |
| `PENDENTE`      | Operação assíncrona em andamento | Polling em `/status-atualizacao` ou configurar webhook         |
| `ERRO`          | Tribunal indisponível            | Tentar novamente; alguns tribunais têm janelas de manutenção   |

---

## Índice de referências

Carregue apenas o(s) arquivo(s) relevante(s) para a tarefa atual.

### Core (sempre)

| Arquivo | Quando carregar |
|---------|-----------------|
| `references/core.md` | **Sempre leia primeiro** — auth, headers obrigatórios, paginação por cursor, créditos, rate limit |

### Pessoas e entidades

| Arquivo | Quando carregar |
|---------|-----------------|
| `references/envolvidos.md` | Busca por nome, CPF, CNPJ ou OAB; paginação cursor; contagem de processos |

### Processos

| Arquivo | Quando carregar |
|---------|-----------------|
| `references/processos.md` | Busca por CNJ, movimentações, documentos públicos, autos processuais |

### Operações assíncronas

| Arquivo | Quando carregar |
|---------|-----------------|
| `references/atualizacao.md` | Fluxo assíncrono, lote, polling de status, autos com certificado |
| `references/callbacks.md`   | Listar callbacks recebidos, validar autenticidade do webhook |

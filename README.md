# Auto_Law

[![testes](https://github.com/arturgarcia13/Auto_Law-LiviaF/actions/workflows/testes.yml/badge.svg)](https://github.com/arturgarcia13/Auto_Law-LiviaF/actions/workflows/testes.yml)

Agente de IA que faz o primeiro atendimento de um escritório de advocacia trabalhista pelo WhatsApp. Ele ouve o relato do cliente, preenche uma ficha de 18 campos, apresenta a proposta de honorários e passa o caso para a advogada no CRM.

Desenvolvi o projeto para o escritório da Dra. Lívia França, que autorizou a divulgação.

*In English: a WhatsApp intake agent for a labor-law firm, built with LangGraph, FastAPI and Kommo CRM. The LLM reads the conversation. Plain code decides when a case moves forward.*

## O problema

Quem procura um advogado trabalhista conta a história aos poucos, muitas vezes por áudio e fora do horário comercial. A equipe precisa ler tudo, perguntar o que falta e copiar os dados para o CRM antes de saber se o caso é viável.

## Como funciona

```mermaid
flowchart TD
    A["Mensagem ou áudio no WhatsApp"] --> B["Webhook do Kommo"]
    B --> C["Valida, remove duplicadas e responde na hora"]
    C --> D["Transcreve o áudio"]
    D --> E["Lê a conversa e preenche a ficha"]
    E --> F{"Viável e com dados mínimos?"}
    F -->|não| G["Pergunta o que falta"]
    F -->|sim| H["Grava a ficha no CRM e apresenta a proposta"]
    H --> I{"Cliente aceitou?"}
    I -->|não| J["Esclarece a dúvida"]
    I -->|sim| K["Cria a tarefa do contrato e o bot silencia"]
```

### Decisões principais

- **A IA lê, o código decide.** O modelo extrai dados e classifica o caso. O código só avança o funil se a ficha tem data de entrada, data de saída, função e salário. ([ADR-017](docs/adr/ADR-017-leitura-estruturada-e-regras-no-codigo.md))
- **Na dúvida, não avança.** Se o modelo falha ou a resposta é vaga, a conversa continua na mesma etapa.
- **Resposta imediata ao webhook.** O processamento acontece em segundo plano, e o CRM não reenvia a mensagem por demora. ([ADR-013](docs/adr/ADR-013-deduplicacao-idempotencia-fast-ack.md))
- **Um humano encerra.** Depois do aceite, o bot para de responder, e a advogada envia o contrato.
- **Dados pessoais fora dos logs.** O log registra o tamanho do texto e os quatro últimos dígitos do telefone, nunca o relato.

## Tecnologias

| Parte | Tecnologia |
|---|---|
| API | FastAPI |
| Agente | LangGraph |
| Conversa e leitura | Ollama (`llama3.1:8b`), com Gemini como reserva para a conversa |
| Áudio | Gemini |
| WhatsApp | Meta Cloud API |
| CRM | Kommo API v4 |
| Histórico das conversas | SQLite |
| Agrupamento de mensagens seguidas | Redis (opcional) |

## Como executar

Requisito: Python 3.12.

```bash
git clone https://github.com/arturgarcia13/Auto_Law-LiviaF.git
cd Auto_Law-LiviaF
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
cp .env.example .env             # preencha as chaves
uvicorn app.main:app --reload
```

A documentação interativa fica em `http://localhost:8000/docs`. O sistema recusa todas as chamadas ao webhook e às rotas administrativas até você definir `KOMMO_WEBHOOK_SECRET` ou `ADMIN_SECRET_TOKEN`.

No Windows, `start_tunnel.ps1` abre um túnel ngrok para receber webhooks durante o desenvolvimento.

## Testes

```bash
pytest
```

São 106 testes, sem acesso a serviços externos. Um deles percorre o funil inteiro, da primeira mensagem ao contrato, com um modelo simulado. A CI roda lint, tipos e testes em cada pull request.

## Estrutura

```
app/            API: rotas, validação, áudio, duplicadas e agrupamento
agent/
  graph.py      etapas do funil
  nodes.py      o que acontece em cada etapa
  extracao.py   leitura estruturada e regras de avanço
  prompts.py    instruções do atendimento
integrations/   clientes do Kommo e da Meta
tests/          testes automatizados
docs/adr/       17 decisões de arquitetura
```

## Limitações

- Os testes do funil usam um modelo simulado. Falta medir a qualidade da leitura com o modelo real.
- O histórico usa SQLite, então a API roda em uma instância só. A [ADR-004](docs/adr/ADR-004-persistencia-postgresql-database-isolada.md) prevê PostgreSQL.
- O rastreamento com Langfuse está planejado na [ADR-003](docs/adr/ADR-003-observabilidade-langfuse-self-hosted.md), mas não está implementado.
- A classificação da IA é uma triagem. A análise jurídica é da advogada.

## Mais documentação

O [índice da documentação](docs/README.md) reúne os planos e as decisões. Alguns planos descrevem versões anteriores do projeto.

# ADR-017: Leitura estruturada da conversa e regras do funil no código

**Data:** 2026-12-23
**Status:** Aceito

## Contexto

O prompt pedia que o modelo chamasse ferramentas como `qualificar_lead`, mas nenhum código ligava essas ferramentas ao modelo. A ficha ficava vazia, e o lead nunca saía da análise de viabilidade.

## Decisão

1. A cada mensagem, uma chamada separada lê a conversa e devolve um objeto validado: dados da ficha, viabilidade e motivo (`agent/extracao.py`).
2. O código junta os dados novos à ficha. Um valor vazio nunca apaga um valor existente.
3. O código avança o funil. Um caso só é qualificado se o modelo o classifica como viável **e** a ficha tem data de entrada, data de saída, função e salário.
4. O aceite da proposta usa outra leitura. Na dúvida, o sistema considera que não houve aceite.
5. Depois do aceite, um humano assume e o bot para de responder.

## Alternativa considerada

Ligar as ferramentas direto ao modelo com `bind_tools`. Descartei porque um modelo pequeno pode chamar uma ferramenta na hora errada, e a chamada avançaria o funil sem uma verificação no código.

## Consequências

- **Positivas:** as regras são testáveis sem IA. Uma falha do modelo mantém o diálogo e nunca avança o funil.
- **Negativas:** cada mensagem na fase de análise faz uma chamada a mais ao modelo.
- **Pendente:** os testes usam um modelo simulado. Falta medir a leitura com o modelo real e conversas de exemplo.
- **Pendente:** o escritório precisa confirmar os campos mínimos.

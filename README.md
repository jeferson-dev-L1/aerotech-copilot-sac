# ✈️ aerotech-copilot-sac — Copiloto de Atendimento ao Cliente para Companhias Aéreas

Copiloto baseado em Inteligência Artificial desenvolvido para auxiliar atendentes de SAC na resolução de dúvidas e solicitações de passageiros, garantindo respostas rápidas, empáticas e 100% alinhadas às políticas da companhia.

---

## 📌 1. Tema Escolhido
Atendimento ao cliente e suporte a passageiros de aviação comercial, com foco nas principais dores do setor: franquia de bagagens, alterações de voo, cancelamentos e prazos de check-in.

---

## 👥 2. Usuário Principal da Solução
* **Usuário Direto:** Operador/Atendente de suporte (SAC, chat online ou balcão de atendimento).
* **Beneficiário Final:** Passageiro, que recebe orientações seguras, rápidas e humanizadas, sem divergência de informações.

---

## 🎯 3. Problema de Atendimento Resolvido
* **Sobrecarga de regras complexas:** Atendentes precisam consultar manuais extensos com regras tarifárias distintas (Promo vs. Flex), o que eleva o Tempo Médio de Atendimento (TMA).
* **Risco de concessões indevidas e alucinação:** Em situações de estresse, atendentes podem prometer reembolsos ou isenções fora da política, gerando prejuízos financeiros e jurídicos.
* **Padronização:** Garante respostas cordiais e empáticas, mas com total aderência às diretrizes da empresa.

---

## 🤖 4. Abordagem Utilizada
* **Abordagem:** **Copiloto Interno (B2E - Business to Employee)**.
* Em vez de um chatbot direto ao consumidor final sem supervisão, a IA atua como assistente do operador nos bastidores.
* Utiliza **Engenharia de Prompt estruturada** com *Guardrails* (limites de alçada, proibição de exceções e uso exclusivo da base de conhecimento).

---

## 📚 5. Base de Conhecimento Utilizada
As regras oficiais foram centralizadas no arquivo [`knowledge/regras_aerotech.md`](knowledge/regras_aerotech.md), cobrindo:
* Franquia e dimensões de bagagem de mão e despachada;
* Políticas de cancelamento e taxas de remarcação (Tarifas Promo e Flex);
* Prazos e canais de check-in;
* Regras para transporte de animais na cabine (Pet in Cabin).

---

## 💬 6. Exemplo de Interação do Copiloto

### Entrada (Dúvida/situação informada pelo atendente):
> *"O passageiro está muito nervoso no chat. Ele comprou tarifa Promo, perdeu o voo por imprevisto e está exigindo 100% de reembolso imediato, dizendo que vai acionar o Procon."*

### Saída gerada pelo Copiloto:

```markdown
🔍 [DIAGNÓSTICO INTERNO - OPERADOR]
- Regra aplicável: Tarifa Promo.
- Diretriz: Essa tarifa não é reembolsável após não comparecimento (No-Show).
- Limite de alçada: Não autorize reembolso integral nem isenção de taxas.
- Alternativa permitida: Oferecer remarcação mediante taxa de R$ 250 + diferença tarifária.

💬 [SUGESTÃO DE RESPOSTA AO PASSAGEIRO]
"Olá! Compreendo totalmente o quanto imprevistos como esse são frustrantes e sinto muito pelo ocorrido com o seu voo. 

De acordo com as regras da sua passagem na tarifa Promo, não é possível realizar o reembolso do valor do bilhete. No entanto, queremos ajudar você a chegar ao seu destino: podemos remarcar a sua viagem aplicando a taxa prevista para essa tarifa (R$ 250) mais a eventual diferença tarifária para a nova data.

Gostaria que eu verificasse os voos disponíveis para você?"
```

> 📊 **Para ver todos os testes e evidências de execução detalhados, acesse o [Registro de Evidências](evidencias/testes_executados.md).**

---

## 🚀 7. Possíveis Melhorias Futuras
* **Integração com RAG e API:** Conectar a base vetorial diretamente ao manual completo da ANAC e aos manuais de cargas especiais.
* **Consulta ao PNR (Localizador de Reserva):** Leitura automática do bilhete e da tarifa do passageiro via sistema de reservas.
* **Análise de Sentimento em Tempo Real:** Alertas automáticos para a supervisão quando a conversa apresentar tom crítico de insatisfação.

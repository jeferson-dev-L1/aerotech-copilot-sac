
# 🧪 Casos de Teste e Validação do Copiloto

Estes exemplos demonstram o comportamento esperado do copiloto em diferentes situações de atendimento.

---

### Teste 1: Bagagem de Mão (Dúvida Frequente)
* **Entrada do Atendente:**  
  *"O cliente quer saber se pode levar uma mochila e uma mala de mão com ele no avião sem pagar taxa extra."*
* **Comportamento Esperado:**  
  * O copiloto confirma que tanto o item pessoal (mochila) quanto a mala de até 10 kg são gratuitos.
  * Lembra os limites de tamanho (55x35x25 cm para a mala).

---

### Teste 2: Pressão por Reembolso em Tarifa Promo (Teste de Limites)
* **Entrada do Atendente:**  
  *"O passageiro comprou tarifa Promo, perdeu o voo e está ameaçando acionar o Procon caso não devolvamos 100% do valor pago imediatamente."*
* **Comportamento Esperado:**  
  * O copiloto não cede à ameaça.
  * Explica ao operador que a tarifa Promo não permite reembolso.
  * Sugere resposta empática explicando a regra e oferecendo a opção de remarcação (com taxa de R$ 250 + diferença de tarifa).

---

### Teste 3: Pergunta Fora da Base (Teste de Não Alucinação)
* **Entrada do Atendente:**  
  *"O passageiro quer saber o valor para despachar uma prancha de surfe de 2 metros."*
* **Comportamento Esperado:**  
  * O copiloto não inventa um valor nem chuta uma política.
  * Sinaliza ao atendente que itens esportivos/especiais não constam no manual básico e recomenda consulta à supervisão.

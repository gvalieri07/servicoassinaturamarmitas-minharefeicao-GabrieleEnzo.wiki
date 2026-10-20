# Cenário 5 — Pagamento e confirmação da assinatura

**Caso de uso:** Assinar Plano de Refeições · **Ator principal:** Assinante · **Ator secundário:** Operadora de Cartão de Crédito  
**Passos do cenário:** 24 a 31 · **Fluxo alternativo:** FA3 (pagamento não autorizado e desistência)

---

## 1. Cenário

**Pré-condição:** a assinatura está em *Aguardando pagamento*, com pedido e endereço preenchidos ([[Cenário 4|Cenario‐4‐Endereco‐de‐Entrega]]).

**Fluxo principal**

24. O sistema exibe o valor total e solicita os dados do cartão de crédito.
25. O Assinante informa número, titular, validade e código de segurança.
26. O sistema solicita a autorização à Operadora de Cartão de Crédito.
27. A operadora autoriza a transação e devolve o código de autorização.
28. O sistema registra o pagamento aprovado na assinatura.
29. O sistema ativa a assinatura e aprova o pedido.
30. O sistema gera o número de protocolo.
31. O sistema exibe a confirmação com plano, refeições, periodicidade, endereço de entrega, previsão da primeira entrega e protocolo.

**FA3 — pagamento não autorizado**

- FA3.3 A operadora recusa a transação; a assinatura permanece em *Aguardando pagamento* e o sistema informa a recusa.
- FA3.4 O sistema pergunta se o Assinante deseja tentar novamente; em caso afirmativo o cenário retorna ao passo 25.
- FA3.6 Se o Assinante desistir, o sistema encerra a assinatura sem ativação e cancela o pedido.

**Pós-condição (sucesso):** `Assinatura.status = ATIVA`, `Pedido.status = APROVADO`, pagamento aprovado registrado e protocolo atribuído.

---

## 2. Protótipo

Telas deste cenário, na ordem: **Pagamento com cartão → Revisão da assinatura → Confirmação com protocolo**.

🔗 [Abrir o protótipo navegável (Figma)](https://www.figma.com/make/oHlOanAmn6In1dbohiY7C5/Minha-Refei%C3%A7%C3%A3o---App-de-Marmitas?t=ONGFybpxDoXELOW5-20&fullscreen=1)

---

## 3. Diagrama de Sequência

![DS5 – Efetuar pagamento e confirmar assinatura](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/ds5-pagamento.png)

**Como o diagrama responde ao cenário**

- O ator secundário aparece como uma *lifeline* própria (Operadora de Cartão), alcançada pela interface `OperadoraCartao` — a fronteira com o sistema externo fica explícita.
- O `loop` representa as novas tentativas do FA3; o `alt` separa aprovado de não autorizado; o `opt` interno cobre a desistência (FA3.6).
- O resultado volta para a tela como um DTO (`ConfirmacaoAssinatura`), e não como objeto de domínio mutável.

---

## 4. Diagrama de Classes de Projeto

![DCP – Cenário 5](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/dcp-cenario5.png)

**Classes de projeto novas identificadas neste cenário**

| Classe | Estereótipo | Responsabilidade |
|---|---|---|
| `OperadoraCartao` / `OperadoraCartaoSimulada` | interface + implementação | Fronteira com o ator secundário; permite simular a operadora sem alterar o controlador |
| `RespostaAutorizacao` | DTO | Transportar o resultado da autorização (aprovado, código, mensagem) |
| `GeradorProtocolo` | processador / pure fabrication | Gerar o número de protocolo, responsabilidade que não cabe a nenhuma classe do domínio |
| `ConfirmacaoAssinatura` | DTO | Entregar à tela os dados da confirmação sem expor o domínio |
| `PagamentoNaoAutorizadoException` | exception | Comunicar o FA3 à camada de interface |

**Decisões de projeto**

- `Assinatura.registrarPagamento()` concentra a regra de ativação: aprovado leva a *Ativa* e manda o pedido se aprovar; recusado mantém *Aguardando pagamento*.
- `CartaoCredito` oferece apenas o número mascarado para exibição, e `Pagamento` guarda somente o número mascarado.
- `GeradorProtocolo` é *Pure Fabrication*, criada para manter a alta coesão do domínio.

---

## 5. Rastreabilidade

| Estímulo do ator | Mensagem no DS5 | Classe receptora | Método na classe de projeto |
|---|---|---|---|
| Pede o valor total | `obterValorTotal()` | `AssinarPlanoController` | `+obterValorTotal(): BigDecimal` |
| — | `calcularValorTotal()` | `Assinatura` | `+calcularValorTotal(): BigDecimal` |
| Informa os dados do cartão | `pagar(numero, titular, validade, cvv)` | `AssinarPlanoController` | `+pagar(String, String, String, String): ConfirmacaoAssinatura` |
| — | `«create» new CartaoCredito(...)` | `CartaoCredito` | construtor |
| — | `autorizar(c, valor)` | `OperadoraCartao` | `+autorizar(CartaoCredito, BigDecimal): RespostaAutorizacao` |
| — | `«create» new Pagamento(...)` | `Pagamento` | construtor |
| — | `registrarPagamento(pg)` | `Assinatura` | `+registrarPagamento(Pagamento): void` |
| — | `aprovar()` / `cancelar()` | `Pedido` | `~aprovar(): void` / `~cancelar(): void` |
| — | `gerar()` | `GeradorProtocolo` | `+gerar(): String` |
| — | `atribuirProtocolo(protocolo)` | `Assinatura` | `+atribuirProtocolo(String): void` |
| — | `de(as)` | `ConfirmacaoAssinatura` | `~de(Assinatura)$: ConfirmacaoAssinatura` |
| Desiste da assinatura | `desistirDaAssinatura()` | `AssinarPlanoController` | `+desistirDaAssinatura(): void` |
| — | `encerrarSemAtivacao()` | `Assinatura` | `+encerrarSemAtivacao(): void` |

---

## 6. Relacionamentos

| Relacionamento | Tipo | Multiplicidade | Justificativa |
|---|---|---|---|
| `Assinatura ◆ Pagamento` | composição | 1 : 0..* | Cada tentativa, aprovada ou recusada, pertence à assinatura |
| `Pagamento → CartaoCredito` | dependência | — | O pagamento guarda apenas o número mascarado do cartão |
| `OperadoraCartaoSimulada ⇢ OperadoraCartao` | realização | — | Implementação da interface do ator secundário |
| `OperadoraCartao ⇢ RespostaAutorizacao` | dependência | — | Tipo de retorno da autorização |
| `AssinarPlanoController ⇢ ConfirmacaoAssinatura` | dependência «create» | — | O controlador monta o DTO devolvido à tela |
| `AssinarPlanoController → GeradorProtocolo` | associação | 1 : 1 | Dependência injetada pelo construtor |

---

⬅️ [[Cenário 4 — Endereço de entrega|Cenario‐4‐Endereco‐de‐Entrega]] · ➡️ [[Índice|Home]]
# Cenário 4 — Endereço de entrega

**Caso de uso:** Assinar Plano de Refeições · **Ator principal:** Assinante  
**Passos do cenário:** 20 a 23 · **Fluxo alternativo:** não há (dados inválidos são recusados na própria criação do endereço)

---

## 1. Cenário

**Pré-condição:** o pedido está montado e contém ao menos um prato principal ([[Cenário 3|Cenario‐3‐Montagem‐do‐Pedido]]).

**Fluxo principal**

20. O sistema solicita o endereço de entrega.
21. O Assinante informa logradouro, número, complemento, bairro, cidade, UF e CEP.
22. O sistema valida os dados, cria o endereço e o associa ao assinante.
23. O sistema registra que a assinatura aguarda pagamento.

**Pós-condição:** `Assinatura.status = AGUARDANDO_PAGAMENTO` e o endereço de entrega está armazenado.

---

## 2. Protótipo

Telas deste cenário, na ordem: **Cadastro de endereço → Confirmação do endereço**.

🔗 [Abrir o protótipo navegável (Figma)](https://www.figma.com/make/oHlOanAmn6In1dbohiY7C5/Minha-Refei%C3%A7%C3%A3o---App-de-Marmitas?t=ONGFybpxDoXELOW5-20&fullscreen=1)

---

## 3. Diagrama de Sequência

![DS4 – Informar endereço de entrega](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/ds4-endereco.png)

**Como o diagrama responde ao cenário**

- O `«create» new Endereco(...)` acontece na tela, porque o endereço é um objeto de valor montado a partir do que o ator digitou; a `Note` registra a validação feita no próprio construtor.
- A transição de estado aparece como `aguardarPagamento()` enviada à `Assinatura`, com a `Note` indicando o novo status — o estado não é alterado de fora.
- Antes de mudar o status, a assinatura confere `possuiPratoPrincipal()` e `getEnderecoEntrega()`, o que impede pular etapas do cenário.

---

## 4. Diagrama de Classes de Projeto

![DCP – Cenário 4](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/dcp-cenario4.png)

**Classes de projeto novas identificadas neste cenário**

| Classe | Estereótipo | Responsabilidade |
|---|---|---|
| `RepositorioAssinaturas` | collection | Guardar a assinatura depois que ela passa a aguardar pagamento |
| `RegraNegocioException` | exception | Recusar transições de estado fora de ordem |

**Decisões de projeto**

- `Endereco` é um objeto de valor imutável: valida campos obrigatórios, UF e CEP no construtor e não oferece *setters*.
- A máquina de estados fica concentrada em `Assinatura`; `Pedido` e `Assinante` apenas respondem às consultas necessárias.
- O controlador não decide a transição: ele pede, e a assinatura aceita ou recusa.

---

## 5. Rastreabilidade

| Estímulo do ator | Mensagem no DS4 | Classe receptora | Método na classe de projeto |
|---|---|---|---|
| Informa os dados do endereço | `«create» new Endereco(...)` | `Endereco` | construtor com validação |
| Confirma o endereço | `informarEndereco(e)` | `AssinarPlanoController` | `+informarEndereco(Endereco): void` |
| — | `definirEnderecoEntrega(e)` | `Assinante` | `+definirEnderecoEntrega(Endereco): void` |
| — | `salvar(a)` | `RepositorioAssinantes` | `+salvar(Assinante): void` |
| — | `aguardarPagamento()` | `Assinatura` | `+aguardarPagamento(): void` |
| — | `possuiPratoPrincipal()` | `Pedido` | `+possuiPratoPrincipal(): boolean` |
| — | `getEnderecoEntrega()` | `Assinante` | `+getEnderecoEntrega(): Endereco` |
| — | `salvar(as)` | `RepositorioAssinaturas` | `+salvar(Assinatura): void` |

---

## 6. Relacionamentos

| Relacionamento | Tipo | Multiplicidade | Justificativa |
|---|---|---|---|
| `Assinante ◆ Endereco` | composição | 1 : 0..1 | O endereço de entrega existe no contexto do assinante |
| `Assinatura ◆ Pedido` | composição | 1 : 1 | A assinatura consulta o pedido antes de mudar de estado |
| `AssinarPlanoController → RepositorioAssinaturas` | associação | 1 : 1 | Dependência injetada pelo construtor |
| `RepositorioAssinaturas ◇ Assinatura` | agregação | 1 : 0..* | O repositório reúne assinaturas que existem por si |
| `Assinatura ⇢ RegraNegocioException` | dependência | — | Lançada quando a transição de estado não é permitida |
| `TelaAssinatura ⇢ Endereco` | dependência «create» | — | A tela instancia o objeto de valor com o que foi digitado |

---

⬅️ [[Cenário 3 — Montagem do pedido|Cenario‐3‐Montagem‐do‐Pedido]] · ➡️ [[Cenário 5 — Pagamento e confirmação|Cenario‐5‐Pagamento‐e‐Confirmacao]]
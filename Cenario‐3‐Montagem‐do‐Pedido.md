# Cenário 3 — Montagem do pedido

**Caso de uso:** Assinar Plano de Refeições · **Ator principal:** Assinante  
**Passos do cenário:** 10 a 19 · **Fluxo alternativo:** FA2 (quantidade acima do permitido pelo plano)

---

## 1. Cenário

**Pré-condição:** existe uma assinatura *Em elaboração* com plano escolhido e preferências registradas ([[Cenário 2|Cenario‐2‐Plano‐e‐Preferencias]]).

**Fluxo principal**

10. O sistema apresenta os pratos principais compatíveis com as preferências do assinante.
11. O Assinante escolhe os pratos e as quantidades.
12. O sistema acrescenta os itens ao pedido.
13. O sistema apresenta os acompanhamentos compatíveis.
14. O Assinante escolhe os acompanhamentos e as quantidades.
15. O sistema acrescenta os itens ao pedido.
16. O sistema apresenta as sobremesas compatíveis.
17. O Assinante escolhe as sobremesas e as quantidades.
18. O sistema acrescenta os itens ao pedido.
19. O sistema exibe a composição completa do pedido.

**FA2 — quantidade superior à permitida pelo plano**

- FA2.1 Ao acrescentar um item que ultrapassa o limite da categoria, o sistema recusa a inclusão e informa o limite do plano e quanto ainda resta.
- FA2.2 O Assinante ajusta a seleção e o cenário retorna ao ponto em que estava.

**Pós-condição:** o pedido contém ao menos um prato principal e respeita os limites do plano.

---

## 2. Protótipo

Telas deste cenário, na ordem: **Pratos principais → Acompanhamentos → Sobremesas → Resumo do pedido**.

🔗 [Abrir o protótipo navegável (Figma)](https://www.figma.com/make/oHlOanAmn6In1dbohiY7C5/Minha-Refei%C3%A7%C3%A3o---App-de-Marmitas?t=ONGFybpxDoXELOW5-20&fullscreen=1)

---

## 3. Diagrama de Sequência

![DS3 – Selecionar pratos, acompanhamentos e sobremesas](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/ds3-selecao-refeicoes.png)

**Como o diagrama responde ao cenário**

- O bloco de passos se repete para as três categorias; a `Note` no diagrama indica a correspondência com os passos 10–12, 13–15 e 16–18, evitando repetir três vezes o mesmo desenho.
- O `loop` interno representa a escolha item a item; o `alt` separa o caso dentro do limite do FA2.
- A recusa do FA2 sobe como exceção (`LimiteRefeicoesExcedidoException`) até a tela, que traduz a informação para o assinante.

---

## 4. Diagrama de Classes de Projeto

![DCP – Cenário 3](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/dcp-cenario3.png)

**Classes de projeto novas identificadas neste cenário**

| Classe | Estereótipo | Responsabilidade |
|---|---|---|
| `Cardapio` | collection | Filtrar os itens por categoria e preferência e localizar item por código |
| `CategoriaItem` | enumeration | Distinguir prato principal, acompanhamento e sobremesa |
| `LimiteRefeicoesExcedidoException` | exception | Comunicar o FA2 com o limite e o saldo da categoria |

**Decisões de projeto**

- *Information Expert*: quem sabe se um item atende às preferências é o próprio `ItemCardapio`, pelo método `atende(prefs)`; o `Cardapio` apenas percorre e filtra.
- *Polymorphism*: `getCategoria()` é abstrato em `ItemCardapio` e redefinido em `PratoPrincipal`, `Acompanhamento` e `Sobremesa`, eliminando condicionais por tipo.
- A regra do limite fica no `Pedido`, que consulta `PlanoAssinatura.getLimitePor(categoria)` — os dois objetos que detêm a informação necessária.
- *Lei de Demeter*: o controlador chama `assinatura.adicionarItemAoPedido(...)` em vez de navegar até o pedido.

---

## 5. Rastreabilidade

| Estímulo do ator | Mensagem no DS3 | Classe receptora | Método na classe de projeto |
|---|---|---|---|
| Pede os itens da categoria | `listarItens(categoria)` | `AssinarPlanoController` | `+listarItens(CategoriaItem): List~ItemCardapio~` |
| — | `listarDisponiveis(categoria, prefs)` | `Cardapio` | `+listarDisponiveis(CategoriaItem, Set~PreferenciaAlimentar~): List~ItemCardapio~` |
| — | `atende(prefs)` | `ItemCardapio` | `+atende(Set~PreferenciaAlimentar~): boolean` |
| — | `getCategoria()` | `ItemCardapio` | `+getCategoria()*: CategoriaItem` |
| Escolhe item e quantidade | `adicionarAoPedido(codigo, qtd)` | `AssinarPlanoController` | `+adicionarAoPedido(String, int): void` |
| — | `buscarPorCodigo(codigo)` | `Cardapio` | `+buscarPorCodigo(String): Optional~ItemCardapio~` |
| — | `adicionarItemAoPedido(i, qtd)` | `Assinatura` | `+adicionarItemAoPedido(ItemCardapio, int): void` |
| — | `adicionarItem(i, qtd)` | `Pedido` | `+adicionarItem(ItemCardapio, int): void` |
| — | `getLimitePor(categoria)` | `PlanoAssinatura` | `+getLimitePor(CategoriaItem): int` |
| — | `getQuantidadeSelecionada(categoria)` | `Pedido` | `+getQuantidadeSelecionada(CategoriaItem): int` |
| Pede o resumo | `obterPedido()` | `AssinarPlanoController` | `+obterPedido(): Pedido` |
| — | `getItens(categoria)` | `Pedido` | `+getItens(CategoriaItem): List~ItemPedido~` |

---

## 6. Relacionamentos

| Relacionamento | Tipo | Multiplicidade | Justificativa |
|---|---|---|---|
| `Pedido ◆ ItemPedido` | composição | 1 : 0..* | O item do pedido não existe fora do pedido |
| `ItemPedido → ItemCardapio` | associação (classe associativa) | 0..* : 1 | `quantidade` pertence ao vínculo entre pedido e item do cardápio |
| `Cardapio ◇ ItemCardapio` | agregação | 1 : 0..* | O item continua existindo se o cardápio do período mudar |
| `ItemCardapio ◁ PratoPrincipal / Acompanhamento / Sobremesa` | generalização | — | Categorias com comportamento comum e atributos próprios |
| `Pedido → PlanoAssinatura` | associação | 0..* : 1 | O pedido consulta o limite de refeições do plano |
| `Pedido ⇢ LimiteRefeicoesExcedidoException` | dependência | — | Lançada por `adicionarItem` |

---

⬅️ [[Cenário 2 — Plano e preferências|Cenario‐2‐Plano‐e‐Preferencias]] · ➡️ [[Cenário 4 — Endereço de entrega|Cenario‐4‐Endereco‐de‐Entrega]]
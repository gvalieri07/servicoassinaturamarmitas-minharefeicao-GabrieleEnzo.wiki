# Cenário 2 — Seleção do plano e registro das preferências

**Caso de uso:** Assinar Plano de Refeições · **Ator principal:** Assinante  
**Passos do cenário:** 5 a 9 · **Fluxo alternativo:** não há

---

## 1. Cenário

**Pré-condição:** o celular do assinante já foi verificado no [[Cenário 1|Cenario‐1‐Identificacao‐do‐Assinante]].

**Fluxo principal**

5. O sistema apresenta os planos disponíveis, com quantidade de refeições, periodicidade e valor.
6. O Assinante seleciona um plano e confirma.
7. O sistema cria a assinatura com status *Em elaboração* e abre o pedido correspondente.
8. O sistema solicita as preferências alimentares.
9. O Assinante informa as preferências (por exemplo Vegetariana e Sem lactose) e o sistema as registra.

**Pós-condição:** existe uma `Assinatura` com status *Em elaboração*, vinculada a um `PlanoAssinatura` e com um `Pedido` vazio; as preferências do assinante estão registradas.

---

## 2. Protótipo

Telas deste cenário, na ordem: **Escolha do plano → Confirmação do plano → Preferências alimentares**.

🔗 [Abrir o protótipo navegável (Figma)](https://www.figma.com/make/oHlOanAmn6In1dbohiY7C5/Minha-Refei%C3%A7%C3%A3o---App-de-Marmitas?t=ONGFybpxDoXELOW5-20&fullscreen=1)

---

## 3. Diagrama de Sequência

![DS2 – Selecionar plano e registrar preferências](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/ds2-plano-preferencias.png)

**Como o diagrama responde ao cenário**

- `listarPlanos()` e `selecionarPlano(idPlano)` são as duas operações de sistema geradas pelo ator neste cenário; `registrarPreferencias(prefs)` é a terceira.
- A criação da `Assinatura` aparece com `«create»`, e é a própria assinatura que cria o `Pedido` — não o controlador.
- A consulta `isCelularVerificado()` dentro do construtor documenta a pré-condição do cenário dentro do modelo.

---

## 4. Diagrama de Classes de Projeto

![DCP – Cenário 2](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/dcp-cenario2.png)

**Classes de projeto novas identificadas neste cenário**

| Classe | Estereótipo | Responsabilidade |
|---|---|---|
| `RepositorioPlanos` | collection | Listar os planos disponíveis e buscar um plano por identificador |
| `Periodicidade`, `PreferenciaAlimentar`, `StatusAssinatura` | enumeration | Representar os valores categóricos do cenário com segurança de tipo |

**Decisões de projeto**

- *Creator*: `Assinatura` compõe o `Pedido`, portanto é ela quem o instancia.
- O status da assinatura é alterado apenas por métodos com regra, nunca por um *setter* público.
- As preferências são devolvidas como conjunto não modificável, preservando o encapsulamento.

---

## 5. Rastreabilidade

| Estímulo do ator | Mensagem no DS2 | Classe receptora | Método na classe de projeto |
|---|---|---|---|
| Pede a lista de planos | `listarPlanos()` | `AssinarPlanoController` | `+listarPlanos(): List~PlanoAssinatura~` |
| — | `listarDisponiveis()` | `RepositorioPlanos` | `+listarDisponiveis(): List~PlanoAssinatura~` |
| Seleciona o plano | `selecionarPlano(idPlano)` | `AssinarPlanoController` | `+selecionarPlano(int): void` |
| — | `buscarPorId(idPlano)` | `RepositorioPlanos` | `+buscarPorId(int): Optional~PlanoAssinatura~` |
| — | `«create» new Assinatura(a, p)` | `Assinatura` | construtor `Assinatura(Assinante, PlanoAssinatura)` |
| — | `isCelularVerificado()` | `Assinante` | `+isCelularVerificado(): boolean` |
| — | `«create» new Pedido(p)` | `Pedido` | construtor `Pedido(PlanoAssinatura)` |
| Informa as preferências | `registrarPreferencias(prefs)` | `AssinarPlanoController` | `+registrarPreferencias(Set~PreferenciaAlimentar~): void` |
| — | `registrarPreferencias(novas)` | `Assinante` | `+registrarPreferencias(Set~PreferenciaAlimentar~): void` |
| — | `salvar(a)` | `RepositorioAssinantes` | `+salvar(Assinante): void` |

---

## 6. Relacionamentos

| Relacionamento | Tipo | Multiplicidade | Justificativa |
|---|---|---|---|
| `Assinatura → Assinante` | associação | 0..* : 1 | Um assinante pode ter mais de uma assinatura |
| `Assinatura → PlanoAssinatura` | associação | 0..* : 1 | Cada assinatura contrata exatamente um plano |
| `Assinatura ◆ Pedido` | composição | 1 : 1 | O pedido nasce e morre com a assinatura |
| `Assinante → PreferenciaAlimentar` | associação | 1 : 0..* | O assinante pode declarar várias preferências |
| `PlanoAssinatura → Periodicidade` | dependência de tipo | 1 : 1 | A periodicidade é um valor enumerado do plano |
| `AssinarPlanoController → RepositorioPlanos` | associação | 1 : 1 | Dependência injetada pelo construtor |

---

⬅️ [[Cenário 1 — Identificação do assinante|Cenario‐1‐Identificacao‐do‐Assinante]] · ➡️ [[Cenário 3 — Montagem do pedido|Cenario‐3‐Montagem‐do‐Pedido]]
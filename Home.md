# Minha Refeição — Serviço de Assinatura de Marmitas

Projeto da disciplina **Projeto de Software** — Universidade Presbiteriana Mackenzie — Profa. Ana Claudia Rossi.

**Caso de uso:** Assinar Plano de Refeições  
**Ator principal:** Assinante · **Ator secundário:** Operadora de Cartão de Crédito

## Grupo

| Integrante | RA |
|---|---|
| Gabriel Valieri dos Santos | 10736421 |
| Enzo Bueno Nichimura | 10737959 |

---

## N1 · Entrega 1 — Protótipo (sequência de telas) e classes candidatas

- [Protótipo no Figma](https://www.figma.com/make/oHlOanAmn6In1dbohiY7C5/Minha-Refei%C3%A7%C3%A3o---App-de-Marmitas?t=ONGFybpxDoXELOW5-20&fullscreen=1)
- [Vídeo explicativo](https://youtu.be/PXIiA1WybWY)

---

## N1 · Entrega 2 — Diagrama de Classes de Domínio

Modelo conceitual do caso de uso: classes do domínio, atributos, associações (nome, sentido de leitura e multiplicidades), composição, agregação, classe associativa e generalização.

➡️ **[[Diagrama de Classes de Domínio|N1‐Entrega‐2‐Diagrama‐de‐Classes‐de‐Dominio]]**

---

## N2 · Entrega 3 — Diagrama de Sequência e Diagrama de Classes de Projeto

Os diagramas de sequência modelam os estímulos do ator e a distribuição de responsabilidades entre os objetos; o diagrama de classes de projeto consolida os métodos e relacionamentos deles derivados.


### Cenários do caso de uso

Cada cenário tem a sua própria seção, com o cenário descrito, o protótipo, o diagrama de sequência e o diagrama de classes de projeto correspondente.

| # | Cenário | Passos | Fluxo alternativo |
|---|---|---|---|
| 1 | [[Identificação do assinante|Cenario‐1‐Identificacao‐do‐Assinante]] | 1–4 | FA1 — código inválido / 3 tentativas |
| 2 | [[Seleção do plano e preferências|Cenario‐2‐Plano‐e‐Preferencias]] | 5–9 | — |
| 3 | [[Montagem do pedido|Cenario‐3‐Montagem‐do‐Pedido]] | 10–19 | FA2 — limite do plano excedido |
| 4 | [[Endereço de entrega|Cenario‐4‐Endereco‐de‐Entrega]] | 20–23 | — |
| 5 | [[Pagamento e confirmação|Cenario‐5‐Pagamento‐e‐Confirmacao]] | 24–31 | FA3 — pagamento não autorizado / desistência |

### Visões consolidadas
- ➡️ **[[Diagramas de Sequência|N2‐Entrega‐3‐Diagramas‐de‐Sequencia]]** — DS1 a DS5, com os fluxos alternativos FA1, FA2 e FA3
- ➡️ **[[Diagrama de Classes de Projeto|N2‐Entrega‐3‐Diagrama‐de‐Classes‐de‐Projeto]]** — camadas, métodos, navegabilidade e rastreabilidade a partir do domínio

---

## N2 · Entrega 4 — Implementação do Cenário do Caso de Uso

Tradução dos modelos de projeto para código Java: objetos **fronteira**, **controle** e **entidade (domínio)**, com **persistência em arquivos de texto** e os fluxos principal, FA1, FA2 e FA3 em execução.

➡️ **[Implementação do Cenário do Caso de Uso](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/N2%E2%80%90Entrega%E2%80%904%E2%80%90Implementacao%E2%80%90do%E2%80%90Cenario)** — arquitetura, correspondência UML → Java, persistência, evidências de execução, testes e roteiro do vídeo

- Código-fonte: [`src/`](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/tree/main/src) · instruções de execução no [README](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo#readme)
- [Vídeo da Entrega 4](https://youtu.be/U07aJ_anCTo) — explicação do código a partir dos diagramas UML

---

## Autoavaliação

➡️ **[[Checklist de Autoavaliação|Checklist‐de‐Autoavaliacao]]** — uma cópia preenchida por cenário, com as evidências linkadas.

---

## Material complementar

- [[Implementação e Mapeamento UML → Java|N1‐Entrega‐2‐Implementacao]]
- [[Vídeo|N1‐Entrega‐2‐Video]]
- Código-fonte e instruções de compilação: [README do repositório](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo#readme)

---

## Divisão do trabalho

| Integrante | Responsabilidades |
|---|---|
| Gabriel Valieri dos Santos | Diagrama de Classes de Domínio; DS1, DS2 e DS3; classes `CodigoConfirmacao`, `Assinante`, `Cardapio`, `ItemCardapio`, `Pedido`, `ItemPedido`; tela de console |
| Enzo Bueno Nichimura | DS4 e DS5; Diagrama de Classes de Projeto; `Assinatura`, `Pagamento`, `CartaoCredito`, serviços (SMS, Operadora, Protocolo), repositórios e testes |
| Ambos | Revisão dos modelos, controlador `AssinarPlanoController`, README e Wiki |
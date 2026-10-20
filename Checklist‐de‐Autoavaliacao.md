# Checklist de Autoavaliação

**Diagramas de Sequência e de Classes de Projeto · 20% da nota N2**  
**Projeto:** Minha Refeição — Serviço de Assinatura de Marmitas  
**Caso de uso:** Assinar Plano de Refeições  
**Grupo:** Gabriel Valieri dos Santos (RA 10736421) e Enzo Bueno Nichimura (RA 10737959)  
**Data:** 20/10/2026

**Link da Wiki:** <https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki>

**Checklist em Word (5 cópias preenchidas):** [baixar o .docx](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/raw/main/docs/Checklist_Autoavaliacao_PREENCHIDO.docx) — mesmo conteúdo desta página, no formato original do instrumento.

Conforme a instrução do checklist, há **uma cópia preenchida para cada cenário de caso de uso**. Cada linha de evidência aponta para a seção exata da Wiki.

---

## Resumo da autoavaliação

| Critério | Pontos | C1 | C2 | C3 | C4 | C5 |
|---|---|---|---|---|---|---|
| 1. Estímulos do ator e respostas do sistema | 1,0 | 1,0 | 1,0 | 1,0 | 1,0 | 1,0 |
| 2. Objetos envolvidos na resposta aos estímulos | 2,0 | 2,0 | 2,0 | 2,0 | 2,0 | 2,0 |
| 3. Distribuição das responsabilidades entre objetos | 2,0 | 2,0 | 2,0 | 2,0 | 2,0 | 2,0 |
| 4. Mensagens e assinaturas de métodos | 2,0 | 2,0 | 2,0 | 2,0 | 2,0 | 2,0 |
| 5. Novas classes de projeto identificadas | 1,0 | 1,0 | 1,0 | 1,0 | 1,0 | 1,0 |
| 6. Rastreabilidade das operações | 1,0 | 1,0 | 1,0 | 1,0 | 1,0 | 1,0 |
| 7. Relacionamentos e tipos de relacionamento | 1,0 | 1,0 | 1,0 | 1,0 | 1,0 | 1,0 |
| **Total** | **10,0** | **10,0** | **10,0** | **10,0** | **10,0** | **10,0** |

---

## Cópia 1 — Cenário 1: Identificação do assinante

**Passos do cenário:** 1–4 · FA1 · **Seção da Wiki:** [Identificação do assinante](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante)

### 1. Estímulos do ator e respostas do sistema  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| Cada ação do ator prevista no cenário aparece como mensagem ou interação correspondente. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#3-diagrama-de-sequência) |
| O sistema responde a cada estímulo, inclusive nas condições de erro previstas. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#3-diagrama-de-sequência) |
| As interações estão na ordem do cenário de uso e correspondem ao protótipo. | ☑ Sim | [Cenário](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#1-cenário) |

*Pontuação estimada do critério:* **1,0** / 1,0

### 2. Objetos envolvidos na resposta aos estímulos  (2,0 pontos)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| As lifelines representam instâncias/objetos pertinentes ao cenário, com nomes e tipos claros. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#3-diagrama-de-sequência) |
| Foram identificados objetos de interface (boundary), controle (control) e domínio (entity), quando necessários. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#3-diagrama-de-sequência) |
| Cada objeto tem uma responsabilidade justificável; não há objetos supérfluos. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#4-diagrama-de-classes-de-projeto) |
| Integrações externas previstas no cenário estão representadas (ex.: operadora de cartão). | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#3-diagrama-de-sequência) |

*Pontuação estimada do critério:* **2,0** / 2,0

### 3. Distribuição das responsabilidades entre objetos  (2,0 pontos)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| A interface recebe interações do ator, sem concentrar regras de negócio indevidamente. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#3-diagrama-de-sequência) |
| Objetos de controle coordenam o fluxo e delegam responsabilidades adequadamente. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#3-diagrama-de-sequência) |
| Objetos de domínio executam responsabilidades coerentes com seus dados. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#4-diagrama-de-classes-de-projeto) |
| Não há um único objeto realizando todas as operações do cenário. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#4-diagrama-de-classes-de-projeto) |

*Pontuação estimada do critério:* **2,0** / 2,0

### 4. Mensagens e assinaturas de métodos  (2,0 pontos)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| As mensagens têm nomes de operações significativos e verbos adequados. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#5-rastreabilidade) |
| As assinaturas apresentam parâmetros e tipos coerentes quando necessários. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#5-rastreabilidade) |
| Retornos e resultados relevantes são claros e consistentes com as mensagens. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#5-rastreabilidade) |
| Fragmentos alt/opt/loop e condições de guarda são utilizados corretamente quando necessários. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#3-diagrama-de-sequência) |
| Os fluxos alternativos e de exceção do cenário foram contemplados. | ☑ Sim | [Cenário](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#1-cenário) |

*Pontuação estimada do critério:* **2,0** / 2,0

### 5. Novas classes de projeto identificadas  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| Classes adicionais necessárias foram identificadas a partir das interações (ex.: controlador, coleção, serviço/processador). | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#4-diagrama-de-classes-de-projeto) |
| Cada classe nova possui responsabilidade definida e justificativa no cenário. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#4-diagrama-de-classes-de-projeto) |
| As classes de projeto não foram confundidas com atores ou telas do protótipo. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#4-diagrama-de-classes-de-projeto) |

*Pontuação estimada do critério:* **1,0** / 1,0

### 6. Rastreabilidade das operações  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| Cada operação relevante enviada a um objeto tem correspondência na classe receptora. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#5-rastreabilidade) |
| Nomes, parâmetros, tipos e retornos dos métodos são consistentes nos dois diagramas. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#5-rastreabilidade) |
| Não há métodos alocados na classe errada. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#5-rastreabilidade) |

*Pontuação estimada do critério:* **1,0** / 1,0

### 7. Relacionamentos e tipos de relacionamento  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| As relações entre classes derivam das interações e responsabilidades observadas. | ☑ Sim | [Relacionamentos](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#6-relacionamentos) |
| Associação, dependência, agregação, composição ou generalização são usados somente quando justificados. | ☑ Sim | [Relacionamentos](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#6-relacionamentos) |
| Multiplicidades e navegabilidade são coerentes quando aplicáveis; a notação UML está correta. | ☑ Sim | [Relacionamentos](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#6-relacionamentos) |

*Pontuação estimada do critério:* **1,0** / 1,0

**Pontuação total estimada do cenário 1: 10,0 / 10,0**

---

## Cópia 2 — Cenário 2: Seleção do plano e registro das preferências

**Passos do cenário:** 5–9 · **Seção da Wiki:** [Seleção do plano e registro das preferências](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias)

### 1. Estímulos do ator e respostas do sistema  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| Cada ação do ator prevista no cenário aparece como mensagem ou interação correspondente. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#3-diagrama-de-sequência) |
| O sistema responde a cada estímulo, inclusive nas condições de erro previstas. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#3-diagrama-de-sequência) |
| As interações estão na ordem do cenário de uso e correspondem ao protótipo. | ☑ Sim | [Cenário](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#1-cenário) |

*Pontuação estimada do critério:* **1,0** / 1,0

### 2. Objetos envolvidos na resposta aos estímulos  (2,0 pontos)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| As lifelines representam instâncias/objetos pertinentes ao cenário, com nomes e tipos claros. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#3-diagrama-de-sequência) |
| Foram identificados objetos de interface (boundary), controle (control) e domínio (entity), quando necessários. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#3-diagrama-de-sequência) |
| Cada objeto tem uma responsabilidade justificável; não há objetos supérfluos. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#4-diagrama-de-classes-de-projeto) |
| Integrações externas previstas no cenário estão representadas (ex.: operadora de cartão). | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#3-diagrama-de-sequência) |

*Pontuação estimada do critério:* **2,0** / 2,0

### 3. Distribuição das responsabilidades entre objetos  (2,0 pontos)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| A interface recebe interações do ator, sem concentrar regras de negócio indevidamente. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#3-diagrama-de-sequência) |
| Objetos de controle coordenam o fluxo e delegam responsabilidades adequadamente. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#3-diagrama-de-sequência) |
| Objetos de domínio executam responsabilidades coerentes com seus dados. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#4-diagrama-de-classes-de-projeto) |
| Não há um único objeto realizando todas as operações do cenário. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#4-diagrama-de-classes-de-projeto) |

*Pontuação estimada do critério:* **2,0** / 2,0

### 4. Mensagens e assinaturas de métodos  (2,0 pontos)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| As mensagens têm nomes de operações significativos e verbos adequados. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#5-rastreabilidade) |
| As assinaturas apresentam parâmetros e tipos coerentes quando necessários. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#5-rastreabilidade) |
| Retornos e resultados relevantes são claros e consistentes com as mensagens. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#5-rastreabilidade) |
| Fragmentos alt/opt/loop e condições de guarda são utilizados corretamente quando necessários. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#3-diagrama-de-sequência) |
| Os fluxos alternativos e de exceção do cenário foram contemplados. | ☑ Sim | [Cenário](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#1-cenário) |

*Pontuação estimada do critério:* **2,0** / 2,0

### 5. Novas classes de projeto identificadas  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| Classes adicionais necessárias foram identificadas a partir das interações (ex.: controlador, coleção, serviço/processador). | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#4-diagrama-de-classes-de-projeto) |
| Cada classe nova possui responsabilidade definida e justificativa no cenário. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#4-diagrama-de-classes-de-projeto) |
| As classes de projeto não foram confundidas com atores ou telas do protótipo. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#4-diagrama-de-classes-de-projeto) |

*Pontuação estimada do critério:* **1,0** / 1,0

### 6. Rastreabilidade das operações  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| Cada operação relevante enviada a um objeto tem correspondência na classe receptora. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#5-rastreabilidade) |
| Nomes, parâmetros, tipos e retornos dos métodos são consistentes nos dois diagramas. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#5-rastreabilidade) |
| Não há métodos alocados na classe errada. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#5-rastreabilidade) |

*Pontuação estimada do critério:* **1,0** / 1,0

### 7. Relacionamentos e tipos de relacionamento  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| As relações entre classes derivam das interações e responsabilidades observadas. | ☑ Sim | [Relacionamentos](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#6-relacionamentos) |
| Associação, dependência, agregação, composição ou generalização são usados somente quando justificados. | ☑ Sim | [Relacionamentos](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#6-relacionamentos) |
| Multiplicidades e navegabilidade são coerentes quando aplicáveis; a notação UML está correta. | ☑ Sim | [Relacionamentos](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#6-relacionamentos) |

*Pontuação estimada do critério:* **1,0** / 1,0

**Pontuação total estimada do cenário 2: 10,0 / 10,0**

---

## Cópia 3 — Cenário 3: Montagem do pedido

**Passos do cenário:** 10–19 · FA2 · **Seção da Wiki:** [Montagem do pedido](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido)

### 1. Estímulos do ator e respostas do sistema  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| Cada ação do ator prevista no cenário aparece como mensagem ou interação correspondente. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#3-diagrama-de-sequência) |
| O sistema responde a cada estímulo, inclusive nas condições de erro previstas. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#3-diagrama-de-sequência) |
| As interações estão na ordem do cenário de uso e correspondem ao protótipo. | ☑ Sim | [Cenário](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#1-cenário) |

*Pontuação estimada do critério:* **1,0** / 1,0

### 2. Objetos envolvidos na resposta aos estímulos  (2,0 pontos)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| As lifelines representam instâncias/objetos pertinentes ao cenário, com nomes e tipos claros. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#3-diagrama-de-sequência) |
| Foram identificados objetos de interface (boundary), controle (control) e domínio (entity), quando necessários. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#3-diagrama-de-sequência) |
| Cada objeto tem uma responsabilidade justificável; não há objetos supérfluos. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#4-diagrama-de-classes-de-projeto) |
| Integrações externas previstas no cenário estão representadas (ex.: operadora de cartão). | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#3-diagrama-de-sequência) |

*Pontuação estimada do critério:* **2,0** / 2,0

### 3. Distribuição das responsabilidades entre objetos  (2,0 pontos)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| A interface recebe interações do ator, sem concentrar regras de negócio indevidamente. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#3-diagrama-de-sequência) |
| Objetos de controle coordenam o fluxo e delegam responsabilidades adequadamente. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#3-diagrama-de-sequência) |
| Objetos de domínio executam responsabilidades coerentes com seus dados. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#4-diagrama-de-classes-de-projeto) |
| Não há um único objeto realizando todas as operações do cenário. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#4-diagrama-de-classes-de-projeto) |

*Pontuação estimada do critério:* **2,0** / 2,0

### 4. Mensagens e assinaturas de métodos  (2,0 pontos)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| As mensagens têm nomes de operações significativos e verbos adequados. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#5-rastreabilidade) |
| As assinaturas apresentam parâmetros e tipos coerentes quando necessários. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#5-rastreabilidade) |
| Retornos e resultados relevantes são claros e consistentes com as mensagens. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#5-rastreabilidade) |
| Fragmentos alt/opt/loop e condições de guarda são utilizados corretamente quando necessários. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#3-diagrama-de-sequência) |
| Os fluxos alternativos e de exceção do cenário foram contemplados. | ☑ Sim | [Cenário](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#1-cenário) |

*Pontuação estimada do critério:* **2,0** / 2,0

### 5. Novas classes de projeto identificadas  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| Classes adicionais necessárias foram identificadas a partir das interações (ex.: controlador, coleção, serviço/processador). | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#4-diagrama-de-classes-de-projeto) |
| Cada classe nova possui responsabilidade definida e justificativa no cenário. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#4-diagrama-de-classes-de-projeto) |
| As classes de projeto não foram confundidas com atores ou telas do protótipo. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#4-diagrama-de-classes-de-projeto) |

*Pontuação estimada do critério:* **1,0** / 1,0

### 6. Rastreabilidade das operações  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| Cada operação relevante enviada a um objeto tem correspondência na classe receptora. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#5-rastreabilidade) |
| Nomes, parâmetros, tipos e retornos dos métodos são consistentes nos dois diagramas. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#5-rastreabilidade) |
| Não há métodos alocados na classe errada. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#5-rastreabilidade) |

*Pontuação estimada do critério:* **1,0** / 1,0

### 7. Relacionamentos e tipos de relacionamento  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| As relações entre classes derivam das interações e responsabilidades observadas. | ☑ Sim | [Relacionamentos](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#6-relacionamentos) |
| Associação, dependência, agregação, composição ou generalização são usados somente quando justificados. | ☑ Sim | [Relacionamentos](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#6-relacionamentos) |
| Multiplicidades e navegabilidade são coerentes quando aplicáveis; a notação UML está correta. | ☑ Sim | [Relacionamentos](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#6-relacionamentos) |

*Pontuação estimada do critério:* **1,0** / 1,0

**Pontuação total estimada do cenário 3: 10,0 / 10,0**

---

## Cópia 4 — Cenário 4: Endereço de entrega

**Passos do cenário:** 20–23 · **Seção da Wiki:** [Endereço de entrega](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega)

### 1. Estímulos do ator e respostas do sistema  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| Cada ação do ator prevista no cenário aparece como mensagem ou interação correspondente. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#3-diagrama-de-sequência) |
| O sistema responde a cada estímulo, inclusive nas condições de erro previstas. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#3-diagrama-de-sequência) |
| As interações estão na ordem do cenário de uso e correspondem ao protótipo. | ☑ Sim | [Cenário](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#1-cenário) |

*Pontuação estimada do critério:* **1,0** / 1,0

### 2. Objetos envolvidos na resposta aos estímulos  (2,0 pontos)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| As lifelines representam instâncias/objetos pertinentes ao cenário, com nomes e tipos claros. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#3-diagrama-de-sequência) |
| Foram identificados objetos de interface (boundary), controle (control) e domínio (entity), quando necessários. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#3-diagrama-de-sequência) |
| Cada objeto tem uma responsabilidade justificável; não há objetos supérfluos. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#4-diagrama-de-classes-de-projeto) |
| Integrações externas previstas no cenário estão representadas (ex.: operadora de cartão). | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#3-diagrama-de-sequência) |

*Pontuação estimada do critério:* **2,0** / 2,0

### 3. Distribuição das responsabilidades entre objetos  (2,0 pontos)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| A interface recebe interações do ator, sem concentrar regras de negócio indevidamente. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#3-diagrama-de-sequência) |
| Objetos de controle coordenam o fluxo e delegam responsabilidades adequadamente. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#3-diagrama-de-sequência) |
| Objetos de domínio executam responsabilidades coerentes com seus dados. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#4-diagrama-de-classes-de-projeto) |
| Não há um único objeto realizando todas as operações do cenário. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#4-diagrama-de-classes-de-projeto) |

*Pontuação estimada do critério:* **2,0** / 2,0

### 4. Mensagens e assinaturas de métodos  (2,0 pontos)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| As mensagens têm nomes de operações significativos e verbos adequados. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#5-rastreabilidade) |
| As assinaturas apresentam parâmetros e tipos coerentes quando necessários. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#5-rastreabilidade) |
| Retornos e resultados relevantes são claros e consistentes com as mensagens. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#5-rastreabilidade) |
| Fragmentos alt/opt/loop e condições de guarda são utilizados corretamente quando necessários. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#3-diagrama-de-sequência) |
| Os fluxos alternativos e de exceção do cenário foram contemplados. | ☑ Sim | [Cenário](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#1-cenário) |

*Pontuação estimada do critério:* **2,0** / 2,0

### 5. Novas classes de projeto identificadas  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| Classes adicionais necessárias foram identificadas a partir das interações (ex.: controlador, coleção, serviço/processador). | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#4-diagrama-de-classes-de-projeto) |
| Cada classe nova possui responsabilidade definida e justificativa no cenário. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#4-diagrama-de-classes-de-projeto) |
| As classes de projeto não foram confundidas com atores ou telas do protótipo. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#4-diagrama-de-classes-de-projeto) |

*Pontuação estimada do critério:* **1,0** / 1,0

### 6. Rastreabilidade das operações  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| Cada operação relevante enviada a um objeto tem correspondência na classe receptora. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#5-rastreabilidade) |
| Nomes, parâmetros, tipos e retornos dos métodos são consistentes nos dois diagramas. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#5-rastreabilidade) |
| Não há métodos alocados na classe errada. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#5-rastreabilidade) |

*Pontuação estimada do critério:* **1,0** / 1,0

### 7. Relacionamentos e tipos de relacionamento  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| As relações entre classes derivam das interações e responsabilidades observadas. | ☑ Sim | [Relacionamentos](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#6-relacionamentos) |
| Associação, dependência, agregação, composição ou generalização são usados somente quando justificados. | ☑ Sim | [Relacionamentos](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#6-relacionamentos) |
| Multiplicidades e navegabilidade são coerentes quando aplicáveis; a notação UML está correta. | ☑ Sim | [Relacionamentos](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#6-relacionamentos) |

*Pontuação estimada do critério:* **1,0** / 1,0

**Pontuação total estimada do cenário 4: 10,0 / 10,0**

---

## Cópia 5 — Cenário 5: Pagamento e confirmação da assinatura

**Passos do cenário:** 24–31 · FA3 · **Seção da Wiki:** [Pagamento e confirmação da assinatura](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao)

### 1. Estímulos do ator e respostas do sistema  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| Cada ação do ator prevista no cenário aparece como mensagem ou interação correspondente. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#3-diagrama-de-sequência) |
| O sistema responde a cada estímulo, inclusive nas condições de erro previstas. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#3-diagrama-de-sequência) |
| As interações estão na ordem do cenário de uso e correspondem ao protótipo. | ☑ Sim | [Cenário](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#1-cenário) |

*Pontuação estimada do critério:* **1,0** / 1,0

### 2. Objetos envolvidos na resposta aos estímulos  (2,0 pontos)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| As lifelines representam instâncias/objetos pertinentes ao cenário, com nomes e tipos claros. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#3-diagrama-de-sequência) |
| Foram identificados objetos de interface (boundary), controle (control) e domínio (entity), quando necessários. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#3-diagrama-de-sequência) |
| Cada objeto tem uma responsabilidade justificável; não há objetos supérfluos. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#4-diagrama-de-classes-de-projeto) |
| Integrações externas previstas no cenário estão representadas (ex.: operadora de cartão). | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#3-diagrama-de-sequência) |

*Pontuação estimada do critério:* **2,0** / 2,0

### 3. Distribuição das responsabilidades entre objetos  (2,0 pontos)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| A interface recebe interações do ator, sem concentrar regras de negócio indevidamente. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#3-diagrama-de-sequência) |
| Objetos de controle coordenam o fluxo e delegam responsabilidades adequadamente. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#3-diagrama-de-sequência) |
| Objetos de domínio executam responsabilidades coerentes com seus dados. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#4-diagrama-de-classes-de-projeto) |
| Não há um único objeto realizando todas as operações do cenário. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#4-diagrama-de-classes-de-projeto) |

*Pontuação estimada do critério:* **2,0** / 2,0

### 4. Mensagens e assinaturas de métodos  (2,0 pontos)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| As mensagens têm nomes de operações significativos e verbos adequados. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#5-rastreabilidade) |
| As assinaturas apresentam parâmetros e tipos coerentes quando necessários. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#5-rastreabilidade) |
| Retornos e resultados relevantes são claros e consistentes com as mensagens. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#5-rastreabilidade) |
| Fragmentos alt/opt/loop e condições de guarda são utilizados corretamente quando necessários. | ☑ Sim | [Diagrama de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#3-diagrama-de-sequência) |
| Os fluxos alternativos e de exceção do cenário foram contemplados. | ☑ Sim | [Cenário](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#1-cenário) |

*Pontuação estimada do critério:* **2,0** / 2,0

### 5. Novas classes de projeto identificadas  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| Classes adicionais necessárias foram identificadas a partir das interações (ex.: controlador, coleção, serviço/processador). | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#4-diagrama-de-classes-de-projeto) |
| Cada classe nova possui responsabilidade definida e justificativa no cenário. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#4-diagrama-de-classes-de-projeto) |
| As classes de projeto não foram confundidas com atores ou telas do protótipo. | ☑ Sim | [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#4-diagrama-de-classes-de-projeto) |

*Pontuação estimada do critério:* **1,0** / 1,0

### 6. Rastreabilidade das operações  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| Cada operação relevante enviada a um objeto tem correspondência na classe receptora. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#5-rastreabilidade) |
| Nomes, parâmetros, tipos e retornos dos métodos são consistentes nos dois diagramas. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#5-rastreabilidade) |
| Não há métodos alocados na classe errada. | ☑ Sim | [Rastreabilidade](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#5-rastreabilidade) |

*Pontuação estimada do critério:* **1,0** / 1,0

### 7. Relacionamentos e tipos de relacionamento  (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki |
|---|---|---|
| As relações entre classes derivam das interações e responsabilidades observadas. | ☑ Sim | [Relacionamentos](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#6-relacionamentos) |
| Associação, dependência, agregação, composição ou generalização são usados somente quando justificados. | ☑ Sim | [Relacionamentos](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#6-relacionamentos) |
| Multiplicidades e navegabilidade são coerentes quando aplicáveis; a notação UML está correta. | ☑ Sim | [Relacionamentos](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#6-relacionamentos) |

*Pontuação estimada do critério:* **1,0** / 1,0

**Pontuação total estimada do cenário 5: 10,0 / 10,0**

---

## Conferência específica do cenário *Assinar Plano de Refeições*

| | Verificação | Onde está |
|---|---|---|
| ☑ | Validação de celular e código SMS, inclusive código inválido e limite de tentativas. | [Cenário 1 — DS1 e FA1](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#3-diagrama-de-sequência) |
| ☑ | Seleção do plano, preferências alimentares e itens do cardápio. | [Cenário 2](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#3-diagrama-de-sequência) · [Cenário 3](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#3-diagrama-de-sequência) |
| ☑ | Verificação da quantidade de refeições permitida pelo plano. | [Cenário 3 — FA2](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#3-diagrama-de-sequência) |
| ☑ | Registro do endereço e transição para Aguardando Pagamento. | [Cenário 4](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#3-diagrama-de-sequência) |
| ☑ | Autorização com operadora de cartão e tratamento de pagamento não autorizado. | [Cenário 5 — FA3](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#3-diagrama-de-sequência) |
| ☑ | Após aprovação: pagamento registrado, assinatura Ativa, pedido Aprovado, protocolo e confirmação. | [Cenário 5 — passos 28 a 31](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#3-diagrama-de-sequência) |

---

## Conferência da publicação e entrega

| | Verificação | Onde está |
|---|---|---|
| ☑ | Existe uma seção da Wiki para cada cenário de caso de uso. | [Índice de cenários na Home](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Home) — 5 seções |
| ☑ | Cada seção contém cenário, protótipo, diagrama de sequência e diagrama de classes de projeto correspondente. | [C1](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante#1-cenário) · [C2](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias#1-cenário) · [C3](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido#1-cenário) · [C4](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega#1-cenário) · [C5](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao#1-cenário) |
| ☑ | Os dois diagramas estão legíveis, identificados e atualizados na mesma versão. | Todos gerados a partir dos fontes versionados em `docs/diagramas/`, no mesmo padrão visual |
| ☑ | As classes, métodos e relacionamentos são consistentes entre os diagramas. | Seções *Rastreabilidade* e *Relacionamentos* de cada cenário |
| ☑ | O link da Wiki está acessível e foi incluído na entrega da tarefa. | <https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki> |

---

## Pontuação total estimada

**10,0 / 10,0** em cada um dos cinco cenários.

**Pendências antes da entrega:** nenhuma bloqueante. Melhoria opcional já identificada: substituir o link do protótipo por capturas de tela incorporadas em cada cenário.

---

> *Observação do instrumento: o checklist é uma ferramenta de autoavaliação e não substitui a avaliação do professor.*
# N1 · Entrega 2 — Diagrama de Classes de Domínio

**Caso de uso modelado:** *Assinar Plano de Refeições*  
**Ator principal:** Assinante · **Ator secundário:** Operadora de Cartão de Crédito

Este é o **modelo conceitual** do domínio: representa os conceitos do mundo real envolvidos no cenário de assinatura de marmitas, seus atributos e os relacionamentos entre eles.
Seguindo o roteiro da disciplina, o diagrama **não contém métodos, controladores, telas, serviços, repositórios ou qualquer classe de software** — essas classes aparecem somente no Diagrama de Classes de Projeto (N2 · Entrega 3).

---

## Diagrama

![Diagrama de Classes de Domínio](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/diagrama-de-classes-de-dominio.png)

<details>
<summary>Código-fonte do diagrama (Mermaid)</summary>

```mermaid
classDiagram
direction TB

class Assinante {
  -nome
  -celular
  -celularVerificado
}
class CodigoConfirmacao {
  -valor
  -dataHoraGeracao
  -tentativasInvalidas
  -validado
}
class PreferenciaAlimentar {
  -nome
  -descricao
}
class Endereco {
  -logradouro
  -numero
  -complemento
  -bairro
  -cidade
  -uf
  -cep
}
class PlanoAssinatura {
  -nome
  -quantidadeRefeicoes
  -periodicidade
  -valor
}
class Assinatura {
  -dataContratacao
  -status
  -protocolo
  -previsaoPrimeiraEntrega
}
class Pedido {
  -dataCriacao
  -status
}
class ItemPedido {
  -quantidade
}
class Cardapio {
  -nome
  -vigencia
}
class ItemCardapio {
  -codigo
  -nome
  -descricao
  -disponivel
}
class PratoPrincipal {
  -pesoGramas
}
class Acompanhamento {
  -porcao
}
class Sobremesa {
  -tipo
}
class Pagamento {
  -valor
  -dataHora
  -status
  -codigoAutorizacao
}
class CartaoCredito {
  -numeroMascarado
  -nomeTitular
  -validade
}

Assinante "1" -- "0..*" CodigoConfirmacao : recebe ▸
Assinante "1" *-- "0..1" Endereco : entrega em ▸
Assinante "1" -- "0..*" PreferenciaAlimentar : declara ▸
Assinante "1" -- "0..*" Assinatura : contrata ▸
Assinatura "0..*" -- "1" PlanoAssinatura : refere-se a ▸
Assinatura "1" *-- "1" Pedido : compõe ▸
Assinatura "1" *-- "0..*" Pagamento : registra ▸
Pagamento "0..*" -- "1" CartaoCredito : autorizado com ▸
Pedido "1" *-- "1..*" ItemPedido : contém ▸
ItemPedido "0..*" -- "1" ItemCardapio : seleciona ▸
Cardapio "1" o-- "1..*" ItemCardapio : oferece ▸
ItemCardapio "0..*" -- "0..*" PreferenciaAlimentar : atende ▸
ItemCardapio <|-- PratoPrincipal
ItemCardapio <|-- Acompanhamento
ItemCardapio <|-- Sobremesa
```

</details>

> **Classe associativa:** `ItemPedido` é a classe associativa da associação **Pedido ─ ItemCardapio**.
> Ela existe porque o atributo `quantidade` não pertence nem ao pedido nem ao item do cardápio, e sim ao *vínculo* entre os dois (o mesmo item pode ser escolhido por vários pedidos, cada um com a sua quantidade).

---

## 1. Identificação das classes

Classes obtidas a partir dos substantivos do cenário de uso e do protótipo de telas (Entrega 1), já eliminados os termos que são atributos, sinônimos ou classes de software.

| # | Classe | Conceito no domínio |
|---|---|---|
| 1 | **Assinante** | Pessoa que contrata o serviço de marmitas |
| 2 | **CodigoConfirmacao** | Código enviado por SMS para validar o celular do assinante |
| 3 | **PreferenciaAlimentar** | Restrição/preferência declarada (Tradicional, Vegetariana, Sem lactose…) |
| 4 | **Endereco** | Local de entrega das refeições |
| 5 | **PlanoAssinatura** | Pacote contratável: quantidade de refeições, periodicidade e valor |
| 6 | **Assinatura** | Contrato firmado entre o assinante e um plano |
| 7 | **Pedido** | Conjunto de refeições montado para a assinatura |
| 8 | **ItemPedido** | Item escolhido no pedido, com a quantidade *(classe associativa)* |
| 9 | **Cardapio** | Conjunto de itens oferecidos no período |
| 10 | **ItemCardapio** | Item oferecido no cardápio (abstrato) |
| 11 | **PratoPrincipal** | Especialização de item do cardápio |
| 12 | **Acompanhamento** | Especialização de item do cardápio |
| 13 | **Sobremesa** | Especialização de item do cardápio |
| 14 | **Pagamento** | Tentativa de pagamento da assinatura e seu resultado |
| 15 | **CartaoCredito** | Meio de pagamento informado pelo assinante |

**Termos descartados e por quê**

| Termo do cenário | Decisão |
|---|---|
| SMS, Tela, Botão, Resumo | Interface/tecnologia — não é conceito do domínio |
| Operadora de Cartão de Crédito | Ator secundário (sistema externo); aparece no DS e no DCP, não no domínio |
| Protocolo, Status, Valor total | Atributos, não classes |
| Usuário / Cliente | Sinônimos de **Assinante** |

---

## 2. Identificação dos atributos

Cada atributo é um dado simples do conceito. Observações de modelagem:

- `Assinante.celularVerificado` registra se o código de confirmação já foi validado — é a pré-condição para o passo de escolha do plano.
- `CodigoConfirmacao.tentativasInvalidas` sustenta a regra do fluxo alternativo FA1 (3 tentativas).
- `Pagamento.status` distingue tentativas **aprovadas** e **recusadas** (FA3); por isso a assinatura mantém o histórico de pagamentos, e não apenas o último.
- `CartaoCredito.numeroMascarado` já aparece no modelo conceitual, porque o número completo não é informação que o domínio precise guardar.
- `periodicidade`, `status` e `tipo` são valores enumerados (Semanal/Quinzenal/Mensal; Em elaboração/Aguardando pagamento/Ativa/Encerrada sem ativação; etc.).

---

## 3. Associações: nome, sentido de leitura e multiplicidade

O símbolo ▸ indica o **sentido de leitura** do nome da associação.

| Associação | Leitura | Multiplicidade | Justificativa |
|---|---|---|---|
| Assinante **recebe** ▸ CodigoConfirmacao | Assinante recebe código | 1 : 0..* | A cada solicitação um novo código é gerado (FA1.5) |
| Assinante **declara** ▸ PreferenciaAlimentar | Assinante declara preferência | 1 : 0..* | Pode declarar nenhuma, uma ou várias |
| Assinante **entrega em** ▸ Endereco | Assinante entrega em endereço | 1 : 0..1 | O endereço só é informado no passo 20 |
| Assinante **contrata** ▸ Assinatura | Assinante contrata assinatura | 1 : 0..* | Um assinante pode ter mais de uma assinatura ao longo do tempo |
| Assinatura **refere-se a** ▸ PlanoAssinatura | Assinatura refere-se a plano | 0..* : 1 | Cada assinatura contrata exatamente um plano |
| Assinatura **compõe** ▸ Pedido | Assinatura compõe pedido | 1 : 1 | O pedido nasce e morre com a assinatura |
| Assinatura **registra** ▸ Pagamento | Assinatura registra pagamento | 1 : 0..* | Cada tentativa (aprovada ou recusada) fica registrada |
| Pagamento **autorizado com** ▸ CartaoCredito | Pagamento autorizado com cartão | 0..* : 1 | O mesmo cartão pode pagar várias tentativas |
| Pedido **contém** ▸ ItemPedido | Pedido contém item | 1 : 1..* | Um pedido válido tem ao menos um prato principal |
| ItemPedido **seleciona** ▸ ItemCardapio | Item do pedido seleciona item do cardápio | 0..* : 1 | O item do pedido aponta para um item ofertado |
| Cardapio **oferece** ▸ ItemCardapio | Cardápio oferece item | 1 : 1..* | O cardápio reúne os itens do período |
| ItemCardapio **atende** ▸ PreferenciaAlimentar | Item atende preferência | 0..* : 0..* | Um item pode ser vegetariano e sem lactose ao mesmo tempo |

---

## 4. Tipos de relacionamento utilizados

| Tipo | Onde aparece | Por quê |
|---|---|---|
| **Associação simples** | Assinante–Assinatura, Assinatura–PlanoAssinatura, Pagamento–CartaoCredito, ItemCardapio–PreferenciaAlimentar | Conceitos independentes que apenas se relacionam; o plano e as preferências existem sem a assinatura |
| **Composição** (◆ preenchido) | Assinatura ◆ Pedido, Assinatura ◆ Pagamento, Pedido ◆ ItemPedido, Assinante ◆ Endereco | A parte não existe fora do todo e é destruída com ele: não há pedido sem assinatura, nem item de pedido sem pedido |
| **Agregação** (◇ vazio) | Cardapio ◇ ItemCardapio | O item do cardápio tem vida própria: continua existindo quando um cardápio é substituído por outro e pode ser reaproveitado |
| **Classe associativa** | ItemPedido, entre Pedido e ItemCardapio | O atributo `quantidade` pertence ao vínculo, não a nenhuma das duas pontas |
| **Generalização** | ItemCardapio ◁ PratoPrincipal / Acompanhamento / Sobremesa | As três categorias compartilham código, nome, descrição e disponibilidade, mas têm atributos próprios e limites próprios no plano |

---

## 5. Regras de negócio refletidas no modelo

1. O celular precisa estar verificado (`Assinante.celularVerificado`) antes da escolha do plano.
2. O código de confirmação admite no máximo **3 tentativas** inválidas (`tentativasInvalidas`).
3. A quantidade de refeições do pedido é limitada por `PlanoAssinatura.quantidadeRefeicoes` — por isso o pedido chega ao plano através da `Assinatura`, que é quem conhece o plano contratado.
4. Todo pedido deve conter pelo menos um item (multiplicidade `1..*` em ItemPedido), sendo obrigatório ao menos um prato principal.
5. A assinatura só se torna **Ativa** quando existe um `Pagamento` com status *aprovado*; caso contrário permanece *Aguardando pagamento* ou é *Encerrada sem ativação* (FA3).

---

*Próxima entrega:* [[N2 · Entrega 3 — Diagramas de Sequência|N2‐Entrega‐3‐Diagramas‐de‐Sequencia]] · [[Diagrama de Classes de Projeto|N2‐Entrega‐3‐Diagrama‐de‐Classes‐de‐Projeto]]
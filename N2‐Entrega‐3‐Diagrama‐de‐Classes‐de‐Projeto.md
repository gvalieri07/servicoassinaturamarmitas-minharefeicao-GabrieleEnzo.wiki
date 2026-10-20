# N2 · Entrega 3 — Diagrama de Classes de Projeto

Derivado dos [[Diagramas de Sequência|N2‐Entrega‐3‐Diagramas‐de‐Sequencia]] e do [[Diagrama de Classes de Domínio|N1‐Entrega‐2‐Diagrama‐de‐Classes‐de‐Dominio]].

O Diagrama de Classes de Projeto (DCP) evolui o modelo conceitual da **N1 · Entrega 2** (classes de domínio) acrescentando
**tipos, visibilidade, métodos (vindos dos diagramas de sequência), navegabilidade** e as classes de
software necessárias para a implementação (controlador, serviços, repositórios e tela).
Para ficar legível, ele é apresentado em duas vistas.

## Organização em camadas (pacotes)

| Pacote | Responsabilidade | Classes |
|---|---|---|
| `ui` | Interação com o assinante (telas do storyboard) | `TelaAssinatura`, `DemonstracaoCenarios` |
| `controle` | Recebe as operações de sistema e coordena o caso de uso | `AssinarPlanoController`, `ConfirmacaoAssinatura`, `PagamentoNaoAutorizadoException` |
| `dominio` | Conceitos e regras de negócio | `Assinante`, `CodigoConfirmacao`, `PlanoAssinatura`, `Assinatura`, `Pedido`, `ItemPedido`, `Cardapio`, `ItemCardapio` (+ subclasses), `Endereco`, `Pagamento`, `CartaoCredito`, enums e exceções |
| `servico` | Integrações externas (atores secundários) | `ServicoSMS`, `OperadoraCartao` (+ simulações), `RespostaAutorizacao`, `GeradorProtocolo` |
| `persistencia` | Armazenamento (em memória) | `RepositorioPlanos`, `RepositorioAssinantes`, `RepositorioAssinaturas`, `DadosIniciais` |

Dependências permitidas: `ui → controle → dominio / servico / persistencia`. O domínio não depende de nenhuma outra camada.

---

## Vista 1 — Classes de domínio (projeto)

![DCP – Domínio](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/dcp-1-dominio.png)

**Relacionamentos**

| Relacionamento | Tipo | Multiplicidade | Justificativa |
|---|---|---|---|
| Assinatura ◆— Pedido | Composição | 1 : 1 | O pedido só existe dentro da assinatura e é criado por ela |
| Assinatura ◆— Pagamento | Composição | 1 : 0..* | Cada tentativa de pagamento (aprovada ou recusada) pertence à assinatura |
| Pedido ◆— ItemPedido | Composição | 1 : 0..* | Itens do pedido não existem sem o pedido |
| Cardapio ◆— ItemCardapio | Composição | 1 : 0..* | O cardápio é o todo que contém os itens oferecidos |
| ItemPedido → ItemCardapio | Associação (classe associativa) | 0..* : 1 | `ItemPedido` guarda a **quantidade** de cada item escolhido |
| Assinatura → Assinante | Associação | 0..* : 1 | Um assinante pode ter várias assinaturas |
| Assinatura → PlanoAssinatura | Associação | 0..* : 1 | Cada assinatura contrata um plano |
| Pedido → PlanoAssinatura | Associação | 0..* : 1 | O pedido consulta o limite de refeições do plano |
| Assinante → Endereco | Associação | 1 : 0..1 | Endereço de entrega (objeto de valor) |
| ItemCardapio ◁— PratoPrincipal / Acompanhamento / Sobremesa | Generalização | — | Categorias do cardápio com comportamento comum |

<details>
<summary>Código-fonte Mermaid do diagrama</summary>

```mermaid
classDiagram
direction TB
class Assinante {
  -celular: String
  -celularVerificado: boolean
  -preferencias: Set~PreferenciaAlimentar~
  +confirmarCelular() void
  +registrarPreferencias(prefs: Set~PreferenciaAlimentar~) void
  +definirEnderecoEntrega(e: Endereco) void
}
class CodigoConfirmacao {
  +MAXIMO_TENTATIVAS: int = 3$
  -valor: String
  -tentativasInvalidas: int
  -validado: boolean
  +gerar(random: Random)$ CodigoConfirmacao
  +validar(informado: String) boolean
  +isBloqueado() boolean
  +getTentativasRestantes() int
  +gerarMensagemSMS() String
}
class Endereco {
  <<value object>>
  -logradouro: String
  -numero: String
  -complemento: String
  -bairro: String
  -cidade: String
  -uf: String
  -cep: String
}
class PlanoAssinatura {
  -id: int
  -nome: String
  -quantidadeRefeicoes: int
  -periodicidade: Periodicidade
  -valor: BigDecimal
  +getLimitePor(c: CategoriaItem) int
}
class Assinatura {
  -status: StatusAssinatura
  -protocolo: String
  -previsaoPrimeiraEntrega: LocalDate
  +calcularValorTotal() BigDecimal
  +adicionarItemAoPedido(item: ItemCardapio, qtd: int) void
  +aguardarPagamento() void
  +registrarPagamento(p: Pagamento) void
  +atribuirProtocolo(protocolo: String) void
  +encerrarSemAtivacao() void
}
class Pedido {
  -status: StatusPedido
  +adicionarItem(item: ItemCardapio, qtd: int) void
  +getQuantidadeSelecionada(c: CategoriaItem) int
  +getQuantidadeDisponivel(c: CategoriaItem) int
  +possuiPratoPrincipal() boolean
  ~aprovar() void
  ~cancelar() void
}
class ItemPedido {
  -quantidade: int
  ~acrescentar(qtd: int) void
}
class Cardapio {
  +listarDisponiveis(c: CategoriaItem, prefs: Set~PreferenciaAlimentar~) List~ItemCardapio~
  +buscarPorCodigo(codigo: String) Optional~ItemCardapio~
}
class ItemCardapio {
  <<abstract>>
  -codigo: String
  -nome: String
  -caracteristicas: Set~PreferenciaAlimentar~
  -disponivel: boolean
  +getCategoria()* CategoriaItem
  +atende(prefs: Set~PreferenciaAlimentar~) boolean
}
class PratoPrincipal {
  -pesoGramas: int
}
class Acompanhamento
class Sobremesa
class Pagamento {
  -valor: BigDecimal
  -dataHora: LocalDateTime
  -cartaoMascarado: String
  -status: StatusPagamento
  -codigoAutorizacao: String
  +isAprovado() boolean
}
class CartaoCredito {
  -numero: String
  -nomeTitular: String
  -validade: YearMonth
  -cvv: String
  +getNumeroMascarado() String
}
class Periodicidade {
  <<enumeration>>
  SEMANAL
  QUINZENAL
  MENSAL
}
class PreferenciaAlimentar {
  <<enumeration>>
  TRADICIONAL
  VEGETARIANA
  SEM_LACTOSE
}
class CategoriaItem {
  <<enumeration>>
  PRATO_PRINCIPAL
  ACOMPANHAMENTO
  SOBREMESA
}
class StatusAssinatura {
  <<enumeration>>
  EM_ELABORACAO
  AGUARDANDO_PAGAMENTO
  ATIVA
  ENCERRADA_SEM_ATIVACAO
}
class StatusPedido {
  <<enumeration>>
  EM_ELABORACAO
  APROVADO
  CANCELADO
}
Assinatura "0..*" --> "1" Assinante : pertence a
Assinatura "0..*" --> "1" PlanoAssinatura : contrata
Assinatura "1" *-- "1" Pedido : compõe
Assinatura "1" *-- "0..*" Pagamento : registra
Assinante --> "0..1" Endereco : enderecoEntrega
Pedido "0..*" --> "1" PlanoAssinatura : limitado por
Pedido "1" *-- "0..*" ItemPedido : contém
ItemPedido "0..*" --> "1" ItemCardapio : refere-se a
Cardapio "1" *-- "0..*" ItemCardapio : oferece
ItemCardapio <|-- PratoPrincipal
ItemCardapio <|-- Acompanhamento
ItemCardapio <|-- Sobremesa
PlanoAssinatura --> Periodicidade
Assinante --> PreferenciaAlimentar
ItemCardapio --> PreferenciaAlimentar
Assinatura --> StatusAssinatura
Pedido --> StatusPedido
Pagamento ..> CartaoCredito : mascara
```

</details>

---

## Vista 2 — Interface, controle, serviços e persistência

![DCP – Controle e serviços](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/dcp-2-controle-servicos.png)

As classes marcadas com «domínio» estão detalhadas na Vista 1.

<details>
<summary>Código-fonte Mermaid do diagrama</summary>

```mermaid
classDiagram
direction LR
class TelaAssinatura {
  -controller: AssinarPlanoController
  -in: Scanner
  +executar() void
  -telaCelular() void
  -telaCodigo() void
  -telaPlanos() void
  -telaPreferencias() void
  -telaSelecao(categoria: CategoriaItem, obrigatorio: boolean) void
  -telaResumoPedido() void
  -telaEndereco() void
  -telaPagamento() void
}
class AssinarPlanoController {
  -assinante: Assinante
  -codigo: CodigoConfirmacao
  -assinatura: Assinatura
  +informarCelular(celular: String) void
  +solicitarNovoCodigo() void
  +validarCodigo(codigo: String) boolean
  +getTentativasRestantes() int
  +listarPlanos() List~PlanoAssinatura~
  +selecionarPlano(idPlano: int) void
  +registrarPreferencias(prefs: Set~PreferenciaAlimentar~) void
  +listarItens(categoria: CategoriaItem) List~ItemCardapio~
  +adicionarAoPedido(codigoItem: String, qtd: int) void
  +getQuantidadeDisponivel(categoria: CategoriaItem) int
  +obterPedido() Pedido
  +informarEndereco(endereco: Endereco) void
  +obterValorTotal() BigDecimal
  +pagar(numero: String, titular: String, validade: String, cvv: String) ConfirmacaoAssinatura
  +desistirDaAssinatura() void
  +getStatusAssinatura() StatusAssinatura
}
class ConfirmacaoAssinatura {
  <<DTO>>
  -protocolo: String
  -plano: String
  -periodicidade: String
  -refeicoes: List~String~
  -enderecoEntrega: String
  -previsaoPrimeiraEntrega: LocalDate
  -valorTotal: BigDecimal
  ~de(a: Assinatura)$ ConfirmacaoAssinatura
}
class ServicoSMS {
  <<interface>>
  +enviar(celular: String, mensagem: String) void
}
class ServicoSMSSimulado
class OperadoraCartao {
  <<interface>>
  +autorizar(cartao: CartaoCredito, valor: BigDecimal) RespostaAutorizacao
}
class OperadoraCartaoSimulada
class RespostaAutorizacao {
  -aprovado: boolean
  -codigoAutorizacao: String
  -mensagem: String
}
class GeradorProtocolo {
  +gerar() String
}
class RepositorioPlanos {
  +listarDisponiveis() List~PlanoAssinatura~
  +buscarPorId(id: int) Optional~PlanoAssinatura~
}
class RepositorioAssinantes {
  +salvar(a: Assinante) void
  +buscarPorCelular(celular: String) Optional~Assinante~
}
class RepositorioAssinaturas {
  +salvar(a: Assinatura) void
}
class Assinante {
  <<domínio>>
}
class CodigoConfirmacao {
  <<domínio>>
}
class Assinatura {
  <<domínio>>
}
class Cardapio {
  <<domínio>>
}
class PlanoAssinatura {
  <<domínio>>
}
class CartaoCredito {
  <<domínio>>
}
class Pagamento {
  <<domínio>>
}
TelaAssinatura --> "1" AssinarPlanoController : usa
AssinarPlanoController --> "1" ServicoSMS
AssinarPlanoController --> "1" OperadoraCartao
AssinarPlanoController --> "1" RepositorioPlanos
AssinarPlanoController --> "1" RepositorioAssinantes
AssinarPlanoController --> "1" RepositorioAssinaturas
AssinarPlanoController --> "1" Cardapio
AssinarPlanoController --> "1" GeradorProtocolo
AssinarPlanoController --> "0..1" Assinante : sessão
AssinarPlanoController --> "0..1" CodigoConfirmacao : sessão
AssinarPlanoController --> "0..1" Assinatura : sessão
AssinarPlanoController ..> ConfirmacaoAssinatura : «create»
AssinarPlanoController ..> CartaoCredito : «create»
AssinarPlanoController ..> Pagamento : «create»
ServicoSMSSimulado ..|> ServicoSMS
OperadoraCartaoSimulada ..|> OperadoraCartao
OperadoraCartao ..> RespostaAutorizacao
RepositorioPlanos o-- "0..*" PlanoAssinatura
RepositorioAssinantes o-- "0..*" Assinante
RepositorioAssinaturas o-- "0..*" Assinatura
```

</details>

---

## Mapeamento: mensagens dos Diagramas de Sequência → métodos das classes de projeto

Cada método abaixo existe porque uma mensagem foi trocada em algum diagrama de sequência.

| Mensagem no DS | Classe que recebe | Método na classe de projeto | DS |
|---|---|---|---|
| `informarCelular(celular)` | `AssinarPlanoController` | `+informarCelular(String)` | DS1 |
| `buscarPorCelular(celular)` | `RepositorioAssinantes` | `+buscarPorCelular(String)` | DS1 |
| `gerar(random)` | `CodigoConfirmacao` | `+gerar(Random)` *(estático)* | DS1 |
| `gerarMensagemSMS()` | `CodigoConfirmacao` | `+gerarMensagemSMS()` | DS1 |
| `enviar(celular, mensagem)` | `ServicoSMS` *(interface)* | `+enviar(String, String)` | DS1 |
| `validar(codigo)` | `CodigoConfirmacao` | `+validar(String)` | DS1 |
| `getTentativasRestantes()` | `CodigoConfirmacao` | `+getTentativasRestantes()` | DS1 (FA1) |
| `confirmarCelular()` | `Assinante` | `+confirmarCelular()` | DS1 |
| `listarDisponiveis()` | `RepositorioPlanos` | `+listarDisponiveis()` | DS2 |
| `buscarPorId(idPlano)` | `RepositorioPlanos` | `+buscarPorId(int)` | DS2 |
| `«create» new Assinatura(a, p)` | `Assinatura` | construtor | DS2 |
| `registrarPreferencias(prefs)` | `Assinante` | `+registrarPreferencias(Set)` | DS2 |
| `listarDisponiveis(categoria, prefs)` | `Cardapio` | `+listarDisponiveis(CategoriaItem, Set)` | DS3 |
| `atende(prefs)` | `ItemCardapio` | `+atende(Set)` | DS3 |
| `getCategoria()` | `ItemCardapio` *(abstrato)* | `+getCategoria()` *(polimórfico)* | DS3 |
| `buscarPorCodigo(codigo)` | `Cardapio` | `+buscarPorCodigo(String)` | DS3 |
| `adicionarItemAoPedido(item, qtd)` | `Assinatura` | `+adicionarItemAoPedido(ItemCardapio, int)` | DS3 |
| `adicionarItem(item, qtd)` | `Pedido` | `+adicionarItem(ItemCardapio, int)` | DS3 |
| `getLimitePor(categoria)` | `PlanoAssinatura` | `+getLimitePor(CategoriaItem)` | DS3 (FA2) |
| `getQuantidadeSelecionada(categoria)` | `Pedido` | `+getQuantidadeSelecionada(CategoriaItem)` | DS3 |
| `«create» new Endereco(...)` | `Endereco` | construtor com validação | DS4 |
| `definirEnderecoEntrega(e)` | `Assinante` | `+definirEnderecoEntrega(Endereco)` | DS4 |
| `aguardarPagamento()` | `Assinatura` | `+aguardarPagamento()` | DS4 |
| `possuiPratoPrincipal()` | `Pedido` | `+possuiPratoPrincipal()` | DS4 |
| `calcularValorTotal()` | `Assinatura` | `+calcularValorTotal()` | DS5 |
| `autorizar(cartao, valor)` | `OperadoraCartao` *(interface)* | `+autorizar(CartaoCredito, BigDecimal)` | DS5 |
| `registrarPagamento(pg)` | `Assinatura` | `+registrarPagamento(Pagamento)` | DS5 |
| `aprovar()` / `cancelar()` | `Pedido` | `~aprovar()` / `~cancelar()` | DS5 |
| `gerar()` | `GeradorProtocolo` | `+gerar()` | DS5 |
| `de(as)` | `ConfirmacaoAssinatura` | `~de(Assinatura)` *(estático)* | DS5 |
| `encerrarSemAtivacao()` | `Assinatura` | `+encerrarSemAtivacao()` | DS5 (FA3.6) |

### Classes de projeto novas (não existem no diagrama de domínio)

| Classe | Estereótipo / padrão | Por que surgiu a partir do diagrama de sequência |
|---|---|---|
| `AssinarPlanoController` | **Controlador** (GRASP Controller) | Recebe todos os estímulos do ator e redistribui as mensagens |
| `TelaAssinatura` | Fronteira (UI) | Origem dos estímulos; não contém regra de negócio |
| `Cardapio` | **Collection** | Precisa filtrar e buscar itens por categoria e preferência (DS3) |
| `RepositorioPlanos`, `RepositorioAssinantes`, `RepositorioAssinaturas` | **Collections / Pure Fabrication** | Guardar e recuperar objetos não é papel das classes de domínio |
| `ServicoSMS`, `OperadoraCartao` | **Interfaces de serviço** (Indirection / Protected Variations) | Fronteira com os sistemas externos acionados no DS1 e no DS5 |
| `GeradorProtocolo` | **Processador / Pure Fabrication** | Gerar o número de protocolo não pertence a nenhuma classe do domínio (DS5) |
| `RespostaAutorizacao`, `ConfirmacaoAssinatura` | **DTO** | Transportam o resultado da operadora e da confirmação sem expor objetos de domínio |

---

## Diagramas de Classes de Projeto por cenário

O enunciado pede um diagrama de classes de projeto **correspondente a cada cenário de caso de uso**. As vistas 1 e 2 acima mostram o sistema inteiro; abaixo estão os recortes de cada cenário, contendo apenas as classes que trocam mensagens no diagrama de sequência correspondente, já com os métodos ali identificados.

| Cenário | Diagrama de sequência | Passos | Classes de projeto introduzidas |
|---|---|---|---|
| 1 — Identificação do assinante | DS1 | 1–4 + FA1 | `ServicoSMS`, `ServicoSMSSimulado`, `RepositorioAssinantes` |
| 2 — Seleção de plano e preferências | DS2 | 5–9 | `RepositorioPlanos` |
| 3 — Montagem do pedido | DS3 | 10–19 + FA2 | `Cardapio` *(collection)* |
| 4 — Endereço de entrega | DS4 | 20–23 | `RepositorioAssinaturas` |
| 5 — Pagamento e confirmação | DS5 | 24–31 + FA3 | `OperadoraCartao`, `RespostaAutorizacao`, `GeradorProtocolo`, `ConfirmacaoAssinatura` |


### Cenário 1 — Identificação do assinante

*Corresponde ao diagrama de sequência **DS1***

![Identificação do assinante](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/dcp-cenario1.png)

O controlador recebe os estímulos `informarCelular` e `validarCodigo` e distribui: quem decide sobre o código é o próprio `CodigoConfirmacao` (Information Expert), que encapsula `tentativasInvalidas` e lança `TentativasEsgotadasException` na terceira falha. O envio de SMS passa pela interface `ServicoSMS`, de modo que trocar a implementação simulada por uma real não afeta nenhuma outra classe (Protected Variations).


### Cenário 2 — Seleção de plano e registro de preferências

*Corresponde ao diagrama de sequência **DS2***

![Seleção de plano e registro de preferências](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/dcp-cenario2.png)

A `Assinatura` é criada pelo controlador e, por ser quem compõe o pedido, é ela quem instancia o `Pedido` (Creator). Os valores categóricos viram enumerações: `Periodicidade`, `PreferenciaAlimentar` e `StatusAssinatura`. O construtor de `Assinatura` consulta `isCelularVerificado()`, o que impede pular a etapa anterior.


### Cenário 3 — Montagem do pedido

*Corresponde ao diagrama de sequência **DS3***

![Montagem do pedido](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/dcp-cenario3.png)

O filtro por preferências fica em `ItemCardapio.atende(prefs)` e a categoria vem de `getCategoria()`, redefinido por `PratoPrincipal`, `Acompanhamento` e `Sobremesa` (Polymorphism). A regra do limite do plano fica em `Pedido`, que consulta `PlanoAssinatura.getLimitePor(categoria)` e lança `LimiteRefeicoesExcedidoException` (FA2). O controlador chama `assinatura.adicionarItemAoPedido(...)` em vez de navegar até o pedido, respeitando a Lei de Demeter.


### Cenário 4 — Endereço de entrega

*Corresponde ao diagrama de sequência **DS4***

![Endereço de entrega](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/dcp-cenario4.png)

`Endereco` é um objeto de valor imutável que valida os próprios campos no construtor. A transição de status fica concentrada em `Assinatura.aguardarPagamento()`, que só autoriza a mudança se o pedido tiver prato principal e o endereço estiver preenchido — caso contrário lança `RegraNegocioException`.


### Cenário 5 — Pagamento e confirmação

*Corresponde ao diagrama de sequência **DS5***

![Pagamento e confirmação](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/dcp-cenario5.png)

A operadora (ator secundário) é acessada pela interface `OperadoraCartao`, que devolve o DTO `RespostaAutorizacao`. `Assinatura.registrarPagamento()` concentra a regra de ativação e manda o `Pedido` se aprovar ou se cancelar. `GeradorProtocolo` é uma Pure Fabrication, e o resultado volta para a tela como o DTO imutável `ConfirmacaoAssinatura`, sem expor objetos de domínio mutáveis.


---

## Princípios de Orientação a Objetos aplicados

**Encapsulamento**
- Todos os atributos são `private`; coleções são expostas apenas como listas/conjuntos **não modificáveis**.
- As mudanças de estado só acontecem por métodos com regra: `Assinatura.aguardarPagamento()`,
  `registrarPagamento()`, `encerrarSemAtivacao()`; `Pedido.aprovar()`/`cancelar()` têm visibilidade de pacote.
- `CodigoConfirmacao` não expõe o valor do código; `CartaoCredito` oferece o número mascarado para exibição
  e `Pagamento` guarda apenas o número mascarado.

**Alta coesão**
- Cada classe tem uma única responsabilidade: `Pedido` cuida da composição e do limite de refeições;
  `CodigoConfirmacao`, das tentativas; `Assinatura`, do ciclo de vida; `TelaAssinatura`, apenas da interação.
- O controlador não contém regras de negócio: só coordena.

**Baixo acoplamento**
- Atores/sistemas externos ficam atrás das interfaces `ServicoSMS` e `OperadoraCartao`
  (implementações simuladas podem ser trocadas por reais sem alterar o controlador).
- Dependências são **injetadas pelo construtor** do controlador (montadas em `App`).
- A tela conhece apenas o controlador e recebe o resultado final por um DTO (`ConfirmacaoAssinatura`).
- O controlador não navega `assinatura.getPedido().adicionarItem(...)`: chama `assinatura.adicionarItemAoPedido(...)`.

**Padrões GRASP utilizados:** Controller, Information Expert, Creator, Pure Fabrication
(`GeradorProtocolo`, repositórios), Indirection e Protected Variations (interfaces de serviço), Polymorphism
(`ItemCardapio.getCategoria()`).

---

## Rastreabilidade: Domínio (N1 · Entrega 2) → Projeto (N2 · Entrega 3)

| Classe de domínio (N1 · Entrega 2) | Classe de projeto (N2 · Entrega 3) | O que mudou |
|---|---|---|
| Assinante | `Assinante` | + métodos `confirmarCelular`, `registrarPreferencias`, `definirEnderecoEntrega` |
| Código de Confirmação | `CodigoConfirmacao` | + regra de 3 tentativas encapsulada |
| Plano de Assinatura | `PlanoAssinatura` | + `getLimitePor(categoria)` |
| Assinatura | `Assinatura` | + máquina de status e composição de Pedido/Pagamento |
| Pedido / Item do Pedido | `Pedido` / `ItemPedido` | + validação do limite (FA2) |
| Cardápio / Prato / Acompanhamento / Sobremesa | `Cardapio` / `ItemCardapio` + subclasses | + filtro por preferências |
| Preferência Alimentar, Periodicidade | enums | atributos categóricos viram enumerações |
| Endereço | `Endereco` | objeto de valor imutável |
| Pagamento / Cartão de Crédito | `Pagamento` / `CartaoCredito` | + mascaramento do número |
| Operadora de Cartão (ator) | `OperadoraCartao` (interface) | fronteira com o sistema externo |
| — | `AssinarPlanoController`, `TelaAssinatura`, repositórios, `GeradorProtocolo`, `ServicoSMS` | classes de software introduzidas no projeto |



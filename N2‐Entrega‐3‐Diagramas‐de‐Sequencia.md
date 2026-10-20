# N2 · Entrega 3 — Diagramas de Sequência

Partem do [[Diagrama de Classes de Domínio (N1 · Entrega 2)|N1‐Entrega‐2‐Diagrama‐de‐Classes‐de‐Dominio]] e dão origem ao [[Diagrama de Classes de Projeto|N2‐Entrega‐3‐Diagrama‐de‐Classes‐de‐Projeto]].

Os diagramas modelam as **operações de sistema** do caso de uso *Assinar Plano de Refeições*.
Toda mensagem vinda da interface (`:TelaAssinatura`) passa pelo controlador de caso de uso
(`:AssinarPlanoController`, padrão GRASP *Controller*), que delega o trabalho às classes
especialistas do domínio. Os fluxos alternativos aparecem em fragmentos `alt`/`opt`/`loop`.

| Diagrama | Passos do fluxo principal | Fluxos alternativos |
|---|---|---|
| DS1 – Identificar assinante | 1 a 4 | FA1 (código inválido / 3 tentativas) |
| DS2 – Selecionar plano e preferências | 5 a 9 | — |
| DS3 – Selecionar refeições | 10 a 19 | FA2 (quantidade acima do plano) |
| DS4 – Informar endereço | 20 a 23 | — |
| DS5 – Pagamento e confirmação | 24 a 31 | FA3 (pagamento não autorizado / desistência) |

### Estímulos do ator e operações de sistema

Cada estímulo gerado pelo **Assinante** (ou pelo ator secundário **Operadora de Cartão**) corresponde a uma operação de sistema recebida pelo controlador `:AssinarPlanoController`.

| # | Estímulo do ator | Operação de sistema | Resposta do sistema | Diagrama |
|---|---|---|---|---|
| 1 | Informa o número de celular | `informarCelular(celular)` | Gera e envia o código por SMS | DS1 |
| 2 | Informa o código recebido | `validarCodigo(codigo)` | Valida o código / informa tentativas restantes | DS1 |
| 3 | Solicita novo código | `solicitarNovoCodigo()` | Gera e reenvia o código | DS1 (FA1.5) |
| 4 | Pede a lista de planos | `listarPlanos()` | Exibe planos disponíveis | DS2 |
| 5 | Seleciona um plano | `selecionarPlano(idPlano)` | Cria a assinatura e o pedido | DS2 |
| 6 | Informa preferências alimentares | `registrarPreferencias(prefs)` | Registra as preferências do assinante | DS2 |
| 7 | Pede os itens de uma categoria | `listarItens(categoria)` | Exibe itens compatíveis com as preferências | DS3 |
| 8 | Escolhe item e quantidade | `adicionarAoPedido(codigo, qtd)` | Adiciona ao pedido ou acusa limite excedido | DS3 (FA2) |
| 9 | Pede o resumo do pedido | `obterPedido()` | Exibe a composição do pedido | DS3 |
| 10 | Informa o endereço de entrega | `informarEndereco(endereco)` | Armazena o endereço e muda o status | DS4 |
| 11 | Informa os dados do cartão | `pagar(numero, titular, validade, cvv)` | Autoriza na operadora e confirma a assinatura | DS5 |
| 12 | Desiste após recusa do pagamento | `desistirDaAssinatura()` | Encerra a assinatura sem ativação | DS5 (FA3.6) |

**Distribuição de responsabilidades (GRASP):** o controlador **não** executa regras de negócio — ele apenas recebe o estímulo e redistribui as mensagens para o objeto *especialista* da informação: `CodigoConfirmacao` (tentativas), `Cardapio`/`ItemCardapio` (filtro por preferências), `Pedido`/`PlanoAssinatura` (limite de refeições), `Assinatura` (ciclo de vida e valor total).

---

## DS1 – Identificar assinante (passos 1–4) + FA1

![DS1](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/ds1-identificacao.png)

**Decisões de projeto**
- `CodigoConfirmacao` é o *especialista* na regra de tentativas: guarda o valor e o contador e decide
  quando lançar `TentativasEsgotadasException` (FA1.5). O valor do código não tem *getter* público (encapsulamento).
- O envio de SMS é feito através da interface `ServicoSMS` (*Indirection / Protected Variations*).

<details>
<summary>Código-fonte Mermaid do diagrama</summary>

```mermaid
sequenceDiagram
    autonumber
    title DS1 – Identificar assinante (passos 1–4) + FA1
    actor A as Assinante
    participant T as :TelaAssinatura
    participant C as :AssinarPlanoController
    participant RA as :RepositorioAssinantes
    participant AS as a:Assinante
    participant CC as cod:CodigoConfirmacao
    participant SMS as :ServicoSMS

    A->>T: informa celular
    T->>C: informarCelular(celular)
    C->>AS: normalizarCelular(celular)
    C->>RA: buscarPorCelular(celular)
    RA-->>C: Optional<Assinante>
    opt assinante ainda não cadastrado
        C->>AS: «create» new Assinante(celular)
    end
    C->>CC: «create» gerar(random)
    C->>CC: gerarMensagemSMS()
    CC-->>C: mensagem
    C->>SMS: enviar(celular, mensagem)
    T-->>A: "Código enviado por SMS"

    loop até validar (máx. 3 tentativas)
        A->>T: informa código
        T->>C: validarCodigo(codigo)
        C->>CC: validar(codigo)
        alt código válido
            CC-->>C: true
            C->>AS: confirmarCelular()
            C->>RA: salvar(a)
            C-->>T: true
            T-->>A: "Código validado" (segue para o passo 5)
        else FA1 – código inválido (1ª ou 2ª tentativa)
            CC-->>C: false
            C-->>T: false
            T->>C: getTentativasRestantes()
            T-->>A: "Código inválido, tente novamente"
        else FA1.5 – 3ª tentativa inválida
            CC--xC: TentativasEsgotadasException
            C--xT: TentativasEsgotadasException
            T-->>A: "Validação encerrada, solicite novo código"
            A->>T: solicita novo código
            T->>C: solicitarNovoCodigo()
            C->>CC: «create» gerar(random)
            C->>SMS: enviar(celular, mensagem)
        end
    end
```

</details>

---

## DS2 – Selecionar plano e registrar preferências (passos 5–9)

![DS2](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/ds2-plano-preferencias.png)

**Decisões de projeto**
- `Assinatura` é criada pelo controlador quando o plano é confirmado e **cria o seu `Pedido`**
  (*Creator*: a assinatura compõe o pedido).
- O construtor de `Assinatura` verifica se o celular foi validado, impedindo que a regra seja pulada.

<details>
<summary>Código-fonte Mermaid do diagrama</summary>

```mermaid
sequenceDiagram
    autonumber
    title DS2 – Selecionar plano e registrar preferências (passos 5–9)
    actor A as Assinante
    participant T as :TelaAssinatura
    participant C as :AssinarPlanoController
    participant RP as :RepositorioPlanos
    participant P as p:PlanoAssinatura
    participant AS as a:Assinante
    participant ASN as as:Assinatura
    participant PD as :Pedido
    participant RA as :RepositorioAssinantes

    T->>C: listarPlanos()
    C->>RP: listarDisponiveis()
    RP-->>C: List<PlanoAssinatura>
    C-->>T: planos
    T-->>A: exibe planos (qtd. refeições, periodicidade, valor)

    A->>T: seleciona plano e confirma
    T->>C: selecionarPlano(idPlano)
    C->>RP: buscarPorId(idPlano)
    RP-->>C: p
    C->>ASN: «create» new Assinatura(a, p)
    ASN->>AS: isCelularVerificado()
    ASN->>PD: «create» new Pedido(p)
    Note over ASN: status = EM_ELABORACAO

    T-->>A: solicita preferências alimentares
    A->>T: informa preferências (ex.: Vegetariana, Sem lactose)
    T->>C: registrarPreferencias(prefs)
    C->>AS: registrarPreferencias(prefs)
    C->>RA: salvar(a)
    T-->>A: "Preferências registradas"
```

</details>

---

## DS3 – Selecionar pratos, acompanhamentos e sobremesas (passos 10–19) + FA2

![DS3](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/ds3-selecao-refeicoes.png)

**Decisões de projeto**
- `ItemCardapio.atende(prefs)` decide se o item serve às preferências (*Information Expert*);
  o `Cardapio` apenas filtra.
- `Pedido.adicionarItem` consulta `PlanoAssinatura.getLimitePor(categoria)` e lança
  `LimiteRefeicoesExcedidoException` quando a seleção ultrapassa o plano (FA2).
- O controlador fala com `Assinatura`, que delega ao `Pedido` (*Lei de Demeter* → baixo acoplamento).

<details>
<summary>Código-fonte Mermaid do diagrama</summary>

```mermaid
sequenceDiagram
    autonumber
    title DS3 – Selecionar pratos, acompanhamentos e sobremesas (passos 10–19) + FA2
    actor A as Assinante
    participant T as :TelaAssinatura
    participant C as :AssinarPlanoController
    participant CD as :Cardapio
    participant IC as i:ItemCardapio
    participant ASN as as:Assinatura
    participant PD as :Pedido
    participant P as p:PlanoAssinatura
    participant IP as :ItemPedido

    Note over A,IP: O bloco abaixo se repete para cada categoria: PRATO_PRINCIPAL (10–12), ACOMPANHAMENTO (13–15), SOBREMESA (16–18)

    T->>C: listarItens(categoria)
    C->>CD: listarDisponiveis(categoria, a.getPreferencias())
    loop para cada item do cardápio
        CD->>IC: getCategoria(), isDisponivel(), atende(prefs)
    end
    CD-->>C: List<ItemCardapio>
    C-->>T: itens compatíveis
    T-->>A: exibe itens da categoria

    loop enquanto o assinante seleciona itens
        A->>T: código do item + quantidade
        T->>C: adicionarAoPedido(codigo, qtd)
        C->>CD: buscarPorCodigo(codigo)
        CD-->>C: i
        C->>ASN: adicionarItemAoPedido(i, qtd)
        ASN->>PD: adicionarItem(i, qtd)
        PD->>P: getLimitePor(categoria)
        P-->>PD: limite
        PD->>PD: getQuantidadeSelecionada(categoria)
        alt dentro do limite
            PD->>IP: «create» new ItemPedido(i, qtd)
            T-->>A: "Adicionado ao pedido"
        else FA2 – quantidade superior à permitida
            PD--xASN: LimiteRefeicoesExcedidoException
            ASN--xC: LimiteRefeicoesExcedidoException
            C--xT: LimiteRefeicoesExcedidoException
            T-->>A: informa limite do plano e pede ajuste
            Note over A,T: Após a correção, retorna ao ponto da seleção
        end
    end

    T->>C: obterPedido()
    C-->>T: pedido (somente leitura)
    T-->>A: exibe composição completa do pedido (passo 19)
```

</details>

---

## DS4 – Informar endereço de entrega (passos 20–23)

![DS4](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/ds4-endereco.png)

**Decisões de projeto**
- `Endereco` é um *objeto de valor* imutável que valida os próprios dados (CEP, UF, obrigatórios).
- `Assinatura.aguardarPagamento()` controla a transição de status e só a permite com
  pedido e endereço preenchidos.

<details>
<summary>Código-fonte Mermaid do diagrama</summary>

```mermaid
sequenceDiagram
    autonumber
    title DS4 – Informar endereço de entrega (passos 20–23)
    actor A as Assinante
    participant T as :TelaAssinatura
    participant E as e:Endereco
    participant C as :AssinarPlanoController
    participant AS as a:Assinante
    participant RA as :RepositorioAssinantes
    participant ASN as as:Assinatura
    participant PD as :Pedido
    participant RS as :RepositorioAssinaturas

    T-->>A: solicita endereço de entrega
    A->>T: informa logradouro, nº, bairro, cidade, UF, CEP
    T->>E: «create» new Endereco(...)
    Note right of E: valida campos obrigatórios, UF e CEP
    A->>T: confirma endereço
    T->>C: informarEndereco(e)
    C->>AS: definirEnderecoEntrega(e)
    C->>RA: salvar(a)
    C->>ASN: aguardarPagamento()
    ASN->>PD: possuiPratoPrincipal()
    ASN->>AS: getEnderecoEntrega()
    Note over ASN: status = AGUARDANDO_PAGAMENTO
    C->>RS: salvar(as)
    T-->>A: "Endereço armazenado"
```

</details>

---

## DS5 – Efetuar pagamento e confirmar assinatura (passos 24–31) + FA3

![DS5](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/ds5-pagamento.png)

**Decisões de projeto**
- A Operadora de Cartão (ator secundário) é acessada pela interface `OperadoraCartao`.
- `Assinatura.registrarPagamento()` concentra a regra de ativação: aprovado → `ATIVA` e pedido `APROVADO`;
  recusado → permanece `AGUARDANDO_PAGAMENTO` (FA3.3).
- `GeradorProtocolo` é uma *Pure Fabrication*: gerar números de protocolo não pertence a nenhuma classe do domínio.
- O resultado volta para a tela como o DTO imutável `ConfirmacaoAssinatura`, sem expor objetos de domínio mutáveis.

<details>
<summary>Código-fonte Mermaid do diagrama</summary>

```mermaid
sequenceDiagram
    autonumber
    title DS5 – Efetuar pagamento e confirmar assinatura (passos 24–31) + FA3
    actor A as Assinante
    participant T as :TelaAssinatura
    participant C as :AssinarPlanoController
    participant ASN as as:Assinatura
    participant CR as c:CartaoCredito
    participant OP as :OperadoraCartao
    participant PG as pg:Pagamento
    participant PD as :Pedido
    participant GP as :GeradorProtocolo
    participant CF as :ConfirmacaoAssinatura
    actor OPR as Operadora de Cartão

    T->>C: obterValorTotal()
    C->>ASN: calcularValorTotal()
    ASN-->>C: valor
    T-->>A: exibe valor total e solicita dados do cartão

    loop até aprovar ou o assinante desistir
        A->>T: número, titular, validade, CVV
        T->>C: pagar(numero, titular, validade, cvv)
        C->>CR: «create» new CartaoCredito(...)
        C->>ASN: calcularValorTotal()
        C->>OP: autorizar(c, valor)
        OP->>OPR: solicita autorização
        OPR-->>OP: resposta
        OP-->>C: RespostaAutorizacao
        C->>PG: «create» new Pagamento(valor, c, aprovado, codAut)
        C->>ASN: registrarPagamento(pg)
        alt pagamento aprovado
            Note over ASN: status = ATIVA
            ASN->>PD: aprovar()
            Note over PD: status = APROVADO
            C->>GP: gerar()
            GP-->>C: protocolo
            C->>ASN: atribuirProtocolo(protocolo)
            C->>CF: «create» de(as)
            C-->>T: ConfirmacaoAssinatura
            T-->>A: plano, refeições, periodicidade, endereço,<br/>previsão da 1ª entrega e protocolo
        else FA3 – pagamento não autorizado
            Note over ASN: permanece AGUARDANDO_PAGAMENTO
            C--xT: PagamentoNaoAutorizadoException
            T-->>A: "Pagamento não aprovado. Tentar novamente?"
            opt FA3.6 – assinante não deseja tentar novamente
                A->>T: não
                T->>C: desistirDaAssinatura()
                C->>ASN: encerrarSemAtivacao()
                ASN->>PD: cancelar()
                Note over ASN: status = ENCERRADA_SEM_ATIVACAO
            end
        end
    end
```

</details>

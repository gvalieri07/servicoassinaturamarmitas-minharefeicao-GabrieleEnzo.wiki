# N1 · Entrega 2 — Implementação em Java e Mapeamento UML → Código

Código-fonte: **[github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo)** — instruções de compilação e execução no [`README.md`](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo#readme).

## Estrutura (padrão de projeto Java / Maven)

```
src/main/java/br/mackenzie/minharefeicao/
├── App.java                          # composição das dependências e ponto de entrada
├── ui/            TelaAssinatura, DemonstracaoCenarios, Formatador
├── controle/      AssinarPlanoController, ConfirmacaoAssinatura, PagamentoNaoAutorizadoException
├── dominio/       Assinante, CodigoConfirmacao, PlanoAssinatura, Assinatura, Pedido, ItemPedido,
│                  Cardapio, ItemCardapio, PratoPrincipal, Acompanhamento, Sobremesa, Endereco,
│                  Pagamento, CartaoCredito, enums e exceções de regra de negócio
├── servico/       ServicoSMS, ServicoSMSSimulado, OperadoraCartao, OperadoraCartaoSimulada,
│                  RespostaAutorizacao, GeradorProtocolo
└── persistencia/  RepositorioPlanos, RepositorioAssinantes, RepositorioAssinaturas, DadosIniciais
src/test/java/br/mackenzie/minharefeicao/TesteRegrasNegocio.java
```

## Regras de mapeamento UML → Java

| Elemento UML | Em Java | Exemplo no projeto |
|---|---|---|
| Classe | `class` | `public class Assinatura` |
| Classe abstrata / operação abstrata (itálico) | `abstract class` / `abstract` method | `ItemCardapio.getCategoria()` |
| Generalização | `extends` | `PratoPrincipal extends ItemCardapio` |
| Interface / Realização | `interface` / `implements` | `OperadoraCartaoSimulada implements OperadoraCartao` |
| Enumeração | `enum` | `StatusAssinatura`, `Periodicidade` |
| Atributo `-nome: Tipo` | campo `private Tipo nome` | `private StatusAssinatura status` |
| Atributo estático (sublinhado) | `static` | `CodigoConfirmacao.MAXIMO_TENTATIVAS` |
| Visibilidade `+ - ~` | `public`, `private`, pacote (sem modificador) | `Pedido.aprovar()` é `~` (pacote) |
| Associação navegável multiplicidade 1 | referência `final` recebida no construtor | `Assinatura.plano` |
| Associação multiplicidade 0..1 | referência que pode ser `null` | `Assinante.enderecoEntrega` |
| Associação multiplicidade 0..* | `List<>` / `Set<>` | `Cardapio.itens` |
| Composição ◆ | a parte é **criada e mantida pelo todo** e nunca exposta para alteração | `Assinatura` cria `new Pedido(plano)`; `Pedido` cria `new ItemPedido(...)` |
| Agregação ◇ | coleção de objetos que existem independentemente | repositórios guardam `Assinante`/`Assinatura` |
| Classe associativa | classe com referência para a outra ponta + atributos próprios | `ItemPedido { item, quantidade }` |
| Dependência «create» | `new` dentro de um método | controlador cria `CartaoCredito` e `Pagamento` em `pagar(...)` |
| Mensagem do diagrama de sequência | chamada de método | `C->>ASN: registrarPagamento(pg)` ⇒ `assinatura.registrarPagamento(pagamento)` |
| Fragmento `alt` / `opt` / `loop` | `if/else`, `try/catch`, laços | FA2 ⇒ `throw new LimiteRefeicoesExcedidoException(...)` |

## Exemplo: do DS5 para o código

Diagrama de sequência DS5 (mensagens 6 a 20) → `AssinarPlanoController.pagar(...)`:

```java
public ConfirmacaoAssinatura pagar(String numeroCartao, String titular, String validadeMMAA, String cvv) {
    exigirAssinatura();
    CartaoCredito cartao = new CartaoCredito(numeroCartao, titular, validadeMMAA, cvv);   // «create»
    BigDecimal valor = assinatura.calcularValorTotal();
    RespostaAutorizacao resposta = operadora.autorizar(cartao, valor);                   // ator secundário
    Pagamento pagamento = new Pagamento(valor, cartao, resposta.isAprovado(), resposta.getCodigoAutorizacao());
    assinatura.registrarPagamento(pagamento);
    repositorioAssinaturas.salvar(assinatura);
    if (!resposta.isAprovado()) {
        throw new PagamentoNaoAutorizadoException(resposta.getMensagem());               // FA3
    }
    assinatura.atribuirProtocolo(geradorProtocolo.gerar());
    return ConfirmacaoAssinatura.de(assinatura);
}
```

E a regra de status fica no especialista (`Assinatura`):

```java
public void registrarPagamento(Pagamento pagamento) {
    exigirStatus(StatusAssinatura.AGUARDANDO_PAGAMENTO);
    pagamentos.add(pagamento);
    if (pagamento.isAprovado()) {
        status = StatusAssinatura.ATIVA;
        pedido.aprovar();
        previsaoPrimeiraEntrega = LocalDate.now().plusDays(DIAS_PARA_PRIMEIRA_ENTREGA);
    }
}
```

## Exemplo: FA2 no `Pedido` (DS3)

```java
public void adicionarItem(ItemCardapio item, int quantidade) {
    ...
    CategoriaItem categoria = item.getCategoria();
    int limite = plano.getLimitePor(categoria);
    int jaSelecionado = getQuantidadeSelecionada(categoria);
    if (jaSelecionado + quantidade > limite) {
        throw new LimiteRefeicoesExcedidoException(categoria, limite, jaSelecionado);
    }
    ...
    itens.add(new ItemPedido(item, quantidade));   // composição: Pedido cria seus itens
}
```

## Cenários demonstrados

Executar `java -cp out br.mackenzie.minharefeicao.App --demo`:

| # | Cenário | Resultado esperado |
|---|---|---|
| 1 | Fluxo principal | Assinatura **Ativa**, pedido **Aprovado**, protocolo `MR-AAAAMMDD-000001` e previsão de entrega |
| 2 | FA1 – código inválido | 2 erros com tentativas restantes; no 3º a validação é encerrada; novo código é aceito |
| 3 | FA2 – limite do plano | Tentativa de 7 pratos no plano de 5 é bloqueada; ajuste para 1 é aceito |
| 4 | FA3 – pagamento recusado | Cartão final `0000` é recusado, status permanece *Aguardando Pagamento*; outro cartão é aprovado |
| 5 | FA3.6 – desistência | Assinatura fica *Encerrada sem ativação* |

Testes automatizados (`TesteRegrasNegocio`): 9 casos cobrindo o fluxo principal e todos os fluxos alternativos.

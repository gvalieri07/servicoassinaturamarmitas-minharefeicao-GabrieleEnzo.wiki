# N2 · Entrega 4 — Implementação do Cenário do Caso de Uso

**Caso de uso:** Assinar Plano de Refeições · **Ator principal:** Assinante · **Ator secundário:** Operadora de Cartão de Crédito

**Objetivo da entrega:** traduzir o modelo dinâmico do sistema (os diagramas de sequência da [Entrega 3](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/N2%E2%80%90Entrega%E2%80%903%E2%80%90Diagramas%E2%80%90de%E2%80%90Sequencia)) em código Java, mantendo a correspondência entre o que foi modelado e o que foi implementado.

| O que o enunciado pede | Onde está nesta entrega |
|---|---|
| Implementar o cenário do diagrama de sequência | [`src/main/java/br/mackenzie/minharefeicao`](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/tree/main/src/main/java/br/mackenzie/minharefeicao) — seção [Correspondência UML → Java](#3-correspondência-uml--java) |
| Objetos **fronteira**, **controle** e **entidade (domínio)** | pacotes `ui`, `controle` e `dominio` — seção [Arquitetura](#2-arquitetura-em-camadas) |
| **Persistência** em arquivo txt, csv ou BD | arquivos `.txt` gravados em `dados/` — seção [Persistência](#4-persistência-em-arquivos-de-texto) |
| Organização no GitHub e na Wiki | este repositório e esta Wiki |
| README com as orientações de execução | [README do repositório](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/#readme) — resumo na seção [Como executar](#5-como-executar) |
| Vídeo explicando o código por meio dos diagramas UML | seção [Vídeo](#8-vídeo-da-entrega) |

---

## 1. O que foi implementado

Os 31 passos do cenário e os três fluxos alternativos modelados na Entrega 3:

| Trecho do cenário | Passos | Diagrama | Implementação |
|---|---|---|---|
| [Identificação do assinante](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%901%E2%80%90Identificacao%E2%80%90do%E2%80%90Assinante) | 1–4 | DS1 | `TelaAssinatura.telaCelular/telaCodigo` → `AssinarPlanoController.informarCelular/validarCodigo` |
| [Plano e preferências](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%902%E2%80%90Plano%E2%80%90e%E2%80%90Preferencias) | 5–9 | DS2 | `TelaAssinatura.telaPlanos/telaPreferencias` → `selecionarPlano/registrarPreferencias` |
| [Montagem do pedido](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%903%E2%80%90Montagem%E2%80%90do%E2%80%90Pedido) | 10–19 | DS3 | `TelaAssinatura.telaSelecao` → `listarItens/adicionarAoPedido` |
| [Endereço de entrega](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%904%E2%80%90Endereco%E2%80%90de%E2%80%90Entrega) | 20–23 | DS4 | `TelaAssinatura.telaEndereco` → `informarEndereco` |
| [Pagamento e confirmação](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Cenario%E2%80%905%E2%80%90Pagamento%E2%80%90e%E2%80%90Confirmacao) | 24–31 | DS5 | `TelaAssinatura.telaPagamento` → `pagar/desistirDaAssinatura` |
| **FA1** — código inválido (3 tentativas) | — | DS1 | `CodigoConfirmacao.validar` + `TentativasEsgotadasException` |
| **FA2** — quantidade acima do plano | — | DS3 | `Pedido.adicionarItem` + `LimiteRefeicoesExcedidoException` |
| **FA3 / FA3.6** — pagamento recusado e desistência | — | DS5 | `Assinatura.registrarPagamento/encerrarSemAtivacao` + `PagamentoNaoAutorizadoException` |

---

## 2. Arquitetura em camadas

As camadas seguem a divisão de responsabilidades do diagrama de classes de projeto: a **fronteira** conversa com o ator, o **controlador** recebe as operações de sistema e delega, as **entidades** concentram as regras e os **repositórios** cuidam da persistência.

```mermaid
flowchart LR
    Ator([Assinante]) --> F
    subgraph F["ui — objetos fronteira"]
        M[MenuPrincipal]
        T[TelaAssinatura]
        C[TelaConsultaAssinaturas]
    end
    subgraph K["controle"]
        CT[AssinarPlanoController]
    end
    subgraph D["dominio — entidades"]
        E1[Assinante / CodigoConfirmacao]
        E2[Assinatura / Pedido / ItemPedido]
        E3[Cardapio / ItemCardapio / PlanoAssinatura]
        E4[Endereco / CartaoCredito / Pagamento]
    end
    subgraph S["servico"]
        S1[ServicoSMS]
        S2[OperadoraCartao]
        S3[GeradorProtocolo]
    end
    subgraph P["persistencia"]
        R1[RepositorioAssinantes]
        R2[RepositorioAssinaturas]
        R3[RepositorioPlanos]
        AT[ArquivoTexto]
    end
    Arq[("dados/*.txt")]
    Op([Operadora de Cartão])

    M --> T
    M --> C
    T --> CT
    C --> R2
    CT --> D
    CT --> S
    CT --> R1
    CT --> R2
    CT --> R3
    S2 -.-> Op
    R1 --> AT
    R2 --> AT
    AT --> Arq
```

Classes da camada de persistência acrescentadas nesta entrega ([fonte em `docs/diagramas/dcp-6-persistencia.mmd`](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/blob/main/docs/diagramas/dcp-6-persistencia.mmd)):

| Classe | Estereótipo | Responsabilidade |
|---|---|---|
| `ArquivoTexto` | pure fabrication | Ler e gravar registros em `.txt` (campos separados por um caractere separador, UTF-8), com escape de separador e de quebra de linha |
| `RepositorioAssinantes` | collection | Guardar assinantes e traduzir objeto ⇄ registro de `assinantes.txt` |
| `RepositorioAssinaturas` | collection | Guardar assinaturas e reconstruir pedido e pagamentos a partir de três arquivos relacionados pelo código da assinatura |
| `MenuPrincipal`, `TelaConsultaAssinaturas` | fronteira | Manter a aplicação em execução e exibir o que já está gravado |

**Decisões de projeto**

- Os repositórios têm **dois modos**: em memória (construtor sem argumentos, usado nos testes e na demonstração) e persistente (recebendo a pasta de dados). Nenhuma classe de domínio sabe que existe arquivo — a tradução objeto ⇄ registro fica nos repositórios.
- Para recarregar o que foi gravado sem violar a máquina de estados, as entidades expõem métodos de **reconstituição** (`Assinatura.restaurar`, `Pedido.restaurar`, `Pagamento.restaurar`): os estados lidos do arquivo são resultado de transições que já ocorreram em outra execução.
- O controlador continua sem regra de negócio: ele recebe o estímulo, delega ao especialista e manda o repositório gravar.

---

## 3. Correspondência UML → Java

Cada mensagem dos diagramas de sequência tem um método correspondente no código. A tabela abaixo é a visão consolidada; as tabelas de rastreabilidade por cenário estão nas páginas da Entrega 3.

| # | Mensagem no diagrama de sequência | Classe | Método no código |
|---|---|---|---|
| 1–2 | `informarCelular(celular)` | [`AssinarPlanoController`](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/blob/main/src/main/java/br/mackenzie/minharefeicao/controle/AssinarPlanoController.java) | `informarCelular(String)` |
| 2 | `normalizarCelular(celular)` | `Assinante` | `normalizarCelular(String)` (estático) |
| 2 | `gerar(random)` / `enviar(celular, mensagem)` | `CodigoConfirmacao` / `ServicoSMS` | `gerar(Random)` / `enviar(String, String)` |
| 3–4 | `validarCodigo(codigo)` | `AssinarPlanoController` | `validarCodigo(String)` |
| FA1 | `validar(informado)` | `CodigoConfirmacao` | `validar(String)` → `TentativasEsgotadasException` |
| 5–6 | `listarPlanos()` / `selecionarPlano(idPlano)` | `AssinarPlanoController` | `listarPlanos()` / `selecionarPlano(int)` |
| 7 | `«create» new Assinatura(a, p)` | `Assinatura` | construtor (cria o `Pedido` — Creator) |
| 8–9 | `registrarPreferencias(prefs)` | `Assinante` | `registrarPreferencias(Set~PreferenciaAlimentar~)` |
| 10,13,16 | `listarDisponiveis(categoria, prefs)` | `Cardapio` | `listarDisponiveis(CategoriaItem, Set~PreferenciaAlimentar~)` |
| 11,14,17 | `adicionarAoPedido(codigo, qtd)` | `AssinarPlanoController` | `adicionarAoPedido(String, int)` |
| 12,15,18 | `adicionarItem(i, qtd)` | `Pedido` | `adicionarItem(ItemCardapio, int)` |
| FA2 | `getLimitePor(categoria)` | `PlanoAssinatura` | `getLimitePor(CategoriaItem)` → `LimiteRefeicoesExcedidoException` |
| 19 | `obterPedido()` | `AssinarPlanoController` | `obterPedido()` |
| 20–22 | `«create» new Endereco(...)` / `informarEndereco(e)` | `Endereco` / `AssinarPlanoController` | construtor com validação / `informarEndereco(Endereco)` |
| 23 | `aguardarPagamento()` | `Assinatura` | `aguardarPagamento()` |
| 24 | `calcularValorTotal()` | `Assinatura` | `calcularValorTotal()` |
| 25–27 | `autorizar(c, valor)` | `OperadoraCartao` | `autorizar(CartaoCredito, BigDecimal)` → `RespostaAutorizacao` |
| 28–29 | `registrarPagamento(pg)` | `Assinatura` | `registrarPagamento(Pagamento)` (ativa a assinatura e aprova o pedido) |
| 30 | `gerar()` | `GeradorProtocolo` | `gerar()` → `MR-AAAAMMDD-NNNNNN` |
| 31 | `de(as)` | `ConfirmacaoAssinatura` | `de(Assinatura)` (DTO devolvido à fronteira) |
| FA3.6 | `encerrarSemAtivacao()` | `Assinatura` | `encerrarSemAtivacao()` |

---

## 4. Persistência em arquivos de texto

Formato: um registro por linha, campos separados por `|`, codificação UTF-8. O separador e as quebras de linha dentro de um campo são escapados, de modo que qualquer texto digitado pelo assinante pode ser gravado.

```text
assinantes.txt    ->  celular | celularVerificado | preferencias | logradouro | numero | complemento | bairro | cidade | uf | cep
assinaturas.txt   ->  codigo | celular | idPlano | dataCriacao | statusAssinatura | statusPedido | protocolo | previsaoPrimeiraEntrega
itens_pedido.txt  ->  codigoAssinatura | codigoItem | quantidade
pagamentos.txt    ->  codigoAssinatura | dataHora | valor | cartaoMascarado | status | codigoAutorizacao
```

Exemplo real gravado pela execução registrada nas evidências:

```text
# assinantes.txt
11987654321|true|VEGETARIANA,SEM_LACTOSE|Rua da Consolação|930|Prédio 31|Consolação|São Paulo|SP|01302907

# assinaturas.txt
AS-20261115194500-001|11987654321|1|2026-11-15T19:45:00.105|ATIVA|APROVADO|MR-20261115-000001|2026-11-18

# itens_pedido.txt
AS-20261115194500-001|P4|5
AS-20261115194500-001|A1|3
AS-20261115194500-001|S2|2

# pagamentos.txt
AS-20261115194500-001|2026-11-15T19:45:06.354|149.90|**** **** **** 0000|RECUSADO|
AS-20261115194500-001|2026-11-15T19:45:07.604|149.90|**** **** **** 1111|APROVADO|AUT1001
```

- O **número completo do cartão e o CVV nunca são gravados** — apenas os quatro últimos dígitos, no formato mascarado.
- Planos e cardápio são pré-cadastrados em `DadosIniciais` e carregados em memória; não são cadastros administrativos persistidos.
- Ao iniciar, os repositórios leem os arquivos e **reconstroem os objetos de domínio**: a opção 2 do menu lista assinaturas criadas em execuções anteriores.

---

## 5. Como executar

Requisito: **JDK 17 ou superior**. O projeto não tem dependências externas.

```bash
# compilar
javac -encoding UTF-8 -d build/classes $(find src/main -name "*.java")

# executar (menu interativo)
java -cp build/classes br.mackenzie.minharefeicao.App

# demonstração automática do fluxo principal e dos fluxos alternativos
java -cp build/classes br.mackenzie.minharefeicao.App --demo

# gerar e rodar o JAR
jar cfe dist/minha-refeicao.jar br.mackenzie.minharefeicao.App -C build/classes .
java -jar dist/minha-refeicao.jar
```

No Windows (PowerShell), use `chcp 65001` antes e `java -Dstdout.encoding=UTF-8 ...` para a acentuação do console.

| Opção do menu | Operação |
|---|---|
| 1 | Assinar plano de refeições (passos 1 a 31) |
| 2 | Consultar assinaturas gravadas nos arquivos |
| 3 | Demonstração automática (fluxo principal + FA1, FA2 e FA3) |
| 0 | Sair |

A pasta de dados padrão é `dados/`, criada na primeira execução; use `--dados <pasta>` para escolher outra.

---

## 6. Evidências de execução

Trechos reais da execução do sistema (terminal), exercitando o fluxo principal e os três fluxos alternativos:

**FA1 — código inválido**

```text
Informe o código recebido: 000000
  (!) Código inválido. Tentativas restantes: 2
```

**FA2 — quantidade acima do limite do plano**

```text
Código do item (ENTER para concluir): P4
Quantidade: 9
  (!) Limite do plano excedido para prato principal: máximo de 5, já selecionado(s) 0. Ajuste sua seleção.
```

**FA3 — pagamento não autorizado e nova tentativa**

```text
Número do cartão: 5555444433330000
  (!) Pagamento não aprovado: Transação não autorizada pela operadora.
      A assinatura permanece Aguardando Pagamento. Informe outro cartão ou tente novamente.
Deseja informar outro cartão ou tentar novamente? (s/n): s
```

**Passo 31 — confirmação do fluxo principal**

```text
=== ASSINATURA CONFIRMADA! ===
Protocolo.............: MR-20261115-000001
Plano contratado......: Essencial (5 refeições)
Periodicidade.........: Semanal
Endereço de entrega...: Rua da Consolação, 930 - Prédio 31 - Consolação, São Paulo/SP - CEP 01302-907
Primeira entrega......: 18/11/2026
Status assinatura/pedido: Ativa / Aprovado
```

**Persistência entre execuções** — ao abrir a aplicação novamente, os dados vêm dos arquivos:

```text
Dados gravados em: /caminho/do/projeto/dados
Assinaturas já registradas: 1

=== Assinaturas gravadas ===
Código................: AS-20261115194500-001
Status assinatura.....: Ativa
Protocolo.............: MR-20261115-000001
Pagamento.............: 15/11/2026 19:45 | R$ 149,90 | **** **** **** 0000 | RECUSADO
Pagamento.............: 15/11/2026 19:45 | R$ 149,90 | **** **** **** 1111 | APROVADO
```

---

## 7. Testes automatizados

Executam sem bibliotecas externas:

```bash
java -cp build/classes br.mackenzie.minharefeicao.TesteRegrasNegocio   # 9 testes
java -cp build/classes br.mackenzie.minharefeicao.TestePersistencia    # 5 testes
```

| Suíte | Verifica |
|---|---|
| `TesteRegrasNegocio` | fluxo principal; FA1 (tentativas e bloqueio do código); FA2 (limite por categoria); filtro por preferências; FA3 e FA3.6; pré-condição da validação do celular; validação do CEP |
| `TestePersistencia` | criação dos arquivos; recarga da assinatura aprovada como objeto de domínio; recarga do assinante com preferências e endereço; FA3 persistido como *Aguardando Pagamento*; preservação de acentuação e do separador dentro dos campos |

---

## 8. Vídeo da entrega

🎥 **Link do vídeo:** <https://youtu.be/U07aJ_anCTo>

Roteiro sugerido (≈ 8 min):

| Tempo | Conteúdo | Quem apresenta |
|---|---|---|
| 0:00–1:00 | Caso de uso, atores e o que a Entrega 4 implementa | Gabriel |
| 1:00–3:00 | DS1 a DS3 ao lado do código: `TelaAssinatura` → `AssinarPlanoController` → `Assinante`, `CodigoConfirmacao`, `Cardapio` e `Pedido` | Gabriel |
| 3:00–4:30 | DS4 e DS5 ao lado de `Assinatura`, `Pagamento`, `OperadoraCartao` e `GeradorProtocolo` | Enzo |
| 4:30–5:30 | Diagrama de classes de projeto × pacotes do projeto; camada de persistência e os arquivos `.txt` | Enzo |
| 5:30–7:30 | Sistema rodando: fluxo principal completo e, em seguida, FA1, FA2 e FA3 | Gabriel e Enzo |
| 7:30–8:00 | Reabrir a aplicação e consultar as assinaturas gravadas (persistência) | Enzo |

---

## 9. Divisão do trabalho

| Integrante | Responsabilidades nesta entrega |
|---|---|
| Gabriel Valieri dos Santos | Objetos fronteira (`MenuPrincipal`, `TelaAssinatura`, `TelaConsultaAssinaturas`); entidades `Assinante`, `CodigoConfirmacao`, `Cardapio`, `ItemCardapio`, `Pedido` e `ItemPedido`; evidências de execução |
| Enzo Bueno Nichimura | Entidades `Assinatura`, `Pagamento`, `CartaoCredito` e `Endereco`; serviços (SMS, operadora e protocolo); camada de persistência (`ArquivoTexto` e repositórios); testes automatizados |
| Ambos | Controlador `AssinarPlanoController`, correspondência UML → Java, README, Wiki e vídeo |

---

⬅️ [Índice](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/Home) · [Diagramas de Sequência](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/N2%E2%80%90Entrega%E2%80%903%E2%80%90Diagramas%E2%80%90de%E2%80%90Sequencia) · [Diagrama de Classes de Projeto](https://github.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/wiki/N2%E2%80%90Entrega%E2%80%903%E2%80%90Diagrama%E2%80%90de%E2%80%90Classes%E2%80%90de%E2%80%90Projeto)

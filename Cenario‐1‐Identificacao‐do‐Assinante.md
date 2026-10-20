# Cenário 1 — Identificação do assinante

**Caso de uso:** Assinar Plano de Refeições · **Ator principal:** Assinante  
**Passos do cenário:** 1 a 4 · **Fluxo alternativo:** FA1 (código inválido e limite de tentativas)

---

## 1. Cenário

**Pré-condição:** o Assinante abriu o aplicativo e iniciou o processo de assinatura.

**Fluxo principal**

1. O Assinante informa o número de celular.
2. O sistema normaliza o número, localiza o assinante (ou registra um novo), gera um código de confirmação e o envia por SMS.
3. O Assinante informa o código recebido.
4. O sistema valida o código, marca o celular como verificado e libera a escolha do plano (segue no [[Cenário 2|Cenario‐2‐Plano‐e‐Preferencias]]).

**FA1 — código inválido**

- FA1.1 O sistema informa que o código está incorreto e quantas tentativas restam; o cenário retorna ao passo 3.
- FA1.5 Na terceira tentativa inválida o sistema encerra a validação e oferece o envio de um novo código. Aceito, um novo código é gerado e enviado, e o cenário retorna ao passo 3.

**Pós-condição:** `Assinante.celularVerificado = true`.

---

## 2. Protótipo

Telas deste cenário, na ordem: **Boas-vindas → Informar celular → Informar código recebido por SMS**.

🔗 [Abrir o protótipo navegável (Figma)](https://www.figma.com/make/oHlOanAmn6In1dbohiY7C5/Minha-Refei%C3%A7%C3%A3o---App-de-Marmitas?t=ONGFybpxDoXELOW5-20&fullscreen=1) · [Vídeo de apresentação da Entrega 1](https://youtu.be/PXIiA1WybWY)

---

## 3. Diagrama de Sequência

![DS1 – Identificar assinante](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/ds1-identificacao.png)

**Como o diagrama responde ao cenário**

- Cada ação do ator vira uma mensagem para a fronteira `:TelaAssinatura`, que a repassa como operação de sistema ao `:AssinarPlanoController`.
- O fragmento `loop` representa as até três tentativas; o `alt` separa código válido, código inválido (FA1) e esgotamento das tentativas (FA1.5); o `opt` cobre o assinante ainda não cadastrado.
- O retorno de erro é modelado como exceção (`TentativasEsgotadasException`), e não como valor de retorno comum.

---

## 4. Diagrama de Classes de Projeto

![DCP – Cenário 1](https://raw.githubusercontent.com/gvalieri07/servicoassinaturamarmitas-minharefeicao-GabrieleEnzo/main/docs/diagramas/dcp-cenario1.png)

**Classes de projeto novas identificadas neste cenário**

| Classe | Estereótipo | Responsabilidade |
|---|---|---|
| `AssinarPlanoController` | controlador | Receber os estímulos do ator e delegar; não contém regra de negócio |
| `ServicoSMS` / `ServicoSMSSimulado` | interface + implementação | Isolar o envio de SMS (ator/sistema externo) do restante do projeto |
| `RepositorioAssinantes` | collection | Guardar e recuperar assinantes, responsabilidade que não cabe ao domínio |
| `TentativasEsgotadasException` | exception | Sinalizar o fim do FA1 sem poluir o retorno dos métodos |

**Decisões de projeto**

- `CodigoConfirmacao` é o *Information Expert* da regra de tentativas: guarda `valor` e `tentativasInvalidas` e decide quando bloquear. O valor do código não tem *getter* público.
- `ServicoSMS` aplica *Indirection* e *Protected Variations*: trocar a implementação simulada por uma real não afeta nenhuma outra classe.
- A tela só conhece o controlador; o controlador só conhece abstrações.

---

## 5. Rastreabilidade

| Estímulo do ator | Mensagem no DS1 | Classe receptora | Método na classe de projeto |
|---|---|---|---|
| Informa o celular | `informarCelular(celular)` | `AssinarPlanoController` | `+informarCelular(String): void` |
| — | `normalizarCelular(celular)` | `Assinante` | `+normalizarCelular(String)$: String` |
| — | `buscarPorCelular(celular)` | `RepositorioAssinantes` | `+buscarPorCelular(String): Optional~Assinante~` |
| — | `gerar(random)` | `CodigoConfirmacao` | `+gerar(Random)$: CodigoConfirmacao` |
| — | `gerarMensagemSMS()` | `CodigoConfirmacao` | `+gerarMensagemSMS(): String` |
| — | `enviar(celular, mensagem)` | `ServicoSMS` | `+enviar(String, String): void` |
| Informa o código | `validarCodigo(codigo)` | `AssinarPlanoController` | `+validarCodigo(String): boolean` |
| — | `validar(informado)` | `CodigoConfirmacao` | `+validar(String): boolean` |
| — | `confirmarCelular()` | `Assinante` | `+confirmarCelular(): void` |
| — | `getTentativasRestantes()` | `CodigoConfirmacao` | `+getTentativasRestantes(): int` |
| Solicita novo código | `solicitarNovoCodigo()` | `AssinarPlanoController` | `+solicitarNovoCodigo(): void` |
| — | `salvar(a)` | `RepositorioAssinantes` | `+salvar(Assinante): void` |

---

## 6. Relacionamentos

| Relacionamento | Tipo | Justificativa |
|---|---|---|
| `TelaAssinatura → AssinarPlanoController` | associação 1 | A tela delega toda interação ao controlador |
| `AssinarPlanoController → Assinante` / `CodigoConfirmacao` | associação 0..1 (sessão) | Objetos da sessão em andamento |
| `AssinarPlanoController → ServicoSMS` | associação 1 | Dependência injetada pelo construtor |
| `ServicoSMSSimulado ⇢ ServicoSMS` | realização | Implementação da interface de serviço |
| `RepositorioAssinantes ◇ Assinante` | agregação 0..* | O repositório reúne assinantes que existem por si |
| `CodigoConfirmacao ⇢ TentativasEsgotadasException` | dependência | Lançada pelo método `validar` |

---

⬅️ [[Índice|Home]] · ➡️ [[Cenário 2 — Plano e preferências|Cenario‐2‐Plano‐e‐Preferencias]]
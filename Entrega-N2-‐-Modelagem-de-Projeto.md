# Entrega N2: Projeto Detalhado (Diagramas de Sequência e Classes de Projeto)

**Sistema:** Plataforma "Minha Refeição"  
**Cenário de Uso:** Assinar Plano de Refeições  
**Disciplina:** Projeto de Software (Ciência da Computação - Universidade Presbiteriana Mackenzie)  
**Professora:** Ana Claudia Rossi  
**Integrantes:**  
* Giovani de Oliveira Cestari — RA: 10738542  
* Guilherme Ruotolo da Costa — RA: 10736376  
* Julio Cesar Nunes Mechi — RA: 10737836

---

## 1. Alinhamento Metodológico e Escopo

Esta documentação apresenta o **Diagrama de Sequência** e o **Diagrama de Classes de Projeto** para o cenário de uso **"Assinar Plano de Refeições"**, contemplando o fluxo principal e os três fluxos alternativos do enunciado: código de confirmação inválido, quantidade de refeições superior à permitida pelo plano e pagamento não autorizado.

1. **Fronteira, controle e domínio:** `TelaAssinatura` recebe as interações do assinante; `CtrlAssinatura` coordena o caso de uso; as entidades executam as regras do domínio. `GatewaySMS` e `OperadoraCartao` representam as fronteiras de integração externa. Os diagramas também identificam as áreas de consulta, persistência e serviço quando utilizadas.
2. **Representação explícita de coleções (`<<Collection>>`):** são utilizadas três coleções: `CatalogoPlanos`, para consultar planos disponíveis; `CatalogoRefeicoes`, para filtrar e buscar refeições compatíveis; e `ColecaoItensPedido`, para armazenar os itens selecionados e totalizar suas quantidades. Nos diagramas de sequência, essas coleções têm representação empilhada.
3. **Criação de objetos e fragmentos de interação:** as mensagens `<<create>>` atingem o início das linhas de vida dos objetos criados durante o cenário. O fragmento `loop` representa repetição; `alt` apresenta caminhos alternativos; `opt` delimita um comportamento condicional; e `break` encerra o restante da interação quando sua condição é satisfeita. As chamadas usam setas contínuas e os retornos apresentados usam setas tracejadas. Objetos criados na Parte 1 continuam existindo nas partes seguintes.
4. **Tratamento dos fluxos alternativos:** no **FA1**, cada código SMS permite até três tentativas inválidas; após o bloqueio, o assinante pode solicitar novo código ou encerrar. No **FA2**, uma quantidade superior ao saldo é rejeitada antes da criação do item, permitindo ajustar a seleção. No **FA3**, o pagamento recusado permite nova tentativa ou desistência, mantendo a assinatura em `AGUARDANDO_PAGAMENTO` e o pedido em `EM_ELABORACAO`.
5. **Classes e relacionamentos de projeto:** `Refeicao` é uma superclasse abstrata com atributos protegidos, especializada em `PratoPrincipal`, `Acompanhamento` e `Sobremesa`. As preferências ficam associadas ao assinante. Os repositórios representam consulta e persistência. A composição é usada nas partes exclusivas dos agregados; referências compartilhadas, como plano e refeições, usam associação.
6. **Estados, valores e confirmação:** a assinatura inicia em `EM_MONTAGEM`, passa para `AGUARDANDO_PAGAMENTO` após o endereço e torna-se `ATIVA` após autorização. O pedido passa de `EM_ELABORACAO` para `APROVADO`. `Pagamento` possui o atributo `valor: Decimal`. A confirmação contém plano, refeições, periodicidade, endereço, previsão da primeira entrega e protocolo.

**Convenções do modelo:** cada unidade de refeição selecionada consome uma unidade do limite do plano. O valor total corresponde ao valor do plano contratado. A previsão de entrega é calculada por `PoliticaEntrega`, pois o enunciado não estabelece um prazo fixo. O endereço pode estar ausente durante a montagem, mas é obrigatório antes do pagamento e da ativação.

---

## 2. Diagrama de Sequência (Cenário: Assinar Plano de Refeições)

O cenário está organizado em **três partes contínuas, com mensagens numeradas de 1 a 166**. A numeração inclui chamadas e retornos e identifica as mensagens do diagrama. Ela é independente da numeração dos passos do enunciado. Uma mensagem dentro de um `loop` é numerada uma única vez no desenho, mesmo quando ocorre várias vezes na execução.

### 2.1. Parte 1 — Autenticação SMS, Seleção de Plano e Preferências (Mensagens 1 a 53)

O sistema envia o código por SMS e controla as tentativas de validação. Após três falhas, solicita novo envio ou permite encerrar. Somente após autenticar apresenta os planos, registra as preferências e cria a assinatura e o pedido inicial.

![sequencia_1_autenticacao_plano](https://github.com/user-attachments/assets/4a8dff26-2c9e-4bd6-b84b-7e8867a8f2ea)

### 2.2. Parte 2 — Seleção de Refeições, Resumo do Pedido e Endereço (Mensagens 54 a 120)

O sistema apresenta, nessa ordem, pratos principais, acompanhamentos e sobremesas compatíveis com as preferências. Antes de criar ou incluir cada item, verifica se a quantidade é positiva e se respeita o saldo do plano. Uma seleção vazia retorna à montagem. Depois apresenta a composição completa do pedido, solicita e valida o endereço, altera a assinatura para `AGUARDANDO_PAGAMENTO`, calcula o total e persiste os dados.

![sequencia_2_refeicoes_endereco](https://github.com/user-attachments/assets/72c34a2d-3efc-40b2-8ce7-2fdd7c757ada)

### 2.3. Parte 3 — Pagamento, Autorização e Confirmação (Mensagens 121 a 166)

O sistema valida os dados do cartão e solicita autorização à operadora. Em caso de recusa, registra o resultado e permite tentar novamente, inclusive com outro cartão, ou desistir sem ativação. Após aprovação, registra a autorização, aprova o pedido, calcula a previsão de entrega, ativa a assinatura, gera o protocolo e persiste os dados. A confirmação apresenta plano contratado, refeições selecionadas, periodicidade, endereço, previsão da primeira entrega e protocolo.

![sequencia_3_pagamento_confirmacao](https://github.com/user-attachments/assets/0d8b4ff7-0d81-4e44-9b10-bdbd6bc24336)

---

## 3. Diagrama de Classes de Projeto

O diagrama consolida as classes de fronteira, controle, domínio, coleção, serviço e persistência utilizadas na sequência. As três classes `<<Collection>>` são `CatalogoPlanos`, `CatalogoRefeicoes` e `ColecaoItensPedido`.

`Assinatura` está vinculada a um assinante e a um plano, possui um ou mais pedidos e registra suas tentativas de pagamento. `Pedido` possui sua coleção de itens, e cada `ItemPedido` referencia uma refeição. As preferências registradas do assinante são distintas da relação de compatibilidade das refeições.

Os contratos dos métodos distinguem o valor monetário, o resumo do pedido e a confirmação final: `calcularValorTotal(): Decimal`, `obterResumo(): ResumoPedido` e `obterConfirmacao(): ConfirmacaoAssinatura`. A operação `ativarAssinatura(previsao: Date): void` atualiza o estado, armazena a previsão e gera o protocolo, exigindo endereço definido, pagamento autorizado e pedido aprovado.

![classes_completo](https://github.com/user-attachments/assets/df96a8cb-dab6-4b90-bce8-0ba1e7f8614c)

---

## 4. Matriz de Rastreabilidade e Mapeamento

A tabela relaciona as chamadas dos diagramas de sequência aos métodos ou construtores das classes receptoras. Chamadas idênticas foram agrupadas na mesma linha, preservando todos os seus números. Retornos e mensagens de apresentação ao ator não representam métodos adicionais; por isso a matriz possui intervalos na numeração.

| Nº (Seq.) | Mensagem no Diagrama de Sequência | Classe Destino | Estereótipo | Método no Diagrama de Classes de Projeto |
| :---: | :--- | :--- | :---: | :--- |
| 1 | `informarCelular(celular)` | `TelaAssinatura` | `<<Fronteira>>` | `+ informarCelular(celular: String): void` |
| 2 | `solicitarCodigoSMS(celular)` | `CtrlAssinatura` | `<<Controller>>` | `+ solicitarCodigoSMS(celular: String): void` |
| 3 | `iniciarAutenticacao(celular)` | `CtrlAssinatura` | `<<Controller>>` | `-iniciarAutenticacao(celular: String): void` |
| 4 | `<<create>> CodigoConfirmacao(celular)` | `CodigoConfirmacao` | `<<Entidade>>` | `+ <<create>> CodigoConfirmacao(celular: String)` |
| 5 | `obterCodigoParaEnvio()` | `CodigoConfirmacao` | `<<Entidade>>` | `+ obterCodigoParaEnvio(): String` |
| 7 | `enviarCodigo(celular, codigoSMS)` | `GatewaySMS` | `<<Fronteira>>` | `+ enviarCodigo(celular: String, codigoSMS: String): void` |
| 9 | `exibirSolicitacaoCodigo()` | `TelaAssinatura` | `<<Fronteira>>` | `+ exibirSolicitacaoCodigo(): void` |
| 11 | `inserirCodigoSMS(codigoInformado)` | `TelaAssinatura` | `<<Fronteira>>` | `+ inserirCodigoSMS(codigoInformado: String): void` |
| 12 | `validarCodigoSMS(codigoInformado)` | `CtrlAssinatura` | `<<Controller>>` | `+ validarCodigoSMS(codigoInformado: String): Boolean` |
| 13 | `validar(codigoInformado)` | `CodigoConfirmacao` | `<<Entidade>>` | `+ validar(codigoInformado: String): Boolean` |
| 15 | `obterOuCriarPorCelular(celular)` | `RepositorioAssinantes` | `<<Repositorio>>` | `+ obterOuCriarPorCelular(celular: String): Assinante` |
| 17 | `autenticar()` | `Assinante` | `<<Entidade>>` | `+ autenticar(): void` |
| 19, 48 | `salvar(assinante)` | `RepositorioAssinantes` | `<<Repositorio>>` | `+ salvar(assinante: Assinante): void` |
| 21 | `obterTentativasRestantes()` | `CodigoConfirmacao` | `<<Entidade>>` | `+ obterTentativasRestantes(): Integer` |
| 23 | `exibirErroCodigo(restantes)` | `TelaAssinatura` | `<<Fronteira>>` | `+ exibirErroCodigo(restantes: Integer): void` |
| 26 | `solicitarReenvioOuEncerramento()` | `TelaAssinatura` | `<<Fronteira>>` | `+ solicitarReenvioOuEncerramento(): void` |
| 28 | `informarOpcaoReenvio(reenviar)` | `TelaAssinatura` | `<<Fronteira>>` | `+ informarOpcaoReenvio(reenviar: Boolean): void` |
| 29 | `definirReenvio(reenviar)` | `CtrlAssinatura` | `<<Controller>>` | `+ definirReenvio(reenviar: Boolean): void` |
| 31, 165 | `exibirEncerramentoSemAtivacao()` | `TelaAssinatura` | `<<Fronteira>>` | `+ exibirEncerramentoSemAtivacao(): void` |
| 33 | `listarDisponiveis()` | `CatalogoPlanos` | `<<Collection>>` | `+ listarDisponiveis(): List<Plano>` |
| 35 | `exibirPlanosDisponiveis(planosDisponiveis)` | `TelaAssinatura` | `<<Fronteira>>` | `+ exibirPlanosDisponiveis(planosDisponiveis: List<Plano>): void` |
| 37 | `selecionarPlano(idPlano)` | `TelaAssinatura` | `<<Fronteira>>` | `+ selecionarPlano(idPlano: String): void` |
| 38 | `selecionarPlano(idPlano)` | `CtrlAssinatura` | `<<Controller>>` | `+ selecionarPlano(idPlano: String): void` |
| 39 | `buscarDisponivel(idPlano)` | `CatalogoPlanos` | `<<Collection>>` | `+ buscarDisponivel(idPlano: String): Plano` |
| 41 | `solicitarPreferencias()` | `TelaAssinatura` | `<<Fronteira>>` | `+ solicitarPreferencias(): void` |
| 44 | `informarPreferencias(preferencias)` | `TelaAssinatura` | `<<Fronteira>>` | `+ informarPreferencias(preferencias: List<PreferenciaAlimentar>): void` |
| 45 | `registrarPreferencias(preferencias)` | `CtrlAssinatura` | `<<Controller>>` | `+ registrarPreferencias(preferencias: List<PreferenciaAlimentar>): void` |
| 46 | `vincularPreferencias(preferencias)` | `Assinante` | `<<Entidade>>` | `+ vincularPreferencias(preferencias: List<PreferenciaAlimentar>): void` |
| 50 | `<<create>> Assinatura(assinante, plano)` | `Assinatura` | `<<Entidade>>` | `+ <<create>> Assinatura(assinante: Assinante, plano: Plano)` |
| 51 | `<<create>> Pedido()` | `Pedido` | `<<Entidade>>` | `+ <<create>> Pedido()` |
| 52 | `<<create>> ColecaoItensPedido()` | `ColecaoItensPedido` | `<<Collection>>` | `+ <<create>> ColecaoItensPedido()` |
| 54 | `buscarCompativeis(categoria, preferencias)` | `Cardapio` | `<<Entidade>>` | `+ buscarCompativeis(categoria: CategoriaRefeicao, preferencias: List<PreferenciaAlimentar>): List<Refeicao>` |
| 55 | `filtrarPorCategoriaEPreferencias(categoria, preferencias)` | `CatalogoRefeicoes` | `<<Collection>>` | `+ filtrarPorCategoriaEPreferencias(categoria: CategoriaRefeicao, preferencias: List<PreferenciaAlimentar>): List<Refeicao>` |
| 56 | `verificarCompatibilidade(preferencias)` | `Refeicao` | `<<Entidade>>` | `+ verificarCompatibilidade(preferencias: List<PreferenciaAlimentar>): Boolean` |
| 60 | `exibirCategoria(categoria, refeicoes)` | `TelaAssinatura` | `<<Fronteira>>` | `+ exibirCategoria(categoria: CategoriaRefeicao, refeicoes: List<Refeicao>): void` |
| 62 | `adicionarRefeicao(idRefeicao, qtde)` | `TelaAssinatura` | `<<Fronteira>>` | `+ adicionarRefeicao(idRefeicao: String, qtde: Integer): void` |
| 63 | `adicionarRefeicao(idRefeicao, qtde)` | `CtrlAssinatura` | `<<Controller>>` | `+ adicionarRefeicao(idRefeicao: String, qtde: Integer): void` |
| 64 | `buscarCompativel(idRefeicao, categoria, preferencias)` | `CatalogoRefeicoes` | `<<Collection>>` | `+ buscarCompativel(idRefeicao: String, categoria: CategoriaRefeicao, preferencias: List<PreferenciaAlimentar>): Refeicao` |
| 66 | `podeAdicionar(qtde, limitePlano)` | `Pedido` | `<<Entidade>>` | `+ podeAdicionar(qtde: Integer, limitePlano: Integer): Boolean` |
| 67, 76, 82, 92 | `totalizarQuantidades()` | `ColecaoItensPedido` | `<<Collection>>` | `+ totalizarQuantidades(): Integer` |
| 70 | `adicionarItem(refeicao, qtde)` | `Pedido` | `<<Entidade>>` | `+ adicionarItem(refeicao: Refeicao, qtde: Integer): void` |
| 71 | `<<create>> ItemPedido(refeicao, qtde)` | `ItemPedido` | `<<Entidade>>` | `+ <<create>> ItemPedido(refeicao: Refeicao, qtde: Integer)` |
| 72 | `adicionar(item)` | `ColecaoItensPedido` | `<<Collection>>` | `+ adicionar(item: ItemPedido): void` |
| 75, 81 | `calcularSaldo(limitePlano)` | `Pedido` | `<<Entidade>>` | `+ calcularSaldo(limitePlano: Integer): Integer` |
| 79 | `atualizarSaldo(saldo)` | `TelaAssinatura` | `<<Fronteira>>` | `+ atualizarSaldo(saldo: Integer): void` |
| 85 | `exibirErroQuantidade(limitePlano, saldo)` | `TelaAssinatura` | `<<Fronteira>>` | `+ exibirErroQuantidade(limitePlano: Integer, saldo: Integer): void` |
| 88 | `confirmarCategoria()` | `TelaAssinatura` | `<<Fronteira>>` | `+ confirmarCategoria(): void` |
| 89 | `concluirCategoria()` | `CtrlAssinatura` | `<<Controller>>` | `+ concluirCategoria(): void` |
| 91 | `validarSelecao(limitePlano)` | `Pedido` | `<<Entidade>>` | `+ validarSelecao(limitePlano: Integer): Boolean` |
| 95 | `exibirSelecaoVazia()` | `TelaAssinatura` | `<<Fronteira>>` | `+ exibirSelecaoVazia(): void` |
| 97, 160 | `obterResumo()` | `Pedido` | `<<Entidade>>` | `+ obterResumo(): ResumoPedido` |
| 99 | `exibirComposicaoPedido(resumoPedido)` | `TelaAssinatura` | `<<Fronteira>>` | `+ exibirComposicaoPedido(resumoPedido: ResumoPedido): void` |
| 101 | `solicitarEndereco()` | `TelaAssinatura` | `<<Fronteira>>` | `+ solicitarEndereco(): void` |
| 103 | `informarEndereco(dadosEndereco)` | `TelaAssinatura` | `<<Fronteira>>` | `+ informarEndereco(dadosEndereco: DadosEndereco): void` |
| 104 | `definirEnderecoEntrega(dadosEndereco)` | `CtrlAssinatura` | `<<Controller>>` | `+ definirEnderecoEntrega(dadosEndereco: DadosEndereco): void` |
| 105 | `<<create>> Endereco(dadosEndereco)` | `Endereco` | `<<Entidade>>` | `+ <<create>> Endereco(dadosEndereco: DadosEndereco)` |
| 106 | `validar()` | `Endereco` | `<<Entidade>>` | `+ validar(): Boolean` |
| 108 | `vincularEndereco(endereco)` | `Assinatura` | `<<Entidade>>` | `+ vincularEndereco(endereco: Endereco): void` |
| 110 | `aguardarPagamento()` | `Assinatura` | `<<Entidade>>` | `+ aguardarPagamento(): void` |
| 112, 128 | `calcularValorTotal()` | `Assinatura` | `<<Entidade>>` | `+ calcularValorTotal(): Decimal` |
| 114, 145, 149 | `salvar(assinatura)` | `RepositorioAssinaturas` | `<<Repositorio>>` | `+ salvar(assinatura: Assinatura): void` |
| 116 | `exibirValorESolicitarPagamento(valorTotal)` | `TelaAssinatura` | `<<Fronteira>>` | `+ exibirValorESolicitarPagamento(valorTotal: Decimal): void` |
| 118 | `exibirErroEndereco()` | `TelaAssinatura` | `<<Fronteira>>` | `+ exibirErroEndereco(): void` |
| 121 | `informarCartao(numero, titular, validade)` | `TelaAssinatura` | `<<Fronteira>>` | `+ informarCartao(numero: String, titular: String, validade: String): void` |
| 122 | `processarPagamento(numero, titular, validade)` | `CtrlAssinatura` | `<<Controller>>` | `+ processarPagamento(numero: String, titular: String, validade: String): void` |
| 123 | `<<create>> CartaoCredito(numero, titular, validade)` | `CartaoCredito` | `<<Entidade>>` | `+ <<create>> CartaoCredito(numero: String, titular: String, validade: String)` |
| 124 | `validarDados()` | `CartaoCredito` | `<<Entidade>>` | `+ validarDados(): Boolean` |
| 126 | `exibirErroDadosCartao()` | `TelaAssinatura` | `<<Fronteira>>` | `+ exibirErroDadosCartao(): void` |
| 130 | `<<create>> Pagamento(valorTotal)` | `Pagamento` | `<<Entidade>>` | `+ <<create>> Pagamento(valorTotal: Decimal)` |
| 131 | `registrarTentativaPagamento(pagamento)` | `Assinatura` | `<<Entidade>>` | `+ registrarTentativaPagamento(pagamento: Pagamento): void` |
| 133 | `autorizarTransacao(pagamento, cartao)` | `OperadoraCartao` | `<<Fronteira>>` | `+ autorizarTransacao(pagamento: Pagamento, cartao: CartaoCredito): ResultadoAutorizacao` |
| 135 | `confirmarAutorizacao(resultado.idTransacao)` | `Pagamento` | `<<Entidade>>` | `+ confirmarAutorizacao(idTransacao: String): void` |
| 137 | `aprovarPedido()` | `Pedido` | `<<Entidade>>` | `+ aprovarPedido(): void` |
| 139 | `calcularPrevisao(plano, endereco, dataReferencia)` | `PoliticaEntrega` | `<<Servico>>` | `+ calcularPrevisao(plano: Plano, endereco: Endereco, dataReferencia: Date): Date` |
| 141 | `ativarAssinatura(previsao)` | `Assinatura` | `<<Entidade>>` | `+ ativarAssinatura(previsao: Date): void` |
| 142 | `gerarProtocolo()` | `Assinatura` | `<<Entidade>>` | `-gerarProtocolo(): String` |
| 147 | `registrarRecusa()` | `Pagamento` | `<<Entidade>>` | `+ registrarRecusa(): void` |
| 151 | `exibirPagamentoRecusado()` | `TelaAssinatura` | `<<Fronteira>>` | `+ exibirPagamentoRecusado(): void` |
| 154 | `solicitarNovaTentativaOuDesistencia()` | `TelaAssinatura` | `<<Fronteira>>` | `+ solicitarNovaTentativaOuDesistencia(): void` |
| 156 | `informarOpcaoPagamento(tentarNovamente)` | `TelaAssinatura` | `<<Fronteira>>` | `+ informarOpcaoPagamento(tentarNovamente: Boolean): void` |
| 157 | `definirNovaTentativa(tentarNovamente)` | `CtrlAssinatura` | `<<Controller>>` | `+ definirNovaTentativa(tentarNovamente: Boolean): void` |
| 159 | `obterConfirmacao()` | `Assinatura` | `<<Entidade>>` | `+ obterConfirmacao(): ConfirmacaoAssinatura` |
| 163 | `exibirConfirmacao(confirmacao)` | `TelaAssinatura` | `<<Fronteira>>` | `+ exibirConfirmacao(confirmacao: ConfirmacaoAssinatura): void` |

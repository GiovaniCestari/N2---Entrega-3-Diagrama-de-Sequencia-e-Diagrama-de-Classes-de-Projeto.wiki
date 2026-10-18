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

## 1. Introdução e Evolução Arquitetural (Feedback N1 → N2)

Esta documentação apresenta a modelagem dinâmica (**Diagrama de Sequência**) e a modelagem estrutural detalhada (**Diagrama de Classes de Projeto**) para o cenário de uso **"Assinar Plano de Refeições"**. 

Para garantir total rigor técnico com o padrão UML e atender integralmente aos apontamentos realizados na avaliação da N1 e aos conceitos ministrados em aula, o modelo recebeu os seguintes refinamentos:
1. **Generalização e Especialização (Herança e Polimorfismo):** Em substituição ao uso simples de enumeradores para as categorias do cardápio, aplicou-se o relacionamento de herança (`<|--`) com a superclasse abstrata `Refeicao` (com visibilidade protegida `#` nos atributos herdados) e suas subclasses especializadas `PratoPrincipal`, `Acompanhamento` e `Sobremesa`, incluindo sobrescrita do método polimórfico `+obterDescricaoCategoria()`.
2. **Inclusão da Classe `CodigoConfirmacao` e Atributo `valor` em `Pagamento`:** O processo de validação do celular via SMS passa a ser formalmente representado pela classe `CodigoConfirmacao` (composição com `Assinante`), e a classe `Pagamento` explicita o atributo `-valor: Double` além de sua associação com `CartaoCredito` e `OperadoraCartaoService`.
3. **Refinamento de Multiplicidades, Composição e Agregação:** Ajustaram-se as cardinalidades para `Assinatura` (`*`) → `Endereco` (`1`), indicando que um endereço pode receber múltiplas assinaturas, e `Assinatura` (`1`) *→ `Pedido` (`1..*`). Aplicou-se **Composição** (`*-->`) em `Assinatura`–`Pedido`, `Pedido`–`ItemPedido` e `Assinante`–`CodigoConfirmacao`, além de **Agregação** (`o-->`) em `Cardapio`–`Refeicao`.

---

## 2. Diagrama de Sequência (Cenário: Assinar Plano de Refeições)

O diagrama de sequência abaixo detalha cronologicamente os estímulos gerados pelo ator `Assinante`, a recepção pela classe de fronteira (`TelaAssinaturaUI`), a coordenação realizada pelo controlador (`AssinaturaController`) e a distribuição de mensagens entre todos os objetos de domínio e serviços externos.

> **[<img width="1990" height="1917" alt="image" src="https://github.com/user-attachments/assets/e1ff8ebc-bc92-46f6-a996-e73b1f643d4d" />]**

### Detalhamento dos Estímulos e Troca de Mensagens por Etapa:
1. **Autenticação (Passos 1 a 12):** O ator informa o celular e solicita o SMS. A fronteira aciona `solicitarCodigoSMS(celular)` no controlador, que instancia `c: CodigoConfirmacao` (`criarCodigo`). Em seguida, o ator envia o código de 6 dígitos; o controlador invoca `validar(codigoInformado)` em `CodigoConfirmacao` e `autenticar()` em `a: Assinante`.
2. **Seleção de Plano e Preferências (Passos 13 a 21):** Ao escolher o plano e as restrições alimentares, o controlador executa `iniciarAssinatura()`, delegando a `Assinante` o método `vincularPreferencias()`, instanciando `as: Assinatura` (que compõe o `pe: Pedido` inicial em elaboração) e consultando `ca: Cardapio` através de `buscarRefeicoesCompativeis()`.
3. **Montagem do Cardápio Dinâmico (Passos 22 a 29):** Dentro de um fragmento de repetição (`loop`), cada seleção de prato dispara `adicionarItemAoPedido()`. O controlador delega ao objeto `pe: Pedido` (`adicionarItem()`), que instancia `ip: ItemPedido`, calcula o subtotal de porções e executa `validarLimiteRefeicoes(limitePlano)`.
4. **Checkout e Endereço (Passos 30 a 37):** O ator preenche os dados de entrega. O controlador instancia `en: Endereco`, executa `validarCEP()`, associa o endereço à assinatura (`vincularEndereco()`) e invoca `calcularValorTotal()`.
5. **Pagamento, Autorização e Persistência (Passos 38 a 54):** O ator confirma os dados do cartão. O controlador instancia `cc: CartaoCredito` (`validarDadosCartao()`) e `pg: Pagamento` (`criar(valorTotal, cartaoValido)`), acionando o serviço `OperadoraCartaoService` via `autorizarTransacao(pagamento)`. Com o retorno positivo, confirma a autorização no pagamento (`confirmarAutorizacao()`), aprova o pedido (`aprovarPedido()`), ativa a assinatura (`ativarAssinatura()` e `gerarProtocoloEPrevisaoEntrega()`) e persiste o agregado em `AssinaturaRepository` (`salvar(assinatura)`).

<details>
<summary><b>Clique para expandir o código-fonte PlantUML do Diagrama de Sequência</b></summary>

```plantuml
@startuml
autonumber
skinparam BoxPadding 10
skinparam ParticipantPadding 10
skinparam monochrome true
skinparam sequenceMessageAlign center

actor "Assinante" as Ator
boundary "Boundary: TelaAssinaturaUI" as UI
control "Control: AssinaturaController" as Controller
entity "c: CodigoConfirmacao" as Codigo
entity "a: Assinante" as AssinanteObj
entity "ca: Cardapio" as CardapioObj
entity "as: Assinatura" as AssinaturaObj
entity "pe: Pedido" as PedidoObj
entity "ip: ItemPedido" as ItemObj
entity "en: Endereco" as EnderecoObj
entity "pg: Pagamento" as PagamentoObj
entity "cc: CartaoCredito" as CartaoObj
control "Service: OperadoraCartaoService" as Operadora
database "Repository: AssinaturaRepository" as Repo

== Passo 1: Autenticação por Celular e Código SMS ==
Ator -> UI: informarCelular(celular)
UI -> Controller: solicitarCodigoSMS(celular)
Controller -> Codigo **: criarCodigo(celular)
activate Codigo
Codigo --> Controller: codigoGerado
deactivate Codigo
Controller --> UI: confirmarEnvioSMS()

Ator -> UI: inserirCodigoSMS(codigoInformado)
UI -> Controller: validarCodigoSMS(celular, codigoInformado)
Controller -> Codigo: validar(codigoInformado)
activate Codigo
Codigo --> Controller: true (validado)
deactivate Codigo
Controller -> AssinanteObj: autenticar()
activate AssinanteObj
AssinanteObj --> Controller: true
deactivate AssinanteObj
Controller --> UI: exibirPlanosDisponiveis()

== Passo 2 e 3: Seleção de Plano e Preferências Alimentares ==
Ator -> UI: escolherPlanoEPreferencias(idPlano, listaPreferencias)
UI -> Controller: iniciarAssinatura(idAssinante, idPlano, listaPreferencias)
Controller -> AssinanteObj: vincularPreferencias(listaPreferencias)
activate AssinanteObj
AssinanteObj --> Controller: ok
deactivate AssinanteObj
Controller -> AssinaturaObj **: criar(assinante, plano)
activate AssinaturaObj
AssinaturaObj -> PedidoObj **: criarPedidoInicial()
AssinaturaObj --> Controller: assinaturaEmElaboracao
deactivate AssinaturaObj
Controller -> CardapioObj: buscarRefeicoesCompativeis(listaPreferencias)
activate CardapioObj
CardapioObj --> Controller: catalogoFiltrado
deactivate CardapioObj
Controller --> UI: exibirCardapioPersonalizado(catalogoFiltrado, limitePlano)

== Passo 4: Montagem do Cardápio (Prato Principal, Acompanhamento, Sobremesa) ==
loop Enquanto totalSelecionado < limiteRefeicoesPlano
    Ator -> UI: selecionarRefeicao(idRefeicao, quantidade)
    UI -> Controller: adicionarItemAoPedido(idRefeicao, quantidade)
    Controller -> PedidoObj: adicionarItem(refeicao, quantidade)
    activate PedidoObj
    PedidoObj -> ItemObj **: criar(refeicao, quantidade)
    activate ItemObj
    ItemObj -> ItemObj: calcularSubtotalPorcoes()
    ItemObj --> PedidoObj: itemCriado
    deactivate ItemObj
    PedidoObj -> PedidoObj: validarLimiteRefeicoes(limitePlano)
    PedidoObj --> Controller: saldoRestanteAtualizado
    deactivate PedidoObj
    Controller --> UI: atualizarBarraProgresso(saldoRestanteAtualizado)
end

== Passo 5: Resumo do Pedido e Endereço de Entrega ==
Ator -> UI: informarEnderecoEntrega(logradouro, numero, complemento, bairro, cidade, uf, cep)
UI -> Controller: definirEnderecoEntrega(dadosEndereco)
Controller -> EnderecoObj **: criar(dadosEndereco)
activate EnderecoObj
EnderecoObj -> EnderecoObj: validarCEP()
EnderecoObj --> Controller: enderecoValido
deactivate EnderecoObj
Controller -> AssinaturaObj: vincularEndereco(enderecoValido)
activate AssinaturaObj
AssinaturaObj -> AssinaturaObj: calcularValorTotal()
AssinaturaObj --> Controller: resumoAssinatura
deactivate AssinaturaObj
Controller --> UI: exibirResumoParaPagamento(resumoAssinatura)

== Passo 6 e 7: Pagamento, Autorização Externa e Confirmação ==
Ator -> UI: confirmarPagamento(numeroCartao, nomeTitular, validade)
UI -> Controller: processarPagamentoAssinatura(numeroCartao, nomeTitular, validade)
Controller -> CartaoObj **: criar(numeroCartao, nomeTitular, validade)
activate CartaoObj
CartaoObj -> CartaoObj: validarDadosCartao()
CartaoObj --> Controller: cartaoValido
deactivate CartaoObj

Controller -> PagamentoObj **: criar(valorTotal, cartaoValido)
activate PagamentoObj
Controller -> Operadora: autorizarTransacao(pagamento)
activate Operadora
Operadora --> Controller: true (Autorizado)
deactivate Operadora

Controller -> PagamentoObj: confirmarAutorizacao()
PagamentoObj --> Controller: statusAutorizado
deactivate PagamentoObj

Controller -> PedidoObj: aprovarPedido()
activate PedidoObj
PedidoObj --> Controller: statusAprovado
deactivate PedidoObj

Controller -> AssinaturaObj: ativarAssinatura()
activate AssinaturaObj
AssinaturaObj -> AssinaturaObj: gerarProtocoloEPrevisaoEntrega()
AssinaturaObj --> Controller: protocoloGerado
deactivate AssinaturaObj

Controller -> Repo: salvar(assinatura)
activate Repo
Repo --> Controller: confirmacaoPersistencia
deactivate Repo

Controller --> UI: retornarConfirmacaoSucesso(protocoloGerado, previsaoPrimeiraEntrega)
UI --> Ator: exibirTelaSucesso(protocoloGerado, previsaoPrimeiraEntrega)

@enduml
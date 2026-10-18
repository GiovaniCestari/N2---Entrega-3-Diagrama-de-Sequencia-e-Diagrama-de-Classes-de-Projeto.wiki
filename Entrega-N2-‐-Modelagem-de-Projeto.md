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

## 1. Alinhamento Metodológico (Material de Apoio da Aula + Correções da N1)

Esta documentação apresenta o **Diagrama de Sequência** e o **Diagrama de Classes de Projeto** para o cenário de uso **"Assinar Plano de Refeições"**, seguindo rigorosamente a notação de Bezerra (2015) e Fowler (2005) apresentada no material de apoio da disciplina:

1. **Padrão Arquitetural Fronteira–Controller–Entidade (Áreas Sombreadas):** Conforme o material de apoio (*Modelo de Interação - Diagrama de Sequência*), os participantes foram organizados nas três áreas sombreadas (`Fronteira`, `Controller` e `Entidade`), utilizando os estereótipos `<<Fronteira>>` (`viewAssinatura : TelaAssinatura` e `opCartao : OperadoraCartao`), `<<Controller>>` (`ctrlAssinatura : CtrlAssinatura`), `<<Entidade>>` e `<<Collection>>`.
2. **Representação Explícita de Coleções (`<<Collection>>`):** De acordo com a seção *"Representação de Coleção de Objetos"* do material de apoio, foram modelados os multiobjetos `<<Collection>> : Refeicao` (`CatalogoRefeicoes`) e `<<Collection>> : ItemPedido` (`ColecaoItensPedido`) para representar a filtragem de pratos no cardápio e a inserção iterativa de itens no pedido.
3. **Instanciação Dinâmica (`<<create>>`), Condições de Guarda e Fragmentos UML 2.0:** Os objetos criados durante o cenário (`CodigoConfirmacao`, `Assinatura`, `Pedido`, `ItemPedido`, `Endereco`, `CartaoCredito`, `Pagamento`) nascem no ponto exato da interação através da mensagem tracejada `<<create>>` apontando para a cabeça da linha de vida. Empregaram-se os operadores `opt [validado == true]`, `loop [totalSelecionado < limiteRefeicoesPlano]` e `alt [autorizado == true / false]`, bem como a sintaxe formal de retorno (`v := metodo()`).
4. **Atendimento Integral ao Feedback da N1:**
   * **Generalização/Especialização (Herança):** `Refeicao` foi modelada como superclasse abstrata (atributos `#` protegidos) especializada nas subclasses `PratoPrincipal`, `Acompanhamento` e `Sobremesa`.
   * **Novas Classes e Atributos do Domínio:** Inclusão formal da classe `CodigoConfirmacao` (com atributos de controlo do SMS) e do atributo `-valor: Double` na classe `Pagamento`.
   * **Multiplicidades e Composição/Agregação:** Ajuste de `Assinatura` (`*`) → `Endereco` (`1`) e `Assinatura` (`1`) *→ `Pedido` (`1..*`), aplicando **Composição** (`*-->`) em `Pedido`–`ColecaoItensPedido`–`ItemPedido` e **Agregação** (`o-->`) em `Cardapio`–`CatalogoRefeicoes`–`Refeicao`.




---

## 2. Diagrama de Sequência (Cenário: Assinar Plano de Refeições)

Para garantir máxima nitidez visual na Wiki sem perda de resolução, o quadro de interação (`sd`) foi estruturado em 3 blocos sequenciais contínuos (Passos 1 a 58).

### 2.1. Parte 1 — Autenticação SMS, Seleção de Plano, Preferências e Filtro na Coleção (Passos 1 a 24)

![img1plantum](https://github.com/user-attachments/assets/afd9104c-b9fa-41c5-a780-e6273df0ec01)

### 2.2. Parte 2 — Montagem do Cardápio (`loop` + `<<Collection>>`) e Endereço de Entrega (Passos 25 a 42)

![plantumimg2](https://github.com/user-attachments/assets/f397627d-73db-4acb-8b54-6a57f9641e9f)

### 2.3. Parte 3 — Pagamento, Autorização na Operadora (`alt`) e Confirmação (Passos 43 a 58)


![plantumimg2](https://github.com/user-attachments/assets/f397627d-73db-4acb-8b54-6a57f9641e9f)



---

## 3. Diagrama de Classes de Projeto

O Diagrama de Classes de Projeto consolida as classes de domínio refinadas, as novas classes de projeto identificadas a partir do Diagrama de Sequência (`TelaAssinatura <<Fronteira>>`, `OperadoraCartao <<Fronteira>>`, `CtrlAssinatura <<Controller>>`, `CatalogoRefeicoes <<Collection>>`, `ColecaoItensPedido <<Collection>>`), a hierarquia de herança de `Refeicao` e o mapeamento exato de todos os métodos das mensagens.

<img width="1666" height="1049" alt="img3plantum" src="https://github.com/user-attachments/assets/04a91859-c49d-4574-930c-902c7822818f" />


---

## 4. Matriz de Rastreabilidade e Mapeamento (Critérios de Avaliação da N2)

A tabela abaixo demonstra a rastreabilidade 1:1 entre os estímulos/mensagens do Diagrama de Sequência e os métodos declarados no Diagrama de Classes de Projeto:

| Nº (Seq.) | Mensagem no Diagrama de Sequência | Objeto / Classe Destino | Estereótipo | Método Mapeado no Diagrama de Classes de Projeto |
| :---: | :--- | :--- | :---: | :--- |
| 1, 8, 14, 25, 36, 43 | Estímulos do Ator (`informarCelular`, `inserirCodigoSMS`, `escolherPlanoEPreferencias`, `addRefeicao`, `informarEndereco`, `confirmarPagamento`) | `viewAssinatura : TelaAssinatura` | `<<Fronteira>>` | `+ informarCelular(...)`, `+ inserirCodigoSMS(...)`, `+ escolherPlanoEPreferencias(...)`, `+ addRefeicao(...)`, `+ informarEndereco(...)`, `+ confirmarPagamento(...)` |
| 2 | `solicitarCodigoSMS(celular)` | `ctrlAssinatura : CtrlAssinatura` | `<<Controller>>` | `+ solicitarCodigoSMS(celular: String): void` |
| 3 | `buscarPorCelular(celular)` | `a : Assinante` | `<<Entidade>>` | `+ buscarPorCelular(celular: String): Assinante` |
| 5 | `<<create>> criarCodigo(celular)` | `c : CodigoConfirmacao` | `<<Entidade>>` | `+ criarCodigo(celular: String): CodigoConfirmacao` |
| 9 | `ok := validarCodigoSMS(celular, codigoInformado)` | `ctrlAssinatura : CtrlAssinatura` | `<<Controller>>` | `+ validarCodigoSMS(celular: String, codigoInformado: String): Boolean` |
| 10 | `validado := validar(codigoInformado)` | `c : CodigoConfirmacao` | `<<Entidade>>` | `+ validar(codigoInformado: String): Boolean` |
| 12 | `autenticar()` | `a : Assinante` | `<<Entidade>>` | `+ autenticar(): Boolean` |
| 15 | `iniciarAssinatura(idPlano, listaPref)` | `ctrlAssinatura : CtrlAssinatura` | `<<Controller>>` | `+ iniciarAssinatura(idPlano: String, listaPref: List<PreferenciaAlimentar>): void` |
| 16 | `vincularPreferencias(listaPref)` | `a : Assinante` | `<<Entidade>>` | `+ vincularPreferencias(listaPref: List<PreferenciaAlimentar>): void` |
| 17 | `pl := buscarPlano(idPlano)` | `pl : Plano` | `<<Entidade>>` | `+ buscarPlano(idPlano: String): Plano` |
| 19 | `<<create>> criar(a, pl)` | `as : Assinatura` | `<<Entidade>>` | `+ criar(a: Assinante, pl: Plano): Assinatura` |
| 20 | `<<create>> criarPedidoInicial()` | `pe : Pedido` | `<<Entidade>>` | `+ criarPedidoInicial(): Pedido` |
| 21 | `catalogo := buscarCompativeis(listaPref)` | `ca : Cardapio` | `<<Entidade>>` | `+ buscarCompativeis(listaPref: List<PreferenciaAlimentar>): List<Refeicao>` |
| 22 | `filtrarPorPreferencias(listaPref)` | `: Refeicao (CatalogoRefeicoes)` | `<<Collection>>` | `+ filtrarPorPreferencias(listaPref: List<PreferenciaAlimentar>): List<Refeicao>` |
| 23 | `compativel := verificarCompatibilidade(listaPref)` | `r : Refeicao` | `<<Entidade>>` | `+ verificarCompatibilidade(listaPref: List<PreferenciaAlimentar>): Boolean` |
| 26 | `addRefeicao(idRefeicao, qtde)` | `ctrlAssinatura : CtrlAssinatura` | `<<Controller>>` | `+ addRefeicao(idRefeicao: String, qtde: Integer): void` |
| 27 | `r := buscarRefeicao(idRefeicao)` | `: Refeicao (CatalogoRefeicoes)` | `<<Collection>>` | `+ buscarRefeicao(idRefeicao: String): Refeicao` |
| 29 | `saldo := adicionarItem(r, qtde)` | `pe : Pedido` | `<<Entidade>>` | `+ adicionarItem(r: Refeicao, qtde: Integer): Integer` |
| 30 | `<<create>> criar(r, qtde)` | `ip : ItemPedido` | `<<Entidade>>` | `+ criar(r: Refeicao, qtde: Integer): ItemPedido` |
| 31 | `calcularSubtotalPorcoes()` | `ip : ItemPedido` | `<<Entidade>>` | `+ calcularSubtotalPorcoes(): Integer` |
| 33 | `add(ip)` | `: ItemPedido (ColecaoItensPedido)` | `<<Collection>>` | `+ add(ip: ItemPedido): Boolean` |
| 34 | `validarLimiteRefeicoes(limitePlano)` | `pe : Pedido` | `<<Entidade>>` | `+ validarLimiteRefeicoes(limitePlano: Integer): Integer` |
| 37 | `definirEnderecoEntrega(dadosEndereco)` | `ctrlAssinatura : CtrlAssinatura` | `<<Controller>>` | `+ definirEnderecoEntrega(dadosEndereco: Map): void` |
| 38 | `<<create>> criar(dadosEndereco)` | `en : Endereco` | `<<Entidade>>` | `+ criar(dadosEndereco: Map): Endereco` |
| 39 | `cepValido := validarCEP()` | `en : Endereco` | `<<Entidade>>` | `+ validarCEP(): Boolean` |
| 40 | `vincularEndereco(en)` | `as : Assinatura` | `<<Entidade>>` | `+ vincularEndereco(en: Endereco): void` |
| 41 | `valorTotal := calcularValorTotal()` | `as : Assinatura` | `<<Entidade>>` | `+ calcularValorTotal(): Double` |
| 44 | `processarPagamento(numero, titular, validade)` | `ctrlAssinatura : CtrlAssinatura` | `<<Controller>>` | `+ processarPagamento(numero: String, titular: String, validade: String): void` |
| 45 | `<<create>> criar(numero, titular, validade)` | `cc : CartaoCredito` | `<<Entidade>>` | `+ criar(numero: String, titular: String, validade: String): CartaoCredito` |
| 46 | `validarDadosCartao()` | `cc : CartaoCredito` | `<<Entidade>>` | `+ validarDadosCartao(): Boolean` |
| 48 | `<<create>> criar(valorTotal, cc)` | `pg : Pagamento` | `<<Entidade>>` | `+ criar(valorTotal: Double, cc: CartaoCredito): Pagamento` |
| 50 | `autorizado := autorizarTransacao(pg)` | `opCartao : OperadoraCartao` | `<<Fronteira>>` | `+ autorizarTransacao(pg: Pagamento): Boolean` |
| 52 | `confirmarAutorizacao()` / `registarRecusa()` | `pg : Pagamento` | `<<Entidade>>` | `+ confirmarAutorizacao(): void` / `+ registarRecusa(): void` |
| 53 | `aprovarPedido()` | `pe : Pedido` | `<<Entidade>>` | `+ aprovarPedido(): void` |
| 54 | `protocolo := ativarAssinatura()` | `as : Assinatura` | `<<Entidade>>` | `+ ativarAssinatura(): String` |
| 55 | `gerarProtocoloEPrevisaoEntrega()` | `as : Assinatura` | `<<Entidade>>` | `+ gerarProtocoloEPrevisaoEntrega(): void` |
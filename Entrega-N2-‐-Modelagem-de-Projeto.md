# Entrega N2: Projeto Detalhado (Diagramas de Sequência e Classes de Projeto)

**Sistema:** Plataforma "Minha Refeição"  
**Cenário de Uso:** Assinar Plano de Refeições  
**Disciplina:** Projeto de Software (Ciência da Computação - Universidade Presbiteriana Mackenzie)  
**Integrantes:** Giovani de Oliveira Cestari Ra: 10738542. / Guilherme Ruotolo da Costa Ra: 10736376. / Julio Cesar Nunes Mechi Ra: 10737836.
---

## 1. Introdução e Escopo da N2
Esta documentação cobre os artefatos de modelagem dinâmica e de projeto detalhado para o cenário de uso **"Assinar Plano de Refeições"**. Evoluindo a visão conceitual de domínio da N1, a N2 apresenta o comportamento dinâmico do sistema através do **Diagrama de Sequência** e a arquitetura estrutural refinada no **Diagrama de Classes de Projeto**, contemplando controladores, serviços, classes de domínio e o mapeamento rigoroso de métodos e mensagens.

---

## 2. Diagrama de Sequência (Cenário: Assinar Plano de Refeições)

O diagrama abaixo modela a interação síncrona e assíncrona entre o Ator (`Assinante`), as interfaces de tela (`Screens`), as classes de controle (`Controller`) e os serviços de backend (`Service` / `Database`), respondendo cronologicamente aos estímulos gerados durante o fluxo completo da assinatura.

### Código PlantUML do Diagrama de Sequência


```plantuml
@startuml
autonumber
skinparam BoxPadding 10
skinparam ParticipantPadding 10

actor Assinante as Ator
participant "ScreenAuth" as UIAuth
participant "ScreenPlans" as UIPlans
participant "ScreenPreferences" as UIPreferences
participant "ScreenMenu" as UIMenu
participant "ScreenCheckout" as UICheckout
participant "ScreenPayment" as UIPayment
participant "AssinaturaController" as Controller
participant "AssinaturaService" as Service
database "Database" as DB

== Passo 1: Autenticação ==
Ator -> UIAuth: Informa celular e clica "Enviar SMS"
UIAuth -> Controller: solicitarCodigoSMS(celular)
Controller --> UIAuth: SMS enviado (Simulação)
Ator -> UIAuth: Insere código de 6 dígitos e clica "Validar"
UIAuth -> Controller: validarCodigo(celular, codigo)
Controller --> UIAuth: Autenticação Aprovada

== Passo 2 & 3: Planos e Preferências ==
Ator -> UIPlans: Seleciona Plano (ex: Mensal - 20 refeições)
UIPlans -> Controller: selecionarPlano(idPlano)
Ator -> UIPreferences: Seleciona Preferência (ex: Vegetariana)
UIPreferences -> Controller: salvarPreferencia(tipoPreferencia)

== Passo 4: Cardápio Dinâmico ==
Ator -> UIMenu: Navega nas abas e adiciona pratos (Respeitando limite)
UIMenu -> Controller: adicionarItemPedido(refeicaoId, quantidade)
Controller --> UIMenu: Atualiza barra de progresso (remaining)

== Passo 5 & 6: Checkout e Pagamento ==
Ator -> UICheckout: Preenche Endereço e avança
UICheckout -> Controller: salvarEndereco(dadosEndereco)
Ator -> UIPayment: Insere dados do Cartão e clica "Confirmar Assinatura"
UIPayment -> Controller: processarPagamento(dadosCartao, valorTotal)
Controller -> Service: autorizarTransacao(pagamento)
Service --> Controller: Transação Autorizada (Status: ATIVA)
Controller -> DB: persistirAssinatura(assinatura, itens, pagamento)
DB --> Controller: Protocolo Gerado (ex: MR-49066141)

== Passo 7: Confirmação de Sucesso ==
Controller --> UIPayment: Retorna dados de sucesso e protocolo
UIPayment --> Ator: Exibe tela de confirmação, protocolo e previsão (D+3)

@enduml
```
## 3. Diagrama de Classes de Projeto
Evoluindo a modelagem estrutural anterior, o Diagrama de Classes de Projeto introduz as novas classes estruturais exigidas para a arquitetura em camadas (Controladores e Serviços), exibe a tipagem forte via Enums, aplica corretamente a Composição estrutural (*-->) entre Assinatura e Item do Pedido, e consolida os métodos mapeados diretamente a partir das mensagens do Diagrama de Sequência.

Código PlantUML do Diagrama de Classes de Projeto
```@startuml
skinparam classAttributeIconSize 0
skinparam monochrome true
hide circle

' --- ENUMS ---
enum PreferenciaAlimentar {
  TRADICIONAL
  VEGETARIANA
  SEM_LACTOSE
  LOW_CARB
}

enum CategoriaRefeicao {
  PRATO_PRINCIPAL
  ACOMPANHAMENTO
  SOBREMESA
}

enum Periodicidade {
  SEMANAL
  MENSAL
}

' --- CONTROLADORES E SERVIÇOS (Novas classes de projeto) ---
class AssinaturaController {
  + solicitarCodigoSMS(celular: String): Boolean
  + validarCodigo(celular: String, codigo: String): Boolean
  + selecionarPlano(idPlano: String): void
  + adicionarItemPedido(refeicaoId: String, quantidade: Integer): void
  + processarPagamento(dadosCartao: Map, valorTotal: Double): String
}

class AssinaturaService {
  + autorizarTransacao(pagamento: Pagamento): Boolean
  + gerarProtocolo(): String
}

' --- CLASSES DE DOMÍNIO COM MÉTODOS MAPEADOS ---
class Assinante {
  - id: Long
  - celular: String
  - ativo: Boolean
  + autenticar(): Boolean
}

class Endereco {
  - logradouro: String
  - numero: String
  - complemento: String
  - bairro: String
  - cidade: String
  - uf: String
  - cep: String
  + validarCEP(): Boolean
}

class Plano {
  - id: String
  - tipo: Periodicidade
  - quantidadeRefeicoes: Integer
  - diasDuracao: String
  - valor: Double
  - destaque: Boolean
  + calcularDesconto(): Double
}

class Refeicao {
  - id: String
  - nome: String
  - calorias: Integer
  - tagNutricional: String
  - imagemUrl: String
  - categoria: CategoriaRefeicao
  + verificarCompatibilidade(pref: PreferenciaAlimentar): Boolean
}

class Assinatura {
  - protocolo: String
  - dataCriacao: Date
  - dataPrevisaoEntrega: Date
  - status: String
  - valorTotal: Double
  + calcularValorTotal(): Double
  + ativarAssinatura(): void
}

class ItemPedido {
  - quantidade: Integer
  + atualizarQuantidade(qtd: Integer): void
}

class Pagamento {
  - nomeCartao: String
  - numeroCartaoMascara: String
  - validade: String
  - dataHoraTransacao: Date
  - status: String
  + executarPagamento(): Boolean
}

' --- RELACIONAMENTOS DE PROJETO ---
AssinaturaController --> AssinaturaService : utiliza
AssinaturaController ..> Assinatura : gerencia

Assinante "1" --> "1..*" Endereco : possui >
Assinante "1" --> "0..*" Assinatura : realiza >
Assinante "1" --> "1..*" PreferenciaAlimentar : possui >

Assinatura "*" --> "1" Plano : regida por >
Assinatura "1" --> "1" Endereco : entrega em >
Assinatura "1" *--> "1..*" ItemPedido : contém >
Assinatura "1" --> "1" Pagamento : confirmada por >

ItemPedido "*" --> "1" Refeicao : referente a >
Refeicao "*" --> "1..*" PreferenciaAlimentar : compatível com >

@enduml
```
PlantUml:
<img width="970" height="811" alt="image" src="https://github.com/user-attachments/assets/65d7c88b-f4fc-462b-8e10-d94646074616" />

## 4. Rastreabilidade e Mapeamento (Critérios da Avaliação)
A tabela abaixo detalha o mapeamento técnico direto entre as mensagens dinâmicas identificadas no Diagrama de Sequência e os métodos correspondentes nas classes de projeto:
<img width="1045" height="175" alt="image" src="https://github.com/user-attachments/assets/18388339-2273-48b2-834c-f5cf6a80edec" />

Decisões Arquiteturais e Padrões UML Aplicados:
Separação de Responsabilidades (MVC): Introdução explícita de AssinaturaController para isolar a lógica de interface e de AssinaturaService para as regras de negócio de transação.

Composição Estrutural Rigorosa: A relação entre Assinatura e Item do Pedido mantém o losango preenchido de composição, garantindo que os itens dependem estritamente do ciclo de vida da assinatura.

Tipagem Forte e Enums: Conservação das enumerações (PreferenciaAlimentar, CategoriaRefeicao, Periodicidade) para validação de estados consistentes.
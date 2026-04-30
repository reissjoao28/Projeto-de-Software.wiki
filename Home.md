# Este é o nosso trabalho denominado "Projeto de Feira"

### Alunos 
- João Victor Reiss / 10723789
- Rafael Teodoro Cruz / 10723258

## Links
- Link do vídeo --> https://youtu.be/3RRygmqRJhc

- Link do app feito --> https://shield-domain-57877423.figma.site/

- Link para a sequência de navegação --> https://www.figma.com/design/cJPx1a8KPjcNWioVmb20iX/Caminho-feliz?node-id=0-1&t=zE6NdgcD4UfTSbJ5-1

## Sequência de navegação:

<img width="945" height="544" alt="image" src="https://github.com/user-attachments/assets/a10bc84b-ccd3-43a5-9765-00ee500af653" />

<img width="760" height="518" alt="image" src="https://github.com/user-attachments/assets/dc114cf6-da28-43d7-b9a6-6455be4fb4c9" />

<img width="1351" height="599" alt="image" src="https://github.com/user-attachments/assets/2319f215-5d05-4bb9-a44e-36dfce364db0" />

<img width="1444" height="604" alt="image" src="https://github.com/user-attachments/assets/9725dd50-6e7f-42e9-b885-110447bc281f" />


## Diagrama de Dominio

```mermaid

classDiagram
    direction TB

    class Assinante {
        -nome: String
        -celular: String
        -email: String
        -validado: Boolean
    }

    class AutenticacaoSMS {
        -codigo: String
        -expiracao: DateTime
        -tentativas: Integer
    }

    Assinante "1" ..> "1" AutenticacaoSMS : autentica via

    class Assinatura {
        -numeroProtocolo: String
        -dataInicio: Date
        -status: Enum
        -valorTotal: Decimal
    }

    class PlanoAssinatura {
        -nome: String
        -descricao: String
        -preco: Decimal
    }

    class CategoriaItem {
        -nome: Enum
        -qtdPermitida: Integer
    }

    Assinante        "1"  -->  "1..*" Assinatura     : realiza
    Assinatura       "*"  -->  "1"    PlanoAssinatura : possui
    PlanoAssinatura  "1"  *--  "1..*" CategoriaItem   : define limites por

    class Endereco {
        -logradouro: String
        -numero: String
        -complemento: String
        -bairro: String
        -cep: String
    }

    class PreferenciasEntrega {
        -periodoEntrega: String
        -instrucoes: String
        -diasPreferidos: String
    }

    Assinatura "1" --> "1" Endereco           : define
    Assinatura "1" --> "1" PreferenciasEntrega : define

    class CestaSemanal {
        -semana: Date
        -status: Enum
        -dataCriacao: Date
        -total: Decimal
    }

    class ItemCesta {
        -quantidade: Integer
        -unidade: String
        -valorUnitario: Decimal
    }

    class CatalogoProdutos {
        -semanaReferencia: Date
        -dataAtualizacao: DateTime
        -ativo: Boolean
    }

    class Produto {
        -nome: String
        -descricao: String
        -unidadeMedida: String
    }

    Assinatura      "1"  -->  "1..*" CestaSemanal    : gera
    CestaSemanal    "1"  *--  "1..*" ItemCesta        : contém
    CatalogoProdutos "1" *--  "1..*" Produto           : lista
    ItemCesta       "*"  -->  "1"    Produto           : refere
    Produto         "*"  -->  "1"    CategoriaItem     : pertence a

    class Pagamento {
        -numCartao: String
        -titular: String
        -validade: String
        -status: Enum
        -dataTransacao: DateTime
    }

    class OperadoraCartao {
        -nome: String
        -codigoRetorno: String
        -mensagemRetorno: String
    }

    Assinatura "1" --> "1" Pagamento        : gera
    Pagamento  "*" --> "1" OperadoraCartao  : validado por

```

## Diagrama de Sequencia

```mermaid

sequenceDiagram
    actor Assinante
    participant S as Sistema
    participant A as AutenticacaoSMS
    participant C as CatalogoProdutos
    participant CS as CestaSemanal
    participant P as Pagamento
    participant O as OperadoraCartao

    rect rgb(15, 110, 86)
        note over Assinante, A: Autenticação
        Assinante ->> S: informa número de celular
        S         ->> A: gera código de confirmação
        A         -->> Assinante: envia código por SMS
        Assinante ->> S: informa código recebido
        S         ->> A: valida código informado
        A         -->> S: código válido
    end

    rect rgb(10, 80, 60)
        note over Assinante, S: Seleção de Plano
        S         ->> S: busca relação de planos de assinatura
        S         -->> Assinante: exibe planos disponíveis
        Assinante ->> S: seleciona e confirma plano desejado
        S         ->> S: armazena plano selecionado
    end

    rect rgb(15, 110, 86)
        note over Assinante, CS: Seleção de Frutas
        S         ->> C: busca itens do tipo fruta e quantidades permitidas
        C         -->> S: retorna lista de frutas disponíveis
        S         -->> Assinante: exibe frutas disponíveis
        Assinante ->> S: escolhe frutas e confirma
        S         ->> CS: armazena frutas escolhidas na cesta
    end

    rect rgb(10, 80, 60)
        note over Assinante, CS: Seleção de Legumes
        S         ->> C: busca itens do tipo legume e quantidades permitidas
        C         -->> S: retorna lista de legumes disponíveis
        S         -->> Assinante: exibe legumes disponíveis
        Assinante ->> S: escolhe legumes e confirma
        S         ->> CS: armazena legumes escolhidos na cesta
    end

    rect rgb(15, 110, 86)
        note over Assinante, CS: Seleção de Verduras
        S         ->> C: busca itens do tipo verdura e quantidades permitidas
        C         -->> S: retorna lista de verduras disponíveis
        S         -->> Assinante: exibe verduras disponíveis
        Assinante ->> S: escolhe verduras e confirma
        S         ->> CS: armazena verduras escolhidas na cesta
    end

    rect rgb(10, 80, 60)
        note over Assinante, CS: Confirmação da Cesta e Endereço
        S         ->> CS: busca produtos da cesta
        CS        -->> S: retorna cesta completa
        S         -->> Assinante: exibe cesta e solicita endereço de entrega
        Assinante ->> S: informa endereço e confirma cesta
        S         ->> S: armazena endereço e produtos da cesta
        S         ->> S: muda status para aguardando aprovação
    end

    rect rgb(15, 110, 86)
        note over Assinante, O: Pagamento
        S         -->> Assinante: exibe total e solicita dados de pagamento
        Assinante ->> S: informa dados do cartão de crédito
        S         ->> P: encaminha dados do cartão para validação
        P         ->> O: solicita autorização do pagamento
        O         -->> P: retorna autorização aprovada
        P         -->> S: pagamento confirmado
    end

    rect rgb(10, 80, 60)
        note over Assinante, S: Conclusão
        S         ->> S: armazena dados do pagamento
        S         ->> S: muda status da assinatura e da cesta para aprovado
        S         ->> S: gera número de protocolo
        S         -->> Assinante: exibe confirmação, dados da entrega e protocolo
    end

```
## Diagrama de Classe

```mermaid
classDiagram
    direction TB

    %% ─────────────────────────────────────────
    %% BLOCO 1 — AUTENTICAÇÃO
    %% ─────────────────────────────────────────

    class Assinante {
        -nome: String
        -celular: String
        -email: String
        -validado: Boolean
        +Assinante(nome: String, celular: String, email: String)
        +getNome(): String
        +getCelular(): String
        +getEmail(): String
        +isValidado(): Boolean
        +setValidado(validado: Boolean): void
    }

    class AutenticacaoSMS {
        -codigo: String
        -expiracao: DateTime
        -tentativas: Integer
        +AutenticacaoSMS(celular: String)
        +gerarCodigo(): String
        +validarCodigo(codigo: String): Boolean
        +isExpirado(): Boolean
        +incrementarTentativas(): void
        +getTentativas(): Integer
    }

    Assinante "1" ..> "1" AutenticacaoSMS : autentica via

    %% ─────────────────────────────────────────
    %% BLOCO 2 — ASSINATURA E PLANO
    %% ─────────────────────────────────────────

    class Assinatura {
        -numeroProtocolo: String
        -dataInicio: Date
        -status: Enum
        -valorTotal: Decimal
        +Assinatura(assinante: Assinante, plano: PlanoAssinatura)
        +getNumeroProtocolo(): String
        +getStatus(): Enum
        +setStatus(status: Enum): void
        +getValorTotal(): Decimal
        +calcularTotal(): Decimal
        +gerarProtocolo(): String
    }

    class PlanoAssinatura {
        -nome: String
        -descricao: String
        -preco: Decimal
        +PlanoAssinatura(nome: String, descricao: String, preco: Decimal)
        +getNome(): String
        +getDescricao(): String
        +getPreco(): Decimal
        +getCategorias(): List~CategoriaItem~
    }

    class CategoriaItem {
        -nome: Enum
        -qtdPermitida: Integer
        +CategoriaItem(nome: Enum, qtdPermitida: Integer)
        +getNome(): Enum
        +getQtdPermitida(): Integer
        +setQtdPermitida(qtd: Integer): void
    }

    Assinante       "1"  -->  "1..*" Assinatura     : realiza
    Assinatura      "*"  -->  "1"    PlanoAssinatura : possui
    PlanoAssinatura "1"  *--  "1..*" CategoriaItem   : define limites por

    %% ─────────────────────────────────────────
    %% BLOCO 3 — ENTREGA
    %% ─────────────────────────────────────────

    class Endereco {
        -logradouro: String
        -numero: String
        -complemento: String
        -bairro: String
        -cep: String
        +Endereco(logradouro: String, numero: String, cep: String)
        +getLogradouro(): String
        +getNumero(): String
        +getComplemento(): String
        +getBairro(): String
        +getCep(): String
        +validarCep(): Boolean
    }

    class PreferenciasEntrega {
        -periodoEntrega: String
        -instrucoes: String
        -diasPreferidos: String
        +PreferenciasEntrega(periodo: String, dias: String)
        +getPeriodoEntrega(): String
        +getInstrucoes(): String
        +setInstrucoes(instrucoes: String): void
        +getDiasPreferidos(): String
    }

    Assinatura "1" --> "1" Endereco            : define
    Assinatura "1" --> "1" PreferenciasEntrega : define

    %% ─────────────────────────────────────────
    %% BLOCO 4 — CESTA E PRODUTOS
    %% ─────────────────────────────────────────

    class CestaSemanal {
        -semana: Date
        -status: Enum
        -dataCriacao: Date
        -total: Decimal
        +CestaSemanal(semana: Date, assinatura: Assinatura)
        +getSemana(): Date
        +getStatus(): Enum
        +setStatus(status: Enum): void
        +getItens(): List~ItemCesta~
        +adicionarItem(item: ItemCesta): void
        +removerItem(item: ItemCesta): void
        +calcularTotal(): Decimal
    }

    class ItemCesta {
        -quantidade: Integer
        -unidade: String
        -valorUnitario: Decimal
        +ItemCesta(produto: Produto, quantidade: Integer)
        +getQuantidade(): Integer
        +setQuantidade(qtd: Integer): void
        +getUnidade(): String
        +getValorUnitario(): Decimal
        +calcularSubtotal(): Decimal
    }

    class CatalogoProdutos {
        -semanaReferencia: Date
        -dataAtualizacao: DateTime
        -ativo: Boolean
        +CatalogoProdutos(semana: Date)
        +getSemanaReferencia(): Date
        +isAtivo(): Boolean
        +getProdutos(): List~Produto~
        +getProdutosPorCategoria(categoria: Enum): List~Produto~
        +adicionarProduto(produto: Produto): void
    }

    class Produto {
        -nome: String
        -descricao: String
        -unidadeMedida: String
        +Produto(nome: String, descricao: String, categoria: CategoriaItem)
        +getNome(): String
        +getDescricao(): String
        +getUnidadeMedida(): String
        +getCategoria(): CategoriaItem
    }

    Assinatura       "1"  -->  "1..*" CestaSemanal    : gera
    CestaSemanal     "1"  *--  "1..*" ItemCesta        : contém
    CatalogoProdutos "1"  *--  "1..*" Produto          : lista
    ItemCesta        "*"  -->  "1"    Produto          : refere
    Produto          "*"  -->  "1"    CategoriaItem    : pertence a

    %% ─────────────────────────────────────────
    %% BLOCO 5 — PAGAMENTO
    %% ─────────────────────────────────────────

    class Pagamento {
        -numCartao: String
        -titular: String
        -validade: String
        -status: Enum
        -dataTransacao: DateTime
        +Pagamento(numCartao: String, titular: String, validade: String)
        +getNumCartao(): String
        +getTitular(): String
        +getValidade(): String
        +getStatus(): Enum
        +setStatus(status: Enum): void
        +getDataTransacao(): DateTime
        +isAprovado(): Boolean
    }

    class OperadoraCartao {
        -nome: String
        -codigoRetorno: String
        -mensagemRetorno: String
        +OperadoraCartao(nome: String)
        +getNome(): String
        +autorizarPagamento(pagamento: Pagamento): Boolean
        +getCodigoRetorno(): String
        +getMensagemRetorno(): String
    }

    Assinatura "1" --> "1" Pagamento       : gera
    Pagamento  "*" --> "1" OperadoraCartao : validado por
```


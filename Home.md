# Aqui está a primeira parte do nosso trabalho denominado "Projeto de Feira"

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


## Diagrama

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


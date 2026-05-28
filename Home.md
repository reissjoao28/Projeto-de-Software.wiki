# Este é o nosso trabalho denominado "Projeto de Feira"

### Alunos 
- João Victor Reiss / 10723789
- Rafael Teodoro Cruz / 10723258

## Links
- Link do vídeo "Protótipo e Lista de Classes Candidatas Identificadas" --> https://youtu.be/3RRygmqRJhc

- Link do app feito --> https://shield-domain-57877423.figma.site/

- Link para a sequência de navegação --> https://www.figma.com/design/cJPx1a8KPjcNWioVmb20iX/Caminho-feliz?node-id=0-1&t=zE6NdgcD4UfTSbJ5-1

- Link do vídeo da "Atividade PRJ 3 –Implementação do Cenário do Caso de Uso" --> https://youtu.be/DQX7PlfUQIw 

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
    Assinante "1" -- "1" AutenticacaoSMS : autentica via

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
    class OpcaoPlano {
        -nome: String
        -descricao: String
        -tamanho: Enum
    }
    class CategoriaItem {
        -nome: Enum
        -qtdPermitida: Integer
    }

    Assinante       "1"   --  "1..*" Assinatura     : contrata
    Assinatura      "*"   --  "1"    PlanoAssinatura : seleciona
    PlanoAssinatura "1"   --  "1..*" OpcaoPlano      : oferece
    OpcaoPlano      "1"   --  "1..*" CategoriaItem   : define limites por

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

    Assinatura "1" -- "1" Endereco            : define
    Assinatura "1" -- "1" PreferenciasEntrega : define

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

    Assinatura       "1"  --  "1..*" CestaSemanal    : gera
    CestaSemanal     "1"  *--  "1..*" ItemCesta       : contém
    CatalogoProdutos "1"  --  "1..*" Produto          : lista
    ItemCesta        "*"  --  "1"    Produto          : refere
    Produto          "*"  --  "1"    CategoriaItem    : pertence a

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

    Assinatura "1" -- "1" Pagamento       : gera
    Pagamento  "*" -- "1" OperadoraCartao : validado por

```

## Diagrama de Sequencia

```mermaid

sequenceDiagram
    actor LF as Assinante
    participant GUI as guiAssinatura
    participant CTL as «Controller» ctlAssinatura
    participant GC as gerConta: Contas
    participant COL as colA: Assinante
    participant ASS as Lifeline2: Assinante
    participant PLN as Lifeline3: Plano
    participant CST as Lifeline4: Cesta
    participant ASN as Lifeline5: Assinatura
    participant ENT as Lifeline6: Entrega
    participant ITC as Lifeline7: ItemCesta
    participant PRD as Lifeline8: Produto
    participant ITM as Lifeline10: Item
    participant PAG as Lifeline11: Pagamento
    participant OPR as Lifeline12: OperadoraCartao

    note over PRD: Polimorfismo — Produto pode ser<br/>Frutas, Legumes ou Verduras<br/>tratado como subClasses

    %% ─────────────────────────────────────────
    %% AUTENTICAÇÃO
    %% ─────────────────────────────────────────

    LF  ->> GUI: 1: registraFone
    GUI ->> CTL: 2: CriarConta(nroFone)
    CTL ->> GC:  3: criarConta(nroFone)
    GC  ->> COL: 4: buscaFone(nroFone)
    COL -->> GC: 5: naoAchou
    GC  ->> ASS: 6: «create» criaAssinante
    GC  ->> COL: 7: add(Assinante)
    GC  ->> ASS: 8: geraCodigoAssinante(nroFone)
    ASS ->> ASS: 11: geraCodeAssinatura()
    ASS ->> ASS: 13: geraNotificacao(nroFone, msg)

    LF  ->> GUI: 9: validaCodigo
    GUI ->> CTL: 10: validaCodigo(nroFone, codigo)
    CTL ->> GC:  12: validaCodigo(nroFone, codigo)
    GC  ->> COL: 14: buscaFone(nroFone)
    COL ->> ASS: 15: validaCodigo(codigo)
    ASS -->> GC: 16: [ehValido = TRUE] mudaStatus(Status)
    GC  ->> PLN: 17: buscaPlanos
    PLN ->> CST: 18: buscaCestas
    CST ->> ITC: 19: buscaItemCesta
    ITC ->> PRD: 21: buscaDetalheProduto

    %% ─────────────────────────────────────────
    %% SELEÇÃO DE PLANO
    %% ─────────────────────────────────────────

    LF  ->> GUI: 20: definePlano
    GUI ->> CTL: 22: definePlano(idAssinante, codPlano)
    CTL ->> GC:  23: buscaPlano(codPlano)
    GC  ->> COL: 24: buscaPlano(codPlano)
    CTL ->> GC:  25: criarAssinatura(idAssinante)
    GC  ->> ASN: 26: «create» criar
    ASN ->> ASN: 27: atualizaAssinatura(assinante)
    CTL ->> GC:  28: AtualizaPlano(idAssinatura, codPlano)
    ASN ->> ASN: 29: adicionaPlano
    ASN ->> ENT: 30: «create» criar

    %% ─────────────────────────────────────────
    %% SELEÇÃO DE ITENS
    %% ─────────────────────────────────────────

    loop frutas, legumes, verduras
        LF  ->> GUI: 31: adicionaItens
        GUI ->> CTL: 32: adicionaItens(itens, qtde)
        CTL ->> GC:  36: adicionaItens(itens, qtde)
        GC  ->> ENT: 33: adicionaCesta(codPlano)
        ENT ->> CST: 34: buscaCesta
        CST -->> ENT: 35: getCesta
        GC  ->> ENT: 38: configuraItens(Item, qtd)
        ENT ->> ITC: 37: buscaItens
        ITC ->> PRD: 39: getProduto(item)
        ENT ->> ITM: 40: «create» criar
        ITM ->> ITM: 41: atualiza(item, qtde)
        ITM ->> ITC: 42: vinculaItem(item)
    end

    %% ─────────────────────────────────────────
    %% ENDEREÇO DE ENTREGA
    %% ─────────────────────────────────────────

    LF  ->> GUI: 38: definirEntrega
    GUI ->> CTL: 39: definirEntrega(idAssinante, Endereco)
    CTL ->> GC:  40: salvaEndereco(idAssinante, Endereco)
    GC  ->> ENT: 41: atualizaEndereco(Endereco)

    %% ─────────────────────────────────────────
    %% PAGAMENTO
    %% ─────────────────────────────────────────

    CTL -->> LF: 42: exibeTotalAssinatura
    LF  ->> GUI: 43: informaDadosCartao(numCartao, titular, validade)
    GUI ->> CTL: 44: processaPagamento(idAssinatura, dadosCartao)
    CTL ->> GC:  45: criarPagamento(idAssinatura, dadosCartao)
    GC  ->> PAG: 46: «create» criar
    PAG ->> OPR: 47: autorizarPagamento(dadosCartao)
    OPR -->> PAG: 48: [aprovado] retornaAutorizacao(codigoRetorno)
    PAG ->> PAG: 49: mudaStatus(APROVADO)
    PAG -->> GC: 50: pagamentoConfirmado

    %% ─────────────────────────────────────────
    %% CONCLUSÃO E PROTOCOLO
    %% ─────────────────────────────────────────

    GC  ->> ASN: 51: mudaStatus(APROVADA)
    GC  ->> CST: 52: mudaStatus(APROVADA)
    ASN ->> ASN: 53: geraProtocolo()
    ASN -->> GC: 54: retornaProtocolo(nroProtocolo)
    GC  -->> CTL: 55: retornaDadosConfirmacao(nroProtocolo)
    CTL -->> GUI: 56: exibeConfirmacao(nroProtocolo, dadosEntrega)
    GUI -->> LF: 57: exibeMensagemSucesso(nroProtocolo, dadosEntrega)

```
## Diagrama de Classe de Projeto

```mermaid
sequenceDiagram
    actor LF as Assinante
    participant GUI as guiAssinatura
    participant CTL as «Controller» ctlAssinatura
    participant GC as gerConta: Contas
    participant COL as colA: Assinantes
    participant ASS as Assinante
    participant ASN as Assinatura
    participant ENT as Entrega

    %% ─────────────────────────────────────────
    %% AUTENTICAÇÃO
    %% ─────────────────────────────────────────

    LF  ->> GUI: 1: registraFone
    GUI ->> CTL: 2: CriarConta(nroFone)
    CTL ->> GC:  3: criarConta(nroFone)
    GC  ->> COL: 4: buscaFone(nroFone)
    COL -->> GC: 5: naoAchou
    GC  ->> ASS: 6: «create» criaAssinante
    GC  ->> COL: 7: add(Assinante)
    GC  ->> ASS: 8: geraCodigoAssinante(nroFone)
    ASS ->> ASS: 11: geraCodeAssinatura()
    ASS ->> ASS: 13: geraNotificacao(nroFone, msg)

    LF  ->> GUI: 9: validaCodigo
    GUI ->> CTL: 10: validaCodigo(nroFone, codigo)
    CTL ->> GC:  12: validaCodigo(nroFone, codigo)
    GC  ->> COL: 14: buscaFone(nroFone)
    COL ->> ASS: 15: validaCodigo(codigo)
    ASS -->> GC: 16: [ehValido = TRUE] mudaStatus(Status)
    GC  ->> COL: 17: buscaPlanos

    %% ─────────────────────────────────────────
    %% SELEÇÃO DE PLANO
    %% ─────────────────────────────────────────

    LF  ->> GUI: 20: definePlano
    GUI ->> CTL: 22: definePlano(idAssinante, codPlano)
    CTL ->> GC:  23: buscaPlano(codPlano)
    GC  ->> COL: 24: buscaPlano(codPlano)
    CTL ->> GC:  25: criarAssinatura(idAssinante)
    GC  ->> ASN: 26: «create» criar
    ASN ->> ASN: 27: atualizaAssinatura(assinante)
    CTL ->> GC:  28: AtualizaPlano(idAssinatura, codPlano)
    ASN ->> ASN: 29: adicionaPlano
    GC  ->> ENT: 30: «create» criar

    %% ─────────────────────────────────────────
    %% SELEÇÃO DE ITENS (loop frutas, legumes, verduras)
    %% ─────────────────────────────────────────

    loop frutas, legumes, verduras
        LF  ->> GUI: 31: adicionaItens
        GUI ->> CTL: 32: adicionaItens(itens, qtde)
        CTL ->> GC:  36: adicionaItens(itens, qtde)
        GC  ->> ENT: 33: adicionaCesta(codPlano)
        ENT ->> ENT: 38: configuraItens(Item, qtd)
    end

    %% ─────────────────────────────────────────
    %% ENDEREÇO DE ENTREGA
    %% ─────────────────────────────────────────

    LF  ->> GUI: 43: definirEntrega
    GUI ->> CTL: 44: definirEntrega(idAssinante, Endereco)
```


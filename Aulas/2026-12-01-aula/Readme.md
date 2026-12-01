```mermaid
classDiagram

    direction LR

    class Venda {
        - situacao : Situacao
        - pagamento : Pagamento
        - produtos : ArrayList~Produtos~
        + atualizarSituacao() void
    }

    class Pagamento {
        - taxaFixa : int
        - taxaEmissao : double
        - prazoProcessamento : int
    }

    class Situacao {
        <<enumeration>>
        ANALISE
        EFETIVADA
        TRANSPORTE
        ENTREGUE
        + codigo : int
        + getByCodigo(int c) Situacao
    }

    class Produtos {
        - descricao : String
        - quantidade : int
    }

    class CartaoCredito
    class Pix
    class Boleto
    class CartaoDebito
    class Bitcoin

    Venda "1" o-- "1" Situacao
    Venda "0..*" o-- "1..*" Produtos
    Venda "1" o-- "1" Pagamento

    Pagamento <|-- CartaoCredito
    Pagamento <|-- Pix
    Pagamento <|-- Boleto
    Pagamento <|-- CartaoDebito
    Pagamento <|-- Bitcoin

```
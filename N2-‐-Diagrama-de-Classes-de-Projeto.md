```mermaid
classDiagram
    %% Entidades e Objetos de Valor
    class Assinante {
        -String celular
    }

    class Plano {
        -String nome
        -double precoMensal
        -int limiteUnidades
        -boolean entregaRapida
        -boolean suporte24h
        +buscarPlanos() 
    }

    class Produto {
        -String nome
        -String categoria
        +buscarPorCategoria(String categoria) 
    }

    class ItemCesta {
        -int quantidade
        +adicionarQuantidade(int qtd)
    }

    class CestaSemanal {
        -itens
        +adicionarItens(novosItens)
        +salvarEnderecoDeEntrega(Endereco endereco)
        +calcularTotalItens() int
    }

    class Endereco {
        -String cep
        -String rua
        -String numero
        -String uf
    }

    class Pagamento {
        -String numeroCartao
        -String nomeTitular
        -String dataValidade
        -String cvv
        -double valorTotal
    }

    class Assinatura {
        -String status
        -String numeroProtocolo
        +instanciarAssinatura(Plano plano)
        +alterarStatus(String novoStatus)
        +gerarProtocolo() String
    }

    %% Classe de Controle (Orquestrador)
    class AssinaturaProcessamento {
        +enviarSMS(String celular)
        +validarSMS(String codigo) boolean
        +buscarPlanos() 
        +criarAssinatura(int idPlano)
        +buscarFrutas(int idPlano) 
        +buscarLegumes(int idPlano) 
        +buscarVerduras(int idPlano) 
        +adicionarItensCesta(itens)
        +confirmarCestaEEndereco(String cep, String rua, String num, String uf)
        +processarPagamento(Pagamento dadosCartao)
    }

    %% Relacionamentos
    Assinatura "1" *-- "1" Plano 
    Assinatura "1" *-- "1" CestaSemanal 
    Assinatura "1" *-- "1" Pagamento 
    Assinatura "1" o-- "1" Assinante 
    CestaSemanal "1" *-- "1" Endereco 
    CestaSemanal "1" *-- "*" ItemCesta 
    ItemCesta "*" o-- "1" Produto 
    
    AssinaturaProcessamento ..> Assinatura 
    AssinaturaProcessamento ..> CestaSemanal 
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
    class AssinaturaController {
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
    Assinatura "1" *-- "1" Plano : possui
    Assinatura "1" *-- "1" CestaSemanal : contem
    Assinatura "1" *-- "1" Pagamento : possui
    Assinatura "1" o-- "1" Assinante : pertence a
    CestaSemanal "1" *-- "1" Endereco : entregue em
    CestaSemanal "1" *-- "*" ItemCesta : contem
    ItemCesta "*" o-- "1" Produto : refere-se a
    
    AssinaturaController ..> Assinatura : controla / manipula
    AssinaturaController ..> CestaSemanal : atualiza
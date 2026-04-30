```mermaid
sequenceDiagram
    autonumber
    
    actor A as Assinante
    participant Tela as Sistema (UI)
    participant Ctrl as Sistema (Processamento)
    participant Pl as :Plano
    participant Ass as :Assinatura
    participant Pr as :Produto
    participant Cs as :CestaSemanal
    actor O as Operadora Cartão

    %% 1 a 4: Autenticação SMS (Ref. Imagem 2 e PDF)
    A->>Tela: 1. informaCelular(celular)
    Tela->>Ctrl: enviarSMS(celular)
    Ctrl-->>Tela: solicitaCodigo()
    Tela-->>A: exibeTelaConfirmacaoSMS()
    
    A->>Tela: 3. digitaCodigo(codigo)
    Tela->>Ctrl: 4. validaSMS(codigo)
    Ctrl-->>Tela: smsValido()

    %% 5 e 6: Seleção de Plano (Ref. Imagem 3 e PDF)
    Ctrl->>Pl: 5. buscarPlanos()
    Pl-->>Ctrl: listaPlanos (Básica, Completa, Premium)
    Ctrl-->>Tela: exibirPlanos(listaPlanos)
    Tela-->>A: exibeTelaPlanos()

    A->>Tela: 6. selecionaPlano(idPlano)
    Tela->>Ctrl: criarAssinatura(idPlano)
    Ctrl->>Ass: instanciarAssinatura(idPlano)
    Ctrl->>Cs: instanciarCesta()
    
    %% 7 a 9: Seleção de Frutas (Ref. Imagem 4 e PDF)
    Ctrl->>Pr: 7. buscarFrutas(idPlano)
    Pr-->>Ctrl: listaFrutas permitidas
    Ctrl-->>Tela: exibirOpcoesFrutas(listaFrutas)
    Tela-->>A: exibeTelaFrutas()
    
    A->>Tela: 8. avancaComFrutas(frutasSelecionadas)
    Tela->>Ctrl: 9. adicionarFrutasCesta(frutasSelecionadas)
    Ctrl->>Cs: adicionarItens(frutasSelecionadas)
    
    %% 10 a 12: Seleção de Legumes (Ref. Imagem 5 e PDF)
    Ctrl->>Pr: 10. buscarLegumes(idPlano)
    Pr-->>Ctrl: listaLegumes permitidas
    Ctrl-->>Tela: exibirOpcoesLegumes(listaLegumes)
    Tela-->>A: exibeTelaLegumes()
    
    A->>Tela: 11. avancaComLegumes(legumesSelecionados)
    Tela->>Ctrl: 12. adicionarLegumesCesta(legumesSelecionados)
    Ctrl->>Cs: adicionarItens(legumesSelecionados)
    
    %% 13 a 15: Seleção de Verduras (Ref. Imagem 6 e PDF)
    Ctrl->>Pr: 13. buscarVerduras(idPlano)
    Pr-->>Ctrl: listaVerduras permitidas
    Ctrl-->>Tela: exibirOpcoesVerduras(listaVerduras)
    Tela-->>A: exibeTelaVerduras()
    
    A->>Tela: 14. avancaComVerduras(verdurasSelecionadas)
    Tela->>Ctrl: 15. adicionarVerdurasCesta(verdurasSelecionadas)
    Ctrl->>Cs: adicionarItens(verdurasSelecionadas)
    
    %% 16 a 19: Revisão e Endereço (Ref. Imagens 7, 8 e PDF)
    Ctrl-->>Tela: 16. solicitarEndereco(dadosCesta)
    Tela-->>A: exibeTelaRevisao(carrinho, valorTotal)
    A->>Tela: clicaPagamento()
    Tela-->>A: exibeTelaEndereco()
    
    A->>Tela: 17. confirmarEndereco(cep, rua, numero, uf)
    Tela->>Ctrl: confirmarCestaEEndereco(cep, rua, numero, uf)
    Ctrl->>Cs: 18. salvarEnderecoDeEntrega(cep, rua, numero, uf)
    Ctrl->>Ass: 19. alterarStatus("aguardando_aprovacao")
    
    %% 20 e 21: Pagamento (Ref. Imagem 9 e PDF)
    Ctrl-->>Tela: 20. solicitarPagamento(valorTotal)
    Tela-->>A: exibeTelaPagamento(valorTotal)
    
    A->>Tela: 21. confirmarPagamento(numero, nome, validade, cvv)
    Tela->>Ctrl: processarPagamento(dadosCartao)
    
    %% Comunicação com a Operadora
    Ctrl->>O: autorizarPagamento(dadosCartao, valorTotal)
    O-->>Ctrl: pagamentoAutorizado()
    
    %% 22 a 24: Finalização (Ref. Imagem 11 e PDF)
    Ctrl->>Ctrl: 22. validarPagamento()
    Ctrl->>Ass: alterarStatus("aprovado")
    Ctrl->>Ass: gerarProtocolo()
    Ass-->>Ctrl: numeroProtocolo
    
    Ctrl-->>Tela: 23. confirmacaoSucesso(endereco, numeroProtocolo)
    Tela-->>A: 24. exibeTelaSucesso("TUDO CERTO!", numeroProtocolo, endereco)
# Visão Geral do Projeto
O **iFruit** é um serviço de compra por assinatura de produtos comercializados em feiras e entregues semanalmente para o assinante.
O sistema possibilita a **assinatura de planos**, a escolha do **plano de entrega semanal** e a personalização dos **itens da cesta** de acordo com as preferências do assinante.

# Telas

# Lista de Classes

## Assinante
- > Atributos: assinanteId, nome, celular, codigoVerificacao;

## Plano
- > Atributos: planoId, nome, valor, qtdFrutas, qtdLegumes, qtdVerduras;

## Assinatura
- > Atributos: assinaturaId, statusAssinatura(Aguardando, Aprovada), dataInicio, numeroProtocolo, assinanteId, planoId;

## Produto
- > Atributos: produtoId, nome, tipo(Fruta, Legume, Verdura), preco;

## Cesta
- > Atributos: cestaId, status(Preparando, Finalizado), assinaturaId;

## Item Cesta
- > Atributos: itemCestaId, qtd, produtoId, cestaId;

## Endereço
- > Atributos: enderecoId, cep, rua, numero, complemento, nomeDestinatario, assinaturaId;

## Pagamento
- > Atributos: pagamentoId, valor, metodo, statusPagamento(Pendente, Aprovado), tokenCartao, nomeTitular, assinaturaId;



# Visão Geral do Projeto
O **iFruit** é um serviço de compra por assinatura de produtos comercializados em feiras e entregues semanalmente para o assinante.
O sistema possibilita a **assinatura de planos**, a escolha do **plano de entrega semanal** e a personalização dos **itens da cesta** de acordo com as preferências do assinante.

# Telas

## 1. Tela de Login (Celular)

<img width="344" height="691" alt="image" src="https://github.com/user-attachments/assets/4e48ee7c-4e9b-4d5c-9fd5-0d0663d9fd03" />

O usuário informa seu número de celular para iniciar o processo de assinatura. O sistema envia um código de verificação via SMS.

## 2. Tela de Verificação (Código SMS)

<img width="357" height="693" alt="image" src="https://github.com/user-attachments/assets/dd8f4e8e-aacd-4a20-ac0e-dc608f69b2e0" />

O usuário insere o código recebido no celular. O sistema valida o código para permitir o acesso ao fluxo de contratação.

## 3. Tela de Seleção de Plano

<img width="371" height="702" alt="image" src="https://github.com/user-attachments/assets/1e1378c4-77b0-4de7-8556-78622efd33a7" />

São exibidos os planos disponíveis de assinatura. O usuário escolhe o plano desejado, que define a quantidade de itens da cesta semanal.

## 4. Tela de Escolha de Frutas

<img width="368" height="692" alt="image" src="https://github.com/user-attachments/assets/58af42d5-776a-4177-af43-d4dc72b1c089" />

O usuário seleciona as frutas e suas respectivas quantidades, respeitando os limites definidos pelo plano escolhido.

## 5. Tela de Escolha de Legumes

<img width="358" height="695" alt="image" src="https://github.com/user-attachments/assets/35c7b7eb-6bb4-49c4-a74f-2da5a0231b3b" />

O usuário escolhe os legumes que deseja receber, seguindo as regras do plano.

## 6. Tela de Escolha de Verduras

<img width="359" height="693" alt="image" src="https://github.com/user-attachments/assets/d15cbe7c-0726-43db-85f3-91e1cd3edc87" />

O usuário seleciona as verduras que farão parte da cesta semanal.

## 7. Tela de Resumo da Cesta e Endereço

<img width="347" height="698" alt="image" src="https://github.com/user-attachments/assets/f77b4cfd-e519-4c08-bff5-32444c0dca20" />

O sistema apresenta um resumo dos itens selecionados. O usuário informa o endereço de entrega e confirma a cesta.

## 8. Tela de Pagamento

<img width="357" height="706" alt="image" src="https://github.com/user-attachments/assets/c9b88652-733a-494d-98e0-b6383e07d575" />

O sistema exibe o valor total da assinatura. O usuário informa os dados de pagamento para concluir a contratação.

## 9. Tela de Confirmação

<img width="347" height="691" alt="image" src="https://github.com/user-attachments/assets/841703a1-0c8c-4ef2-a914-f0a3e3a0fd13" />

O sistema confirma a assinatura, exibe os dados da entrega e apresenta o número de protocolo da operação.


# Lista de Classes

## Cliente
- > Atributos: clienteId, nome, celular;

## Codigo Verificacao
- > Atributos: codigoId, codigo, dataExpiracao, clienteId;

## Plano
- > Atributos: planoId, nome, valor, qtdFrutas, qtdLegumes, qtdVerduras;

## Assinatura
- > Atributos: assinaturaId, status(Aguardando, Aprovada), dataInicio, numeroProtocolo, clienteId, planoId;

## Catalogo
- > Atributos: catalogoId, semanaReferencia, ativo; 

## Produto
- > Atributos: produtoId, nome, preco, catalogoId;

## Fruta
- > Atributos: produtoId

## Legume
- > Atributos: produtoId

## Verdura
- > Atributos: produtoId

## Cesta
- > Atributos: cestaId, status(Preparando, Finalizado), assinaturaId;

## Item Cesta
- > Atributos: itemCestaId, quantidade, produtoId, cestaId;

## Endereço
- > Atributos: enderecoId, cep, rua, numero, complemento, nomeDestinatario, clienteId;

## Endereço Cobrança
- > Atributos: enderecoCobracaId, cep, rua, numero, complemento, clienteId;

## Entrega
- > Atributos: entregaId, enderecoId, assinaturaId; 

## Pagamento
- > Atributos: pagamentoId, valor, status(Pendente, Aprovado), assinaturaId, cartaoId, enderecoCombrancaId;

## Cartao
- > Atributos: cartaoId, nomeTitular, ultimos4Digitos, tokenCartao, clienteId

## Termo de Serviço
- > Atributos: termoId, versao, dataAceite, clienteId, aceito;


# Diagrama de Classes
<img width="1080" height="967" alt="ZLLBQzj04Bxlhn2-50e9AVJOGeIYKeFh13lqFf4cOibgLrdjcjB7kJ-iVwopBscLM10Vx7b-yzYPyVLeG1lR2pO-SJc0Xhve18nZQOpc3zRWjb7oo7zYSSNOk-BpkKzHxShZiJwUrpBc0OjAS9G6Yr-ie12UthP4IzMZ4w6m0ZJxCzchbdVgEsh-o1jeG0LFB_MEWIIY1GFrZu5hP" src="https://github.com/user-attachments/assets/38c8efe1-e3b6-42d1-a17b-95f04ea69a33" />



# Vídeo Explicativo
link (YouTube) = https://youtu.be/OTf_xURELyk



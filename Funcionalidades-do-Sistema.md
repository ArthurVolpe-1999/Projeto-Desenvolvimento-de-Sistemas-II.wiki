## Contratar Serviço (Caso de Uso 1)

****Objetivo:**** O Cliente tem como objetivo contratar um serviço

****Requisitos:**** Ter pelo menos um Cliente e um Serviço.

****Ator Primário:**** Cliente

****Ator Secundário:**** Prestador de Serviço.

****Pré-Condições:**** O cliente precisa ter selecionado o Serviço.

****Fluxo Principal:****
- O cliente seleciona o serviço
- O cliente solicita um Orçamento
- O Prestador de Serviços verifica a disponibilidade do serviço
- O Prestador de Serviços informa o orçamento do serviço
- O cliente verifica o orçamento do serviço 
- O Prestador cria um contrato
- O Cliente assina o contrato

****Fluxo Alternativo (3):**** O Prestador de Serviços verifica a Disponibilidade
- O Prestador encontra-se indisponível
- O prestador envia um aviso de Indisponibilidade.

****Fluxo Alternativo (6):**** O Cliente consulta o Orçamento do Serviço
- O Cliente verifica se o Orçamento foi aprovado
- O Cliente recebe um aviso de Rejeição

***

## Pagar Serviço (Caso de Uso 2)

****Objetivo:**** O Cliente tem como objetivo pagar o serviço

****Requisitos:**** Ter pelo menos um Cliente e um Serviço.

****Ator Primário:**** Cliente

****Ator Secundário:**** Prestador de Serviço

****Pré-Condições:**** O Prestador de Serviço precisa ter emitido a nota fiscal para o Cliente pagar a mesma.

****Fluxo Principal:****
- O Prestador de Serviços emite a nota fiscal
- O cliente paga o Serviço
- O cliente mostra o comprovante de pagamento para o Prestador de Serviços

***

## Avaliar Serviço (Caso de Uso 3)

****Objetivo:**** O Cliente tem como objetivo avaliar o serviço

****Requisitos:**** Ter contratado um serviço

****Ator Primário:**** Cliente

****Ator Secundário:**** Prestador de Serviço

****Pré-Condições:**** O Cliente precisa ter contratado um serviço para avaliá-lo.

****Fluxo Principal:****
- O Cliente recebe um Questionário de Avaliação do Serviço
- O cliente responde o Questionário de Avaliação do Serviço
- O Prestador de Serviço recebe um questionário de avaliação do Gestor de Serviço

***

## Negociar Serviço (Caso de Uso 4)

****Objetivo:**** O Cliente tem como objetivo negociar o serviço diretamente com o Agenciador.

****Requisitos:**** Ter contratado um cliente e um agenciador

****Ator Primário:**** Cliente

****Ator Secundário:**** Agenciador

****Pré-Condições:**** O Cliente precisa ter selecionado um serviço para negociá-lo com o gerenciador.

****Fluxo Principal:****
- O Agenciador Oferece o Serviço
- O Agenciador negocia o Serviço com o Cliente
- O Agenciador procura Fornecedores de Serviço
- O Agenciador seleciona Fornecedores de Serviço
- O Agenciador contrata Fornecedores de Serviço
- O Agenciador planeja o Serviço
- O Agenciador monitora a execução dos serviços
- O Agenciador avisa ao cliente sobre o andamento do serviço
- O Agenciador Emite a nota fiscal
- O Cliente paga o Agenciador
- O Agenciador paga os Fornecedores de Serviço

***

## Emite Nota Fiscal (Caso de Uso 5)

****Objetivo:**** O Fornecedor emite a nota fiscal

****Requisitos:**** O cliente precisa ter contratado um serviço

****Ator Primário:**** Fornecedor

****Ator Secundário:**** Cliente

****Pré-Condições:**** O Cliente precisa ter contratado um serviço para o Fornecedor emitir uma nota fiscal

****Fluxo Principal:****
- O Fornecedor recebe uma nota fiscal do serviço
- O Fornecedor emite uma nota fiscal do serviço
- O Cliente recebe a nota fiscal de serviço
- O Cliente paga o serviço e gera um comprovante de pagamento
- O Sistema paga o Prestador de Serviços e gera um comprovante de pagamento.  

***

## Executa Serviço (Caso de Uso 6)

****Objetivo:**** O Prestador de Serviços executa o serviço

****Requisitos:**** O agenciador precisa ter contratado um prestador de serviço

****Ator Primário:**** Prestador de Serviço

****Ator Secundário:**** Agenciador

****Pré-Condições:**** É necessário ter pelo menos um Prestador de Serviço

****Fluxo Principal:****
- O Prestador de serviços oferece um serviço específico.
- O Agenciador contrata o Prestador
- O Prestador de Serviços planeja o serviço
- O serviço é executado pelo Prestador de Serviços
- O Prestador de Serviços emite uma nota fiscal

***

## Planeja Serviço (Caso de Uso 7)

****Objetivo:**** O Prestador de Serviços tem como objetivo planejar o serviço

****Requisitos:**** Ter um serviço contratado

****Ator Primário:**** Prestador de Serviço

****Ator Secundário:**** Cliente

****Pré-Condições:**** É necessário ter pelo menos um Prestador de Serviço

****Fluxo Principal:****
- O Prestador de serviços lista as atividades do serviço
- O Prestador de serviços sequencia as atividades de serviço
- O Prestador de Serviços atribui recursos
- O Prestador de Serviços elabora um cronograma de pagamento
- O Prestador de Serviços publica o planejamento
- O Cliente recebe uma mensagem com o planejamento
- O Cliente passa a monitorar a execução do Serviço

***

## Oferece Serviço (Caso de Uso 8)

****Objetivo:**** O Agenciador tem como objetivo oferecer o Serviço para o Prestador de Serviços

****Requisitos:**** Ter um serviço contratado

****Ator Primário:**** Agenciador

****Ator Secundário:**** Prestador de Serviços

****Pré-Condições:**** É necessário ter pelo menos um Agenciador

****Fluxo Principal:****
- O Agenciador vende um serviço para um cliente
- O Agenciador oferece o serviço para um Prestador de Serviços

***

## Monitorar Execução do Serviço (Caso de Uso 9)

****Objetivo:**** O Cliente tem como objetivo monitorar a execução do serviço contratado.

****Requisitos:**** Ter um serviço contratado

****Ator Primário:**** Cliente

****Ator Secundário:**** Prestador de Serviços

****Pré-Condições:**** Um serviço contratado

****Fluxo Principal:****
- O Cliente atualiza o estado do serviço
- O Prestador de Serviços recebe uma mensagem e avalia o resultado das atividades
- Se necessário são definidas ações corretivas
- O resultado da ação corretiva é avaliado
- Uma mensagem sobre o estado do serviço é enviada para o Cliente
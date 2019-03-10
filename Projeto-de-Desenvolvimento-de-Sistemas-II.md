

Objetivo do Projeto:

O projeto tem como objetivo mostrar detalhadamente como ocorre a contratação de um Serviço, tais como, Visão da Empresa, Visão da Informação e Visão da Computação.
Durante esse projeto, veremos minuciosamente qual é a Participação do Cliente (Procurar o Serviço, Contratar o Serviço, Paga o Serviço e etc.), do Agenciador (Oferecer o Serviço, Procura Fornecedores, Planeja o Serviço e etc.), do Prestador de Serviços (Oferece Serviços Específicos, Executa o Serviço Específico, Emite a Nota Fiscal e etc.), do Gestor do Sistema (Gerencia o acesso ao  Sistema, Monitora o consumo de recursos de Infraestrutura e etc.).
Alguns Processos de Negócio também serão detalhados, tais como:
•	Contratar Serviço
•	Planejar Serviço
•	Pagar Serviço
•	Monitorar e Controlar




Funcionalidades do Sistema:

Contratar Serviço (Caso de Uso 1)

Objetivo: O Cliente tem como objetivo contratar um serviço
Requisitos: Ter pelo menos um Cliente e um Serviço.
Ator Primário: Cliente
Ator Secundário: Prestador de Serviço.
Pré-Condições: O cliente precisa ter selecionado o Serviço.
Fluxo Principal:
1. 	O cliente seleciona o serviço
2. 	O cliente solicita um Orçamento
3. 	O Prestador de Serviços verifica a disponibilidade do serviço
4. 	O Prestador de Serviços informa o orçamento do serviço
5. 	O cliente verifica o orçamento do serviço 
6. 	O Prestador cria um contrato
7. 	O Cliente assina o contrato
Fluxo Alternativo (3): O Prestador de Serviços verifica a Disponibilidade
a.	O Prestador encontra-se indisponível
b.	O prestador envia um aviso de Indisponibilidade.
Fluxo Alternativo (6): O Cliente consulta o Orçamento do Serviço
a.	O Cliente verifica se o Orçamento foi aprovado
b.	O Cliente recebe um aviso de Rejeição


Pagar Serviço (Caso de Uso 2)

Objetivo: O Cliente tem como objetivo pagar o serviço
Requisitos: Ter pelo menos um Cliente e um Serviço.
Ator Primário: Cliente
Ator Secundário: Prestador de Serviço
Pré-Condições: O Prestador de Serviço precisa ter emitido a nota fiscal para o Cliente pagar a mesma.
Fluxo Principal:
1-O Prestador de Serviços emite a nota fiscal
2-O cliente paga o Serviço
3-O cliente mostra o comprovante de pagamento para o Prestador de Serviços


Avaliar Serviço (Caso de Uso 3)

Objetivo: O Cliente tem como objetivo avaliar o serviço
Requisitos: Ter contratado um serviço
Ator Primário: Cliente
Ator Secundário: Prestador de Serviço
Pré-Condições: O Cliente precisa ter contratado um serviço para avalia-lo.
Fluxo Principal:
1-O Cliente recebe um Questionário de Avaliação do Serviço
2-O cliente responde o Questionário de Avaliação do Serviço
3-O Prestador de Serviço recebe um questionário de avaliação do Gestor de Serviço


Negociar Serviço (Caso de Uso 4)

Objetivo: O Cliente tem como objetivo negociar o serviço diretamente com o Agenciador.
Requisitos: Ter contratado um cliente e um agenciador
Ator Primário: Cliente
Ator Secundário: Agenciador
Pré-Condições: O Cliente precisa ter selecionado um serviço para negociá-lo com o gerenciador.
Fluxo Principal:
1-O Agenciador Oferece o Serviço
2-O Agenciador negocia o Serviço com o Cliente
3-O Agenciador procura Fornecedores de Serviço
4-O Agenciador seleciona Fornecedores de Serviço
5- O Agenciador contrata Fornecedores de Serviço
6- O Agenciador planeja o Serviço
8-O Agenciador monitora a execução dos serviços
9-O Agenciador avisa ao cliente sobre o andamento do serviço
10-O Agenciador Emite a nota fiscal
11-O Cliente paga o Agenciador
12-O Agenciador paga os Fornecedores de Serviço


Emite Nota Fiscal (Caso de Uso 5)

Objetivo: O Fornecedor emite a nota fiscal
Requisitos: O cliente precisa ter contratado um serviço
Ator Primário: Fornecedor
Ator Secundário: Cliente
Pré-Condições: O Cliente precisa ter contratado um serviço para o Fornecedor emitir uma nota fiscal
Fluxo Principal:
1-O Fornecedor recebe uma nota fiscal do serviço
2-O Fornecedor emite uma nota fiscal do serviço
3-O Cliente recebe a nota fiscal de serviço
4- O Cliente paga o serviço e gera um comprovante de pagamento
5- O Sistema paga o Prestador de Serviços e gera um comprovante de pagamento.  


Executa Serviço (Caso de Uso 6)

Objetivo: O Prestador de Serviços executa o serviço
Requisitos: O agenciador precisa ter contratado um prestador de serviço
Ator Primário: Prestador de Serviço
Ator Secundário: Agenciador
Pré-Condições: É necessário ter pelo menos um Prestador de Serviço
Fluxo Principal:
1-O Prestador de serviços oferece um serviço específico.
2- O Agenciador contrata o Prestador
3-O Prestador de Serviços planeja o serviço
4- O serviço é executado pelo Prestador de Serviços
5- O Prestador de Serviços emite uma nota fiscal
Executa Serviço (Caso de Uso 6)
Objetivo: O Prestador de Serviços executa o serviço
Requisitos: O agenciador precisa ter contratado um prestador de serviço
Ator Primário: Prestador de Serviço
Ator Secundário: Agenciador
Pré-Condições: É necessário ter pelo menos um Prestador de Serviço
Fluxo Principal:
1-O Prestador de serviços oferece um serviço específico.
2- O Agenciador contrata o Prestador
3-O Prestador de Serviços planeja o serviço
4- O serviço é executado pelo Prestador de Serviços
5- O Prestador de Serviços emite uma nota fiscal


Planeja Serviço (Caso de Uso 7)

Objetivo: O Prestador de Serviços tem como objetivo planejar o serviço
Requisitos: Ter um serviço contratado
Ator Primário: Prestador de Serviço
Ator Secundário: Cliente
Pré-Condições: É necessário ter pelo menos um Prestador de Serviço
Fluxo Principal:
1-O Prestador de serviços lista as atividades do serviço
2- O Prestador de serviços sequencia as atividades de serviço
3-O Prestador de Serviços atribui recursos
4- O Prestador de Serviços elabora um cronograma de pagamento
5- O Prestador de Serviços publica o planejamento
6- O Cliente recebe uma mensagem com o planejamento
7- O Cliente passa a monitorar a execução do Serviço


Oferece Serviço (Caso de Uso 8)

Objetivo: O Agenciador tem como objetivo oferecer o Serviço para o Prestador de Serviços
Requisitos: Ter um serviço contratado
Ator Primário: Agenciador
Ator Secundário: Prestador de Serviços
Pré-Condições: É necessário ter pelo menos um Agenciador
Fluxo Principal:
1-O Agenciador vende um serviço para um cliente
2- O Agenciador oferece o serviço para um Prestador de Serviços


Monitorar Execução do Serviço (Caso de Uso 9)

Objetivo: O Cliente tem como objetivo monitorar a execução do serviço contratado.
Requisitos: Ter um serviço contratado
Ator Primário: Cliente
Ator Secundário: Prestador de Serviços
Pré-Condições: Um serviço contratado
Fluxo Principal:
1-O Cliente atualiza o estado do serviço
2- O Prestador de Serviços recebe uma mensagem e avalia o resultado das atividades
3-Se necessário são definidas ações corretivas
4- O resultado da ação corretiva é avaliado
5- Uma mensagem sobre o estado do serviço é enviada para o Cliente


Monitorar o consumo de recursos de Infraestrutura (Caso de Uso 10)

Objetivo: O Gestor de Sistema monitora o consumo de recursos de Infraestrutura
Requisitos: Ter um serviço contratado
Ator Primário: Gestor de Sistema
Ator Secundário: Prestador de Serviços
Pré-Condições: Um serviço contratado
Fluxo Principal:
1-O Gestor de Sistema monitora o consumo de recursos de infraestrutura


Faturar o uso do Sistema para cada usuário (Caso de Uso 11)

Objetivo: O Gestor de Sistema fatura o uso do sistema para cada usuário 
Requisitos: Ter um serviço contratado
Ator Primário: Gestor de Sistema
Ator Secundário: Cliente
Pré-Condições: Um serviço contratado
Fluxo Principal:
1-O Gestor de Sistema fatura o uso do sistema para cada usuário


Liberar ou restringir acesso ao usuário (Caso de Uso 12)

Objetivo: O Gestor de Sistema controla os acessos ao sistema
Requisitos: Ter um serviço contratado
Ator Primário: Gestor de Sistema
Ator Secundário: Cliente
Pré-Condições: Um serviço contratado
Fluxo Principal:
1-O Gestor de Sistema restringi ou libera os acessos dos usuários


**Diagrama de Caso de Uso:**
https://drive.google.com/open?id=1MnJSII2A-ZkuW6i1AtC727Zlwy-bsvRV

**Diagrama de Classes:**
https://drive.google.com/open?id=1u5hsaa77TOJT166W3bLmOjI9ePQmFZwQ
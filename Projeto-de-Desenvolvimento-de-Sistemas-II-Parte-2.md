##  Especificações dos casos de uso 

***

****1) Afiliação de Cliente: Feito por Guilherme Calce****

Identificador: UC001

Nome: Solicita Afiliação

Ator Principal: Cliente

Sumário: Permitir o cliente solicitar a afiliação ao Agenciador

Complexidade: Alta

Pré-Condição: Formulário de afiliação do cliente exibido

Pós-Condição: Informações de afiliação do cliente enviada e solicitação aprovada

Pontos de Inclusão: Não há

Pontos de Extensão: Não há

Fluxo Principal:

1- Cliente solicita filiação

2- Agenciador avalia filiação

3- Agenciador aprova filiação
***

****2) Afiliação de Prestador de Serviço: Feito por Guilherme Calce****

Identificador:  UC002

Nome: Prestador Solicita Afiliação

Ator Principal: Prestador de Serviço 

Sumário: Permitir o Prestador de Serviço solicitar afiliação ao Agenciador

Complexidade: Alta

Pré-Condição: Formulário de afiliação do Prestador de Serviço deve ser exibido

Pós-Condição: Informações do Prestador de Serviço deve ser armazenada e sua solicitação deve ser aprovada

Pontos de Inclusão: Não há

Pontos de Extensão: Não há

Fluxo Principal: 

1- Prestador de Serviço solicita filiação

2- Agenciador avalia filiação

3- Agenciador aprova filiação

***

****3) Elaboração de Proposta de Orçamento para Cliente: Feito por Arthur Volpe****

Identificador: UC003

Nome: Proposta de orçamento para cliente

Ator Principal: Agenciador

Ator Secundário: Cliente

Sumário: Permitir o Agenciador criar uma proposta de orçamento e enviá-la ao cliente

Complexidade: Alta

Pré-Condição: O Agenciador e Cliente deverão negociar o serviço para que uma proposta de orçamento seja enviada

Pós-Condição: A proposta de orçamento deverá chegar até o cliente e ele deverá aprová-la

Pontos de Inclusão: Não há

Pontos de Extensão: Não há

Fluxo Principal:

1- O cliente especifica o Serviço

2- O cliente Solicita um Orçamento do Serviço

3- O Prestador de Serviço verifica a Disponibilidade

4- Se disponível, ele elabora o Orçamento de Serviço

5- O Prestador de Serviço publica o Orçamento de Serviço

6- Se aprovado pelo Cliente o Prestador de Serviço elabora um contrato

7- E por fim, o Cliente assina o contrato

***
## Diagrama de Classes
![](https://github.com/ArthurVolpe-1999/Projeto-DS2/blob/master/ClassDiagram.jpg)
***


## Diagrama de Caso de Uso
![](https://github.com/ArthurVolpe-1999/Projeto-DS2/blob/master/UseCaseDiagram.jpg)
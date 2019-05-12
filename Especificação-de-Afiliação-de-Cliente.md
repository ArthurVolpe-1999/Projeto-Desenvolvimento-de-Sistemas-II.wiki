## Afiliação de Cliente: Feito por Guilherme Calce

****Identificador:**** UC001

****Nome:**** Afiliação de Cliente

****Ator Principal:**** Cliente

****Sumário:**** Permitir o cliente solicitar a afiliação ao Agenciador

****Complexidade:**** Alta

****Pré-Condição:**** Formulário de afiliação do cliente exibido

****Pós-Condição:**** Informações de afiliação do cliente enviada via e-mail para validação e solicitação aprovada

****Pontos de Inclusão:**** Não há

****Pontos de Extensão:**** Não há

****Fluxo Principal:****

- Cliente deve informar seus dados cpf/cnpj e colocar uma senha valida

- Sistema deve validar se o cpf/cnpj e e-mail já existem

- Sistema deve exibir um formulário de identificação do Cliente

- Cliente deve preencher o formulário de identificação e enviá-lo

- Sistema deve validar e armazenar os dados

- Sistema deve enviar um e-mail de validação

- Sistema deve exibir uma mensagem de solicitação de validação do e-mail informado pelo Cliente

- Cliente deve entrar no seu e-mail e validar clicando no link de validação enviado pelo Sistema

- Sistema deve mudar o acesso do Cliente

****Fluxo Alternativo: Caso o CPF e E-mail sejam existentes****

- Sistema deve informa o Cliente que ele já existe na base de dados dos Clientes Filiados

- Sistema deve informar o cliente para que ele entre em contato com o suporte do sistema

- Sistema deve voltar para a página de afiliação

- Sistema volta para a página principal do site
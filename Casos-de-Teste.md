# Casos de Teste
## Teste de Funcionalidade (Login)
Descrição: Verifica se a implementação do login para um usuário cadastrado no sistema funciona corretamente. Desse modo:
1. Credenciais inválidas devem retornar uma mensagem de erro ao usuário.
2. Credenciais válidas devem permitir que o usuário cujas credenciais foram utilizadas seja logado no sistema.

Resultado:
1. Credenciais inválidas retornam uma mensagem de erro corretamente. (Passou)
2. Independente das credenciais utilizadas, o usuário logado é o primeiro usuário cadastrado no sistema. (Falhou)

## Teste de Funcionalidade (Alteração de Dados Pessoais)
Descrição: Permite que um usuário cadastrado modifique seus dados no sistema. Desse modo:
1. O usuário consegue acessar a página de alteração de dados pessoais.
2. O usuáro consegue editar com sucesso os dados presentes na página.

Resultado:
1. O acesso à página de alteração de dados pessoais ocorre corretamente. (Passou)
2. Observou-se que o usuário consegue editar todos os dados presentes na página caso ele esteja utilizando o navegador Google Chrome (Versão 74.0.3729.131). Utilizar o Mozilla Firefox (Versão 82.0) resulta em os dados não serem atualizados após definido um novo valor. Além disso, algumas vezes o pedido de modificação de dados no Chrome resultado em o dado não sendo atualizado, sendo necessário repetir o pedido com os novos dados uma segunda vez para que seja feita a atualização. (Falhou)

Observações:

O usuário também é capaz de alterar sua prioridade na inscrição de disciplinas, algo que deveria ser determinado automaticamente pela sistema. Também não há qualquer tipo de controle sobre o que o usuário define nos campos modificados; ele pode preencher o campo de Curso com cursos não-existentes, e alterar os campos referentes à sua data de nascimento (dia, mês e ano) com valores não-numéricos.

## Teste de Funcionalidade (Dúvidas Frequentes)
Descrição: Permite que um usuário cadastrado acesse a página de dúvidas frequentes. Desse modo:
1. O usuário consegue acessar com sucesso a página de dúvidas frequentes.

Resultado:
1. A página pode ser acessada a partir da página principal. (Passou)

## Teste de Funcionalidade (Cadastro de Usuário)
Descrição: Permite que o administrador do sistema cadastre um novo usuário no sistema.

## Teste de Funcionalidade (Cadastro de Disciplina)
Descrição: Permite que o administrador do sistema cadastre uma nova disciplina no sistema.
# Casos de Teste
## Teste de Funcionalidade (Login)
Descrição: Verifica se a implementação do login para um usuário cadastrado no sistema funciona corretamente. Desse modo:
1. Credenciais inválidas devem retornar uma mensagem de erro ao usuário.
2. Credenciais válidas devem permitir que o usuário cujas credenciais foram utilizadas seja logado no sistema.

Valores utilizados:
1. Login de usuário inválido: Usuário: teste; Senha: teste
2. Login de usuário válido: Usuário: lucaschagas@poli.ufrj.br; Senha: cos482

Resultado (teste realizado 11/11/2020):
1. Credenciais inválidas retornam uma mensagem de erro corretamente. (Passou)
2. Independente das credenciais utilizadas, o usuário logado é o primeiro usuário cadastrado no sistema. (Falhou)

Observação:

O primeiro usuário cadastrado no sitema aparenta ser logado automaticamente, de modo que o login pode ser ignorado utilizando-se um link direto para determinada página do sistema (por exemplo: http://localhost:3000/home)

## Teste de Funcionalidade (Alteração de Dados Pessoais)
Descrição: Permite que um usuário cadastrado modifique seus dados no sistema. Desse modo:
1. O usuário consegue acessar a página de alteração de dados pessoais.
2. O usuáro consegue editar com sucesso os dados presentes na página.

Valores utilizados:
1. ANO DE NASCIMENTO: 2000; Teste
2. CURSO: Eng. de Produção; Teste
3. DIA DE NASCIMENTO: 01; 5000; Teste
4. EMAIL: teste@poli.ufrj.br; Teste
5. MES DE NASCIMENTO: Junho; Teste
6. NOME: aaaaaaaaaaaaaa; Teste
7. PRIORIDADE: 100; Teste
8. SOBRENOME: bbbbbbbbbbb; Teste

Resultado (teste realizado 11/11/2020):
1. O acesso à página de alteração de dados pessoais ocorre corretamente. (Passou)
2. Observou-se que o usuário consegue editar todos os dados presentes na página caso ele esteja utilizando o navegador Google Chrome (Versão 74.0.3729.131). Utilizar o Mozilla Firefox (Versão 82.0) resulta em os dados não serem atualizados após definido um novo valor. Além disso, algumas vezes o pedido de modificação de dados no Chrome resultado em o dado não sendo atualizado, sendo necessário repetir o pedido com os novos dados uma segunda vez para que seja feita a atualização. (Falhou)

Observações:

O usuário também é capaz de alterar sua prioridade na inscrição de disciplinas, algo que deveria ser determinado automaticamente pela sistema. Também não há qualquer tipo de controle sobre o que o usuário define nos campos modificados; ele pode preencher o campo de Curso com cursos não-existentes, e alterar os campos referentes à sua data de nascimento (dia, mês e ano) com valores não-numéricos.

## Teste de Funcionalidade (Dúvidas Frequentes)
Descrição:

Permite que um usuário cadastrado acesse com sucesso a página de dúvidas frequentes.

Resultado (teste realizado 11/11/2020):

A página pode ser acessada a partir da página principal. (Passou)

## Teste de Funcionalidade (Cadastro de Usuário)
Descrição:

Permite que o administrador do sistema cadastre um novo usuário no sistema.

Resultado (teste realizado 11/11/2020):

O administrador pode adicionar com sucesso um novo usuário modificando o arquivo 'populate_database.py' (Passou)

Observação:

Esse método de adição requer que a base de dados seja reiniciada toda vez que for adicionado um novo aluno.

## Teste de Funcionalidade (Cadastro de Disciplina)
Descrição: 

Permite que o administrador do sistema cadastre uma nova disciplina no sistema.

Resultado (teste realizado 11/11/2020):

O administrador pode adicionar com sucesso uma nova disciplina modificando o arquivo 'populate_database.py' (Passou)

Observação:

Esse método de adição requer que a base de dados seja reiniciada toda vez que for adicionada uma nova disciplina.

## Teste de Tolerância a Falhas (Acesso à Página Não-existente)
Descrição:

Ao tentar acessar uma página não existente, retorna ao usuário uma mensagem indicando o que ocorreu.

Valores utilizados:
1. Acesso à página não existente: http://localhost:3000/teste
2. Acesso à página não existente: http://localhost:3000/asdasfasf

Resultado (teste realizado 11/11/2020):

Retorna a mensagem "Em construção ..." independente da página acessada. (Falhou)

## Teste de Tolerância a Falhas (Falha do Banco de Dados)
Descrição: Modifica o comportamento do sistema caso o banco de dados esteja indisponível. Desse modo:
1. Tentar fazer login no sistema retorna uma mensagem indicando que o sistema está offline.
2. Caso o usuário já esteja logado, indica ao usuário que determinados serviços estão indisponíveis.

Resultado (teste realizado 11/11/2020):
1. Tentar fazer login com uma falha no banco de dados retorna a mensagem "Credenciais inválidas". (Falhou)
2. Caso o usuário já esteja logado, não há nenhuma indicação que o banco de dados não está funcionando corretamente. Páginas que requerem acesso ao banco de dados carregam parcialmente, não indicando ao usuário o motivo da falha. (Falhou)
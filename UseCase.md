## Cadastrar usuário
1. O administrador acessa a página inicial da plataforma
2. O administrador se autentica na plataforma
3. O administrador seleciona a opção "Cadastrar novo aluno"
4. O administrador preenche as opções com informações referentes ao novo aluno
   * Essas informações são: usuário, nome completo, e-mail, telefone, endereço, CPF e estado civil
5. O administrador salva as alterações feitas
6. O sistema registra o novo aluno no banco de dados

## Inscrição em Disciplinas
1. O aluno acessa a página inicial da plataforma
2. O aluno se autentica na plataforma
3. O aluno acessa "Inscrição em Disciplinas"
4. O sistema consulta a lista de disciplinas
5. O sistema apresenta as disciplinas disponíveis ao aluno
6. O aluno realiza as modificações desejadas
7. O aluno conclui as alterações no pedido de inscrição
8. O sistema verifica se o aluno cumpre os requisitos das disciplinas
   * Caso o aluno não cumpra algum requisito, o sistema emite um alerta indicando a disciplina, e o requisito que não foi atendido
9. O sistema verifica se a turma possui vagas disponíveis [Include: Verificar Disponibilidade de Vagas]
10. O sistema atualiza a situação da inscrição do aluno nas disciplinas
11. O sistema gera a CRID com os dados das inscrições do aluno
12. O aluno baixa a CRID gerada pelo sistema

## Trancamento de Disciplinas
1. O aluno acessa a página inicial da plataforma
2. O aluno se autentica na plataforma
3. O aluno acessa "Trancamento de Disciplinas"
4. O sistema consulta a lista de disciplinas
5. O sistema apresenta as disciplinas disponíveis ao aluno
6. O aluno realiza as modificações desejadas
7. O aluno conclui as alterações no pedido de trancamento de disciplinas
8. O sistema atualiza a situação da inscrição do aluno nas disciplinas trancadas
9. O sistema gera a CRID com os dados das inscrições do aluno
10. O aluno baixa a CRID gerada pelo sistema

## Alteração de Dados Pessoais
1. O aluno acessa a página inicial da plataforma
2. O aluno se autentica na plataforma
3. O aluno acessa "Alterar Dados Pessoais"
4. O aluno realiza as modificações desejadas à seus dados pessoais
   * Esses dados incluem: e-mail, telefone, endereço, CPF e estado civil
5. O aluno salva as alterações feitas
6. O sistema atualiza os dados referentes ao aluno com as novas informações

## Acessar "Dúvidas Frequentes"
1. O aluno acessa a página inicial da plataforma
2. O aluno se autentica na plataforma
3. O aluno acessa "Dúvidas Frequentes"

## Verificar Disponibilidade de Vagas
1. O sistema recebe o pedido de inscrição
2. O sistema verifica se a turma está lotada
3. O sistema verifica se o aluno possui prioridade
4. O sistema remove o aluno de menor prioridade da turma
5. O sistema notifica o aluno que foi removido
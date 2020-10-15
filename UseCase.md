## Cadastrar usuário
1. O administrador acessa a página inicial da plataforma
2. O administrador se autentica na plataforma
3. O administrador acessa a aba de "Gerenciamento"
4. O administrador seleciona a opção "Cadastrar novo aluno"
5. O administrador preenche as opções com informações referentes ao novo aluno
6. O administrador salva as alterações feitas
7. O sistema registra o novo aluno

## Inscrição em Disciplinas
1. O aluno acessa a página inicial da plataforma
2. O aluno se autentica na plataforma
3. O aluno acessa a aba de "Inscrição em Disciplinas"
4. O sistema consulta a lista de disciplinas
5. O sistema apresenta as disciplinas disponíveis ao aluno
6. O aluno realiza as modificações desejadas
7. O aluno conclui as alterações no pedido de inscrição
8. O sistema verifica se aluno cumpre os requisitos das disciplinas
   * Caso o aluno não cumpra algum requisito, o sistema emite um alerta indicando a disciplina, e o requisito que não foi atendido
9. O sistema verifica se a turma possui vagas disponíveis [Include: Verificar Disponibilidade de Vagas]
10. O sistema atualiza a situação da inscrição do aluno nas disciplinas
11. O aluno baixa a CRID gerada pelo sistema

## Trancamento de Disciplinas
1. O aluno acessa a página inicial da plataforma
2. O aluno se autentica na plataforma
3. O aluno acessa a aba de "Trancamento de Disciplinas"
4. O sistema consulta a lista de disciplinas
5. O sistema apresenta as disciplinas disponíveis ao aluno
6. O aluno realiza as modificações desejadas
7. O aluno conclui as alterações no pedido de trancamento de disciplinas
8. O sistema atualiza a situação da inscrição do aluno nas disciplinas trancadas
9. O aluno baixa a CRID gerada pelo sistema

## Alteração de Dados Pessoais
1. O aluno acessa a página inicial da plataforma
2. O aluno se autentica na plataforma
3. O aluno acessa a aba "Perfil"
4. O aluno acessa a opção "Alterar Dados Pessoais"
5. O aluno realiza as modificações desejadas à seus dados pessoais
6. O aluno salva as alterações feitas
7. O sistema atualiza os dados referentes ao aluno com as novas informações

## Acessar "Dúvidas Frequentes"
1. O aluno acessa a página inicial da plataforma
2. O aluno se autentica na plataforma
3. O aluno acessa a aba "Dúvidas Frequentes"

## Verificar Disponibilidade de Vagas
1. O sistema recebe o pedido de inscrição
2. O sistema verifica se a turma está lotada
3. O sistema verifica se o aluno possui prioridade
4. O sistema remove o aluno de menor prioridade da turma
5. O sistema notifica o aluno que foi removido
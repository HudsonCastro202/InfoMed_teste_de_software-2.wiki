| ID | Função | Modo de Falha | Efeito | Causa | S | O | D | RPN | Ação |
|----|---------|---------|---------|---------|---|---|---|-----|---------|
| F1 | Cadastro | Usuário não consegue se cadastrar | Impede acesso ao sistema | Erro de validação | 8 | 4 | 3 | 96 | Teste de cadastro |
| F2 | Login | Login não autentica usuário válido | Usuário não acessa o sistema | Erro de autenticação | 9 | 3 | 3 | 81 | Teste de login |
| F3 | Recuperação de senha | E-mail não enviado | Usuário não recupera acesso | Falha de comunicação | 7 | 4 | 4 | 112 | Teste de recuperação |
| F4 | Cadastro de exame | Exame não salvo | Perda de informação | Erro de banco de dados | 8 | 3 | 4 | 96 | Teste de persistência |
| F5 | Consulta de exames | Exames não exibidos | Usuário não visualiza histórico | Falha de consulta | 7 | 4 | 3 | 84 | Teste de consulta |
| F6 | Cadastro de medicamento | Medicamento não salvo | Controle comprometido | Erro de gravação | 8 | 3 | 4 | 96 | Teste de cadastro |
| F7 | Lembretes | Lembrete não dispara | Usuário esquece medicação | Falha de notificação | 9 | 3 | 4 | 108 | Teste de lembretes |
| F8 | Compartilhamento | Compartilhamento falha | Informação não enviada | Erro de integração | 6 | 4 | 4 | 96 | Teste de compartilhamento |
| F9 | Perfil | Alteração não salva | Dados incorretos | Falha de atualização | 6 | 4 | 3 | 72 | Teste de edição |
| F10 | Histórico | Histórico incompleto | Informações perdidas | Falha de sincronização | 8 | 3 | 4 | 96 | Teste de histórico |
| F11 | Login | Senha inválida aceita | Risco de segurança | Falha de validação | 10 | 2 | 4 | 80 | Teste de autenticação |
| F12 | Cadastro | Campos obrigatórios ignorados | Dados inconsistentes | Falha de validação | 7 | 4 | 3 | 84 | Teste de validação |
| F13 | Exames | Data inválida aceita | Dados incorretos | Validação inadequada | 6 | 4 | 4 | 96 | Teste de borda |
| F14 | Medicamentos | Horário inválido aceito | Lembretes incorretos | Falha de validação | 6 | 4 | 4 | 96 | Teste de borda |
| F15 | Compartilhamento | Compartilhamento indevido | Vazamento de dados | Controle inadequado | 10 | 2 | 5 | 100 | Teste de autorização |
| F16 | Sessão | Sessão expira incorretamente | Usuário desconectado indevidamente | Erro de sessão | 7 | 3 | 4 | 84 | Teste de sessão |
| F17 | Sincronização | Dados não sincronizam | Informações divergentes | Falha de sincronização | 8 | 3 | 4 | 96 | Teste de sincronização |
| F18 | Interface | Tela trava ao carregar | Usuário não consegue utilizar função | Erro de carregamento | 8 | 3 | 4 | 96 | Teste de desempenho |
| F19 | Cadastro | Campos aceitam valores vazios | Dados inconsistentes | Falha de validação | 7 | 4 | 3 | 84 | Teste de validação |
| F20 | Exames | Data inválida aceita | Registro incorreto | Falha de validação | 6 | 4 | 4 | 96 | Teste de borda |
| F21 | Medicamentos | Horário inválido aceito | Lembretes incorretos | Falha de validação | 6 | 4 | 4 | 96 | Teste de borda |
| F22 | Histórico | Histórico incompleto | Perda de informações | Falha de consulta | 8 | 3 | 4 | 96 | Teste de histórico |
| F23 | Upload | Upload de documento falha | Documento não armazenado | Falha de envio | 7 | 4 | 4 | 112 | Teste de upload |
| F24 | Exames | Erro ao abrir exame | Usuário não visualiza exame | Falha de carregamento | 7 | 3 | 4 | 84 | Teste de visualização |
| F25 | Atualização | Perda de dados após atualização | Informações removidas | Falha de persistência | 9 | 2 | 5 | 90 | Teste de persistência |

## Matriz FMEA

### Classificação dos Riscos

| Severidade \ Ocorrência | Baixa (1-3) | Média (4-6) | Alta (7-10) |
|-------------------------|-------------|-------------|-------------|
| Alta (7-10) | F2, F4, F6, F7, F10, F15 | F1, F3, F5, F12 | - |
| Média (4-6) | F9, F13, F14 | F8 | - |
| Baixa (1-3) | - | - | - |

**Legenda:**
- Baixo risco: RPN < 80
- Médio risco: RPN entre 80 e 100
- Alto risco: RPN > 100
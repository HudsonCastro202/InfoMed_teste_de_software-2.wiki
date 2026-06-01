# Critérios de Aceitação

## RF01 - Cadastro de Usuário

Feature: Cadastro de usuário

Cenário: Cadastro realizado com sucesso

Dado que o usuário está na tela de cadastro

Quando preencher todos os campos obrigatórios corretamente

E clicar em "Cadastrar"

Então a conta deverá ser criada com sucesso

---

## RF02 - Login

Feature: Login

Cenário: Login válido

Dado que o usuário possui cadastro

Quando informar e-mail e senha válidos

Então deverá acessar o sistema

---

## RF03 - Cadastro de Exame

Feature: Cadastro de exame

Cenário: Cadastro de exame realizado

Dado que o usuário está autenticado

Quando informar os dados válidos do exame

Então o exame deverá ser salvo no sistema

---

## RF04 - Consulta de Exames

Feature: Consulta de exames

Cenário: Consulta realizada

Dado que existem exames cadastrados

Quando acessar o histórico de exames

Então o sistema deverá exibir os exames registrados

---

## RF05 - Cadastro de Medicamentos

Feature: Cadastro de medicamentos

Cenário: Cadastro realizado

Dado que o usuário está autenticado

Quando informar os dados válidos do medicamento

Então o medicamento deverá ser salvo

---

## RF06 - Geração de Lembretes

Feature: Lembretes

Cenário: Criação de lembrete

Dado que existe um medicamento cadastrado

Quando configurar um lembrete

Então o sistema deverá gerar a notificação no horário definido

---

## RF07 - Compartilhamento de Informações

Feature: Compartilhamento

Cenário: Compartilhamento autorizado

Dado que o usuário está autenticado

E autorizou o compartilhamento

Quando selecionar uma informação médica

Então o sistema deverá compartilhar os dados escolhidos

---

## RF08 - Edição de Perfil

Feature: Edição de perfil

Cenário: Alteração de dados

Dado que o usuário está autenticado

Quando alterar seus dados pessoais

Então o sistema deverá salvar as alterações realizadas
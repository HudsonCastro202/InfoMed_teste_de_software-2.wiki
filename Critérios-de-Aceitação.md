# Critérios de Aceitação

## RF01 - Cadastro de Usuário

Feature: Cadastro de usuário

Scenario: Cadastro realizado com sucesso

Given que o usuário está na tela de cadastro

When preencher todos os campos obrigatórios corretamente

And clicar em "Cadastrar"

Then a conta deverá ser criada com sucesso


## RF02 - Login

Feature: Login

Scenario: Login válido

Given que o usuário possui cadastro

When informar e-mail e senha válidos

Then deverá acessar o sistema


## RF03 - Cadastro de Exame

Feature: Cadastro de exame

Scenario: Cadastro realizado

Given que o usuário está autenticado

When informar os dados do exame

Then o exame deverá ser salvo


## RF04 - Consulta de Exames

Feature: Consulta de exames

Scenario: Consulta realizada

Given que existem exames cadastrados

When o usuário acessar a lista de exames

Then os exames deverão ser exibidos


## RF05 - Cadastro de Medicamentos

Feature: Cadastro de medicamento

Scenario: Cadastro realizado

Given que o usuário está autenticado

When informar os dados do medicamento

Then o medicamento deverá ser salvo


## RF06 - Lembretes

Feature: Lembretes

Scenario: Criação de lembrete

Given que existe um exame ou medicamento cadastrado

When o usuário definir um lembrete

Then o sistema deverá armazenar o lembrete


## RF07 - Compartilhamento

Feature: Compartilhamento

Scenario: Compartilhamento autorizado

Given que o usuário possui informações cadastradas

When selecionar compartilhar

Then as informações deverão ser disponibilizadas


## RF08 - Edição de Perfil

Feature: Edição de perfil

Scenario: Alteração de dados

Given que o usuário está autenticado

When alterar suas informações

Then os dados deverão ser atualizados
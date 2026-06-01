# Plano de Qualidade

## Introdução
Este Plano de Qualidade define os critérios, métricas e métodos utilizados para avaliar a qualidade do aplicativo InfoMed. O plano é baseado no modelo de qualidade ISO/IEC 25010, considerando as características mais relevantes para um sistema de gerenciamento de informações de saúde.

## Índice Pretendido dos Atributos de Qualidade

| Atributo (ISO/IEC 25010) | Índice Pretendido |
|--------------------------|------------------|
| Adequação Funcional | ≥ 95% dos requisitos aprovados |
| Usabilidade | ≥ 80% dos usuários concluindo tarefas sem auxílio |
| Confiabilidade | ≤ 5% de falhas críticas |
| Segurança | 100% das funcionalidades restritas protegidas |
| Manutenibilidade | 100% das funcionalidades documentadas |

## Atributos de Qualidade Relevantes (ISO/IEC 25010)

### 1. Adequação Funcional

**Justificativa:**
O sistema deve executar corretamente as funções de cadastro, consulta e gerenciamento de exames, medicamentos e lembretes.

**Meta:**
95% ou mais dos requisitos funcionais aprovados nos testes.

**Métrica:**
Percentual de requisitos aprovados.

**Validação:**
Execução dos testes de aceite.

---

### 2. Usabilidade

**Justificativa:**
O aplicativo deve ser fácil de utilizar por usuários de diferentes níveis de experiência.

**Meta:**
80% dos usuários devem conseguir realizar as principais tarefas sem auxílio.

**Métrica:**
Taxa de sucesso na execução das tarefas.

**Validação:**
Testes de uso e observação dos usuários.

---

### 3. Confiabilidade

**Justificativa:**
O sistema deve manter os dados consistentes e disponíveis.

**Meta:**
Menos de 5% dos testes executados apresentando falhas críticas.

**Métrica:**
Quantidade de falhas críticas encontradas.

**Validação:**
Testes funcionais e análise de defeitos.

---

### 4. Segurança

**Justificativa:**
As informações médicas armazenadas possuem caráter sensível.

**Meta:**
100% das funcionalidades restritas protegidas por autenticação.

**Métrica:**
Quantidade de acessos indevidos identificados.

**Validação:**
Testes de autenticação e autorização.

---

### 5. Manutenibilidade

**Justificativa:**
Facilitar futuras correções e evolução do sistema.

**Meta:**
100% das funcionalidades documentadas na Wiki do projeto.

**Métrica:**
Percentual de funcionalidades documentadas.

**Validação:**
Revisão da documentação do projeto.

---

## Metodologia para Validação

A validação da qualidade será realizada por meio de:

* Testes de aceite.
* Testes funcionais.
* Revisão da documentação.
* Análise dos resultados dos casos de teste.
* Verificação dos critérios de aceitação definidos para cada requisito.

## Ferramentas Utilizadas

* GitHub
* GitHub Wiki
* Firebase
* Testes manuais
* Planilhas de acompanhamento

## Métodos de Medição Recomendados em Ambiente Profissional

Embora não sejam viáveis dentro do escopo da disciplina, em um ambiente profissional poderiam ser utilizados:

### Testes Automatizados

Execução automática dos testes para validação contínua das funcionalidades.

### Testes de Carga

Avaliação do comportamento do sistema sob grande quantidade de acessos simultâneos.

### Análise Estática de Código

Ferramentas para identificação automática de defeitos e vulnerabilidades.

### Testes de Segurança (PenTest)

Avaliação especializada para identificação de vulnerabilidades de segurança.

### Monitoramento em Produção

Acompanhamento contínuo do desempenho e disponibilidade do sistema após sua implantação.

# Verificação de Conformidade Documental: 2ª Milestone

* **Projeto:** Quatro Nós (Laboratório de Redes, Grupo 3, ISPGAYA 2026/2027)
* **Versão:** 0.1
* **Data:** 2026-12-15
* **Autores:** Pedro Lopes (Secretário)
* **Estado:** Em curso (aguarda entregáveis em falta da 2ª milestone)

## Histórico de Versões

| Versão | Data | Autor | Descrição |
| :--- | :--- | :--- | :--- |
| 0.1 | 2026-12-15 | Pedro Lopes (Secretário) | Auditoria preliminar aos ficheiros presentes em `relatorios/` contra `relatorios/modelo-documento.md`. |

## Índice

1. Âmbito da Verificação
2. Resumo do Estado dos Entregáveis
3. Não Conformidades por Documento
4. Ações Pendentes antes da Entrega
5. Referências

## 1. Âmbito da Verificação

Verificação dos quatro entregáveis obrigatórios da 2ª milestone (prazo: 2026-12-17) face à lista de verificação definida em `relatorios/modelo-documento.md`: título, versão, data, autores com papel, estado, histórico de versões, índice, numeração de secções, referências, nome de ficheiro no padrão do repositório e ausência de dados sensíveis.

## 2. Resumo do Estado dos Entregáveis

| Entregável | Ficheiro observado em `relatorios/` | Responsável | Estado da conformidade |
| :--- | :--- | :--- | :--- |
| Relatório de especificação de requisitos | `relatorios/requisitos.md` (v1.0) e conteúdo v2.0 trocado em `plano-testes-aceitacao` | Duarte Sousa | Não conforme |
| Relatório de testes de aceitação | Ausente (ficheiro `plano-testes-aceitacao` contém requisitos v2.0) | Duarte Sousa | Em falta / Não conforme |
| Testes de sobrevivência do projeto I | `relatorios/testes-sobrevivencia-1` (extensão `.md` por confirmar no repo) | João Ferraz | Não conforme |
| Relatório de Performance II | Ausente em `relatorios/` | Guilherme Cruz | Em falta (por auditar) |

## 3. Não Conformidades por Documento

### 3.1. Relatório de especificação de requisitos (`relatorios/requisitos.md`)

* **Versão e data desatualizadas:** o ficheiro permanece na versão `1.0` com data `11/11/2026` (formato `DD/MM/AAAA` em vez de `AAAA-MM-DD`), enquanto a versão `2.0` foi guardada por engano noutro ficheiro.
* **Estado não finalizado:** mantém nota de rascunho de 11/11/2026.
* **Histórico de versões:** em falta.
* **Índice:** em falta.
* **Numeração de secções:** em falta nos títulos de secção.
* **Referências:** em falta.
* **Dados sensíveis:** conforme (sem credenciais nem dados pessoais).

### 3.2. Relatório de testes de aceitação (`relatorios/plano-testes-aceitacao`)

* **Conteúdo trocado (crítico):** o ficheiro contém o texto do *Relatório de Especificação de Requisitos* (v2.0) em vez do plano ou relatório de testes de aceitação.
* **Formatação corrompida (crítico):** todo o conteúdo está envolvido num bloco de código `markdown` e inclui marcações residuais de citação (``) e separador final indevido.
* **Nome de ficheiro:** registado no repositório sem extensão `.md` (por confirmar) e com nome de plano em vez de relatório de testes de aceitação.
* **Data:** formato `15/12/2026` em vez de `AAAA-MM-DD`.
* **Histórico de versões:** em falta.
* **Índice:** em falta.
* **Numeração de secções:** em falta.
* **Referências:** em falta.
* **Dados sensíveis:** conforme (apenas endereçamento privado e gama RFC 5737 de documentação).

### 3.3. Testes de sobrevivência do projeto I (`relatorios/testes-sobrevivencia-1`)

* **Formatação corrompida (crítico):** todo o conteúdo está envolvido num bloco de código `markdown` e inclui marcações residuais de citação (``) e separador final indevido.
* **Nome de ficheiro:** registado no repositório sem extensão `.md` (por confirmar).
* **Versão:** em falta no cabeçalho.
* **Data:** em falta (consta apenas o prazo `17/12/2026`, sem data de criação ou atualização).
* **Histórico de versões:** em falta.
* **Índice:** em falta.
* **Numeração de secções:** em falta.
* **Referências:** em falta.
* **Nota de estado:** todos os cenários (`CS-01` a `CS-04`) continuam marcados como `Por executar`.
* **Dados sensíveis:** conforme (sem credenciais nem dados pessoais).

### 3.4. Relatório de Performance II

* **Ficheiro ausente:** não existe ainda na pasta `relatorios/` à data de 2026-12-15. Verificação adiada até submissão pelo responsável.

## 4. Ações Pendentes antes da Entrega

1. Duarte Sousa: mover a versão `2.0` dos requisitos para `relatorios/requisitos.md`, submeter o ficheiro real do *Relatório de testes de aceitação* em `relatorios/`, limpar blocos de código e marcações residuais, e completar metadados em falta.
2. João Ferraz: limpar formatação e marcações residuais em `relatorios/testes-sobrevivencia-1.md`, confirmar extensão `.md`, completar metadados em falta e registar resultados executados.
3. Guilherme Cruz: submeter o *Relatório de Performance II* em `relatorios/`.
4. Pedro Lopes: reexecutar esta auditoria assim que os quatro ficheiros finais estejam no repositório e atualizar o estado para `1.0`.

## 5. Referências

* Lista de verificação interna: `relatorios/modelo-documento.md`
* Repositório oficial do projeto: https://github.com/JPFerraZzz/quatro-nos
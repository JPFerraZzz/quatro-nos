# Verificação de Conformidade Documental: 2ª Milestone

* **Projeto:** Quatro Nós (Laboratório de Redes, Grupo 3, ISPGAYA 2026/2027)
* **Versão:** 1.0
* **Data:** 2026-12-17
* **Autores:** Pedro Lopes (Secretário)
* **Estado:** Verificação final concluída (com pendências de fecho assinaladas)

## Histórico de Versões

| Versão | Data | Autor | Descrição |
| :--- | :--- | :--- | :--- |
| 0.1 | 2026-12-15 | Pedro Lopes (Secretário) | Auditoria preliminar aos ficheiros presentes em `relatorios/` contra `relatorios/modelo-documento.md`. |
| 1.0 | 2026-12-17 | Pedro Lopes (Secretário) | Verificação final dos entregáveis da 2ª milestone após submissão das versões finais de requisitos, testes de aceitação, testes de sobrevivência I, resultados de testes e Relatório de Performance II. |

## Índice

1. Âmbito e Referencial de Formato
2. Resumo do Estado dos Entregáveis
3. Verificação Detalhada por Documento
4. Pontos por Confirmar com o Docente e Ações de Fecho
5. Referências

## 1. Âmbito e Referencial de Formato

Verificação final dos entregáveis da 2ª milestone (prazo: 2026-12-17) face à lista de verificação definida em `relatorios/modelo-documento.md`: título, versão, data (`AAAA-MM-DD`), autores com papel, estado, histórico de versões, índice, numeração de secções, referências, coerência de nomes no repositório e ausência de dados sensíveis.

* **Nota sobre o formato standard:** o formato utilizado nesta verificação é o definido em `relatorios/modelo-documento.md`, mantendo-se **por confirmar formalmente com o docente** (sem resposta até à data desta verificação).
* **Nota sobre o relatório científico:** o local de publicação do relatório científico (entregável da milestone final) mantém-se igualmente **por confirmar com o docente**.

## 2. Resumo do Estado dos Entregáveis

| Entregável | Ficheiro em `relatorios/` | Responsável | Versão | Estado da conformidade |
| :--- | :--- | :--- | :--- | :--- |
| Relatório de especificação de requisitos | `relatorios/requisitos-v2.md` | Duarte Sousa | 2.0 | Conforme |
| Relatório de testes de aceitação | `relatorios/relatorio-testes-aceitacao.md` | Duarte Sousa e João Ferraz | 3.2 | Conforme |
| Testes de sobrevivência do projeto I | `relatorios/testes-sobrevivencia-1.md` | Duarte Sousa (execução: João Ferraz) | 2.2 | Conforme |
| Relatório de Performance II | `relatorios/Relatorio_Performance_II.md` | Guilherme Cruz | Sem versão | Parcialmente conforme (revisão pendente) |
| Registo de resultados de testes (suporte) | `relatorios/resultados-testes.md` | João Ferraz | Log técnico | Verificado (formato simplificado) |
| Glossário de termos (complementar) | `relatorios/glossario.md` | Gonçalo Moura | N/A | Em falta no repositório (à hora da verificação) |

## 3. Verificação Detalhada por Documento

### 3.1. Relatório de especificação de requisitos (`relatorios/requisitos-v2.md`)

* **Conformidade geral:** Conforme. O ficheiro anterior (`relatorios/requisitos.md`) foi removido.
* **Metadados e estrutura:** título, versão (`2.0`), data (`2026-12-17`), autor com papel, estado, histórico de versões, índice, numeração de secções (`1.` a `8.`) e referências presentes. Observação menor: nome do projeto surge no corpo da secção 1 em vez de linha dedicada no cabeçalho.
* **Conteúdo e segurança:** levantamento de ligações e equipamentos consultado a 2026-12-15 (Diogo Tavares) integrado na secção 6; pontos em aberto com o docente documentados na secção 7; sem dados sensíveis.

### 3.2. Relatório de testes de aceitação (`relatorios/relatorio-testes-aceitacao.md`)

* **Conformidade geral:** Conforme. O ficheiro anterior (`relatorios/plano-testes-aceitacao.md`) foi removido e substituído pelo relatório final.
* **Metadados e estrutura:** título, versão (`3.2`), data (`2026-12-17`), autores com papel, estado, histórico de versões, índice, numeração de secções (`1.` a `3.`) e referências presentes. Observação menor: sem linha dedicada de projeto no cabeçalho.
* **Coerência técnica e segurança:** matriz `TA-01` a `TA-11` alinhada com `relatorios/resultados-testes.md` (`TA-03` e `TA-08` registados como falhados; restantes registados como `não executado` com justificação explícita, incluindo a limitação da ASA 5506-X sem consola no MCP). Sem dados sensíveis.

### 3.3. Testes de sobrevivência do projeto I (`relatorios/testes-sobrevivencia-1.md`)

* **Conformidade geral:** Conforme.
* **Metadados e estrutura:** título, versão (`2.2`), data (`2026-12-17`), autor e executor técnico, estado (`executado parcialmente`), histórico de versões, índice, numeração de secções (`1.` a `3.`) e referências presentes. Observação menor: sem linha dedicada de projeto no cabeçalho.
* **Coerência técnica e segurança:** cenários `CS-01` a `CS-04` alinhados com `relatorios/resultados-testes.md` (`CS-01` e `CS-02` não executados por ausência de consola da ASA no MCP; `CS-03` passou com clientes do central; `CS-04` falhou por não persistência da ACL `DMZ-IN` na SVI Vlan40 após gravar e reabrir o ficheiro, causa provável não confirmada). Sem dados sensíveis.

### 3.4. Relatório de Performance II (`relatorios/Relatorio_Performance_II.md`)

* **Conformidade geral:** Parcialmente conforme (pendente de correção pelo responsável antes da exportação para PDF).
* **Aspetos conformes:** secções numeradas (`1.` a `4.`), desvios técnicos e falha da DMZ (`CS-04`) alinhados com `relatorios/resultados-testes.md`, sem dados sensíveis.
* **Não conformidades e pendências identificadas:**
  * **Referência desatualizada na secção 2:** lista `Plano de Testes de Aceitação, versão 2.1`, que foi substituído por `relatorios/relatorio-testes-aceitacao.md` (versão `3.2`).
  * **Contradição interna na secção 2:** refere `O guião de sobrevivência está por executar`, contrariando os resultados já registados de `CS-03` (passou) e `CS-04` (falhou) em `relatorios/testes-sobrevivencia-1.md`.
  * **Tabela de horas incompleta (secção 4):** cinco dos seis elementos da equipa constam ainda como `por confirmar`, e as horas do dia 2026-12-17 do Secretário aguardam fecho da jornada.
  * **Formato (`modelo-documento.md`):** data em formato `17/12/2026` (deve ser `2026-12-17`); em falta os campos `Versão`, `Estado`, `Histórico de versões`, `Índice` e `Referências`.

### 3.5. Documentos de suporte e complementares

* **Registo de resultados (`relatorios/resultados-testes.md`):** verificado quanto à integridade técnica (`P-01` a `P-35` e resumo `TA-01` a `TA-11` / `CS-01` a `CS-04`), sem dados sensíveis. Mantém formato simplificado de registo operacional (sem versão, índice ou histórico de versões, datas em `DD/MM/AAAA` e menção residual a `plano de testes v2.1` no cabeçalho).
* **Glossário de termos (`relatorios/glossario.md`):** solicitado para a 2ª milestone (Gonçalo Moura), mas ainda ausente do repositório à hora desta verificação.

## 4. Pontos por Confirmar com o Docente e Ações de Fecho

### 4.1. Pontos por confirmar com o docente

1. Confirmação formal do formato standard adotado (`relatorios/modelo-documento.md`).
2. Local de publicação exigido para o relatório científico (milestone final).
3. Esclarecimento dos termos do enunciado já assinalados em `relatorios/requisitos-v2.md` (Modelos de BI, interfaces gráficos e instalação Easy-to-use).

### 4.2. Ações de fecho (2026-12-17, até às 18:00)

1. **Guilherme Cruz:** corrigir as duas inconsistências da secção 2, completar a tabela de horas e alinhar os metadados de `relatorios/Relatorio_Performance_II.md`.
2. **Gonçalo Moura / Pedro Lopes:** adicionar `relatorios/glossario.md` ao repositório assim que o texto seja entregue.
3. **Pedro Lopes:** atualizar `relatorios/PEN-indice.md` com os nomes finais dos ficheiros (`relatorio-testes-aceitacao.md`, `resultados-testes.md` e `glossario.md`) e enviar os minutos reais finais do dia ao Guilherme.

## 5. Referências

* Modelo de documentação standard: `relatorios/modelo-documento.md`
* Relatório de especificação de requisitos: `relatorios/requisitos-v2.md`
* Relatório de testes de aceitação: `relatorios/relatorio-testes-aceitacao.md`
* Testes de sobrevivência I: `relatorios/testes-sobrevivencia-1.md`
* Relatório de Performance II: `relatorios/Relatorio_Performance_II.md`
* Registo de resultados de testes: `relatorios/resultados-testes.md`
* Repositório oficial do projeto: https://github.com/JPFerraZzz/quatro-nos
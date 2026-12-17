# Verificação de Conformidade Documental: 2ª Milestone

* **Projeto:** Quatro Nós (Laboratório de Redes, Grupo 3, ISPGAYA 2026/2027)
* **Versão:** 1.1
* **Data:** 2026-12-17
* **Autores:** Pedro Lopes (Secretário)
* **Estado:** Verificação final concluída (pendência residual apenas nas horas de Guilherme e João no Relatório de Performance II)

## Histórico de Versões

| Versão | Data | Autor | Descrição |
| :--- | :--- | :--- | :--- |
| 0.1 | 2026-12-15 | Pedro Lopes (Secretário) | Auditoria preliminar aos ficheiros presentes em `relatorios/` contra `relatorios/modelo-documento.md`. |
| 1.0 | 2026-12-17 | Pedro Lopes (Secretário) | Verificação final dos entregáveis da 2ª milestone após submissão das versões finais de requisitos, testes de aceitação, testes de sobrevivência I, resultados de testes e Relatório de Performance II. |
| 1.1 | 2026-12-17 | Pedro Lopes (Secretário) | Atualização após submissão de `relatorios/glossario.md` (v1.0) e revisão de `relatorios/Relatorio_Performance_II.md` (v1.0). |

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
| Relatório de Performance II | `relatorios/Relatorio_Performance_II.md` | Guilherme Cruz | 1.0 | Conforme no formato (aguarda horas de Guilherme e João) |
| Registo de resultados de testes (suporte) | `relatorios/resultados-testes.md` | João Ferraz | Log técnico | Verificado (formato simplificado) |
| Glossário de termos (complementar) | `relatorios/glossario.md` | Gonçalo Moura (lista de termos), redação final João Ferraz | 1.0 | Conforme |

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

* **Conformidade geral:** Conforme no formato e coerência técnica (mantém estado `Em revisão` apenas por aguardar fecho de duas entradas na tabela de horas).
* **Metadados e estrutura:** cabeçalho completo (`Projeto`, `Versão 1.0`, `Data 2026-12-17`, `Autor` com papel, `Estado`), histórico de versões, índice, secções numeradas (`1.` a `5.`) e referências conformes com `relatorios/modelo-documento.md`.
* **Coerência técnica e segurança:** secção 2 corrigida e alinhada com `relatorios/requisitos-v2.md` (v2.0), `relatorios/relatorio-testes-aceitacao.md` (v3.2), `relatorios/testes-sobrevivencia-1.md` (v2.2, executado parcialmente) e `relatorios/resultados-testes.md`. Sem dados sensíveis.
* **Pendência residual (secção 4):** horas de Duarte Sousa (`3,5h` novas; `10,5h` acumulado) e Pedro Lopes (`4,5h` novas; `16,5h` acumulado) fechadas; Diogo Tavares e Gonçalo Moura registados como `sem horas declaradas`; apenas Guilherme Cruz e João Ferraz mantêm horas novas como `por confirmar`.

### 3.5. Glossário de termos (`relatorios/glossario.md`)

* **Conformidade geral:** Conforme e entregue.
* **Metadados e estrutura:** título, projeto, versão (`1.0`), data (`2026-12-17`), autores (`Gonçalo Moura (lista de termos), redação final João Ferraz`), estado (`Entregue (2ª milestone)`), histórico de versões, índice, secções numeradas (`1.` a `3.`) e referências presentes segundo `relatorios/modelo-documento.md`.
* **Conteúdo e segurança:** inclui os 26 termos técnicos do projeto, com a definição de `Trunk` corrigida para refletir o protocolo IEEE 802.1Q e o transporte das VLANs 10, 20 e 99 no Cisco Catalyst 2960. Sem dados sensíveis.

### 3.6. Documentos de suporte

* **Registo de resultados (`relatorios/resultados-testes.md`):** verificado quanto à integridade técnica (`P-01` a `P-35` e resumo `TA-01` a `TA-11` / `CS-01` a `CS-04`), sem dados sensíveis. Mantém formato simplificado de registo operacional (sem versão, índice ou histórico de versões, datas em `DD/MM/AAAA` e menção residual a `plano de testes v2.1` no cabeçalho).

## 4. Pontos por Confirmar com o Docente e Ações de Fecho

### 4.1. Pontos por confirmar com o docente

1. Confirmação formal do formato standard adotado (`relatorios/modelo-documento.md`).
2. Local de publicação exigido para o relatório científico (milestone final).
3. Esclarecimento dos termos do enunciado já assinalados em `relatorios/requisitos-v2.md` (Modelos de BI, interfaces gráficos e instalação Easy-to-use).

### 4.2. Ações residuais antes da exportação final (2026-12-17, até às 18:00)

1. **Guilherme Cruz e João Ferraz:** fechar as respetivas horas novas na secção 4 de `relatorios/Relatorio_Performance_II.md` e passar o estado do documento de `Em revisão` para `Entregue`.

## 5. Referências

* Modelo de documentação standard: `relatorios/modelo-documento.md`
* Relatório de especificação de requisitos: `relatorios/requisitos-v2.md`
* Relatório de testes de aceitação: `relatorios/relatorio-testes-aceitacao.md`
* Testes de sobrevivência I: `relatorios/testes-sobrevivencia-1.md`
* Relatório de Performance II: `relatorios/Relatorio_Performance_II.md`
* Glossário de termos: `relatorios/glossario.md`
* Registo de resultados de testes: `relatorios/resultados-testes.md`
* Índice da PEN: `relatorios/PEN-indice.md`
* Repositório oficial do projeto: https://github.com/JPFerraZzz/quatro-nos
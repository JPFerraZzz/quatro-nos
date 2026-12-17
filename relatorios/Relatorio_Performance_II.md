# Relatório de Performance II

* **Projeto:** Quatro Nós (Laboratório de Redes, Grupo 3, ISPGAYA 2026/2027)
* **Versão:** 1.0
* **Data:** 2026-12-17
* **Autor:** Guilherme Cruz (Project Manager e Scrum Master)
* **Estado:** Entregue

## Histórico de versões

| Versão | Data | Autor | Descrição das alterações |
| :--- | :--- | :--- | :--- |
| 1.0 | 2026-12-17 | Guilherme Cruz | Versão inicial do Relatório de Performance II (12/11/2026 a 17/12/2026). |

## Índice

1. Período
2. Estado
3. Desvios
4. Horas
5. Referências

**Projeto:** rede empresarial com 4 nós remotos e um nó central, no Cisco Packet Tracer.

**Grupo:** Guilherme Cruz (Project Manager e Scrum Master), Duarte Sousa (Analista e Arquiteto), João Ferraz (Técnico), Pedro Lopes (Secretário), Diogo Tavares (Analista de Equipamentos) e Gonçalo Moura (membro do grupo).

**Website do projeto:** https://jpferrazzz.github.io/quatro-nos/

## 1. Período

De 12/11/2026 a 17/12/2026, que corresponde à 2ª milestone.

## 2. Estado

- **1ª milestone:** entregue a 12/11/2026.
- **2ª milestone, no repositório (pasta `relatorios/`):**
  - Relatório de Especificação de Requisitos, versão 2.0 (`relatorios/requisitos-v2.md`).
  - Relatório de Testes de Aceitação, versão 3.2 (`relatorios/relatorio-testes-aceitacao.md`).
  - Testes de Sobrevivência I, versão 2.2 (`relatorios/testes-sobrevivencia-1.md`): executado parcialmente. CS-03 passou, CS-04 falhou, CS-01 e CS-02 não executados por limitação da ASA no MCP.
- **Packet Tracer:** foram executados testes de conectividade, DNS, DHCP central e DMZ, com duas falhas: o DHCP do nó 1, por falta de ASA, e a DMZ (CS-04), em que a ACL DMZ-IN bloqueia o tráfego da DMZ com a sessão aberta, mas depois de gravar e reabrir o ficheiro a DMZ volta a chegar ao servidor DNS. Causa provável, não confirmada: o Packet Tracer 9.0.0 não guarda o access-group nesta interface. Resultado final: falhou, não corrigido. O que depende da ASA e do IPsec fica não executado, por limitação do simulador (a ASA não tem consola no MCP). Resultados em `relatorios/resultados-testes.md`.

## 3. Desvios

- Sem trabalho registado entre 13/11 e 14/12.
- A ASA 5506-X não tem consola no MCP, por isso os testes de ASA e de IPsec estão por executar.
- O Duarte está sem Packet Tracer.

## 4. Horas

Horas declaradas por cada pessoa, sem ajuste para chegar a um total. O acumulado soma as horas do Relatório de Performance I às novas.

| Pessoa | Até 12/11 (Relatório I) | Novas (13/11 a 17/12) | Acumulado |
|---|---|---|---|
| Guilherme Cruz | 6,5h | 3,5h, estimativa do próprio, sem horas de início e fim (17/12: sessão presencial, 2h; Relatório de Performance II e mensagens com o João, 1,5h) | 10,0h |
| Duarte Sousa | 7h | 3,5h (15/12: 15:30 às 18:30, 3h; 17/12: 13:29 às 13:55, 26 min, registado como 0,5h), segundo `relatorios/horas-duarte.md`. 17/12: registo do Duarte possivelmente incompleto (não inclui a sessão presencial das 10h às 12h nem os commits das 14:18 a 14:28), a confirmar com ele | 10,5h |
| João Ferraz | 9h | 11,0h, 17/12 provisório (14/12: 55 min; 15/12: 319 min; 17/12: 74 min até às 14:30 e depois a partir das 16:59, hora de fim por confirmar, estimativa 20:00) | 20,0h, 17/12 provisório |
| Pedro Lopes | 12,0h | 4,5h (113 min a 15/12 e 158 min a 17/12, 271 min no total; 2,0h mais 2,5h arredondados por dia) | 16,5h |
| Diogo Tavares | sem horas declaradas | sem horas declaradas | sem horas declaradas |
| Gonçalo Moura | sem horas declaradas | sem horas declaradas | sem horas declaradas |

## 5. Referências

* Relatório de Performance I: `relatorios/Relatorio_Performance_I.pdf` e `relatorios/Plano_GANTT_WBS.pdf`.
* Relatório de Especificação de Requisitos: `relatorios/requisitos-v2.md`.
* Relatório de Testes de Aceitação: `relatorios/relatorio-testes-aceitacao.md`.
* Testes de Sobrevivência I: `relatorios/testes-sobrevivencia-1.md`.
* Resultados dos testes: `relatorios/resultados-testes.md`.
* Registo de horas do Duarte: `relatorios/horas-duarte.md`.
* Repositório oficial do projeto: https://github.com/JPFerraZzz/quatro-nos

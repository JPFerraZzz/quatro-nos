# Relatório de Performance II

ISPGAYA · Laboratório de Redes · 2026/2027 · Grupo 3 · 17/12/2026

**Projeto:** rede empresarial com 4 nós remotos e um nó central, no Cisco Packet Tracer.

**Grupo:** Guilherme Cruz (Project Manager e Scrum Master), Duarte Sousa (Analista e Arquiteto), João Ferraz (Técnico), Pedro Lopes (Secretário), Diogo Tavares (Analista de Equipamentos) e Gonçalo Moura (membro do grupo). **Elaborado por:** Guilherme Cruz.

**Website do projeto:** https://jpferrazzz.github.io/quatro-nos/

## 1. Período

De 12/11/2026 a 17/12/2026, que corresponde à 2ª milestone.

## 2. Estado

- **1ª milestone:** entregue a 12/11/2026.
- **2ª milestone, no repositório (pasta `relatorios/`):**
  - Relatório de Especificação de Requisitos, versão 2.0.
  - Plano de Testes de Aceitação, versão 2.1.
  - Guião de sobrevivência (Testes de Sobrevivência I).
- **Packet Tracer:** foram executados testes de conectividade, DNS, DHCP central e DMZ, com duas falhas: o DHCP do nó 1, por falta de ASA, e a DMZ (CS-04), em que a ACL DMZ-IN bloqueia o tráfego da DMZ com a sessão aberta, mas depois de gravar e reabrir o ficheiro a DMZ volta a chegar ao servidor DNS. Causa provável, não confirmada: o Packet Tracer 9.0.0 não guarda o access-group nesta interface. Resultado final: falhou, não corrigido. O que depende da ASA e do IPsec fica não executado, por limitação do simulador (a ASA não tem consola no MCP). O guião de sobrevivência está por executar. Resultados em `relatorios/resultados-testes.md`.

## 3. Desvios

- Sem trabalho registado entre 13/11 e 14/12.
- A ASA 5506-X não tem consola no MCP, por isso os testes de ASA e de IPsec estão por executar.
- O Duarte está sem Packet Tracer.

## 4. Horas

Horas declaradas por cada pessoa, sem ajuste para chegar a um total. O acumulado soma as horas do Relatório de Performance I às novas.

| Pessoa | Até 12/11 (Relatório I) | Novas (13/11 a 17/12) | Acumulado |
|---|---|---|---|
| Guilherme Cruz | 6,5h | por confirmar | 6,5h mais as novas, por confirmar |
| Duarte Sousa | 7h | 3h (15/12), por confirmar com ele; hora de fim por confirmar | 7h mais as novas, por confirmar (10h se confirmar as 3h) |
| João Ferraz | 9h | por confirmar | 9h mais as novas, por confirmar |
| Pedro Lopes | 12h | 2,0h (15/12) | 14,0h |
| Diogo Tavares | 0h | por confirmar | 0h mais as novas, por confirmar |
| Gonçalo Moura | 0h | por confirmar | 0h mais as novas, por confirmar |

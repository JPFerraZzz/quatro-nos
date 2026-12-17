# Testes de Sobrevivência I: Guião e Registo

* Autor: Duarte Sousa (Analista e Arquiteto), com execução técnica por João Ferraz
* Data: 2026-12-17
* Versão: 2.0
* Estado: Estrutura padronizada para a 2.ª milestone; resultados pendentes de registo após execução

## Histórico de versões

| Versão | Data | Autor | Descrição das alterações |
| :--- | :--- | :--- | :--- |
| 1.0 | 2026-12-15 | Duarte Sousa | Versão inicial com os cenários CS-01 a CS-04. |
| 2.0 | 2026-12-17 | Duarte Sousa | Adição de versão, data, histórico de versões, índice, numeração de secções, coluna de resultado e referências. |

## Índice

1. Objetivo e âmbito
2. Cenários de falha e registo de resultados (CS-01 a CS-04)
3. Referências

## 1. Objetivo e âmbito

Este documento define os cenários de sobrevivência I da rede no Cisco Packet Tracer 9.0.0 e estabelece a tabela de registo de resultados para os casos CS-01 a CS-04 na 2.ª milestone.

## 2. Cenários de falha e registo de resultados (CS-01 a CS-04)

| ID | Cenário / Falha simulada | Impacto esperado | Critério de recuperação / mitigação | Resultado |
| :--- | :--- | :--- | :--- | :--- |
| CS-01 | Desativar interface WAN (Gi1/1) em N1-FW1 ou interromper o túnel IPsec com CENTRAL-FW1. | Nó 1 perde acesso a servidores centrais (DNS, DHCP, DC, Intranet), Internet e nós 2 a 4; clientes já com lease mantêm comunicação local intra-nó, mas novos pedidos DHCP centralizados falham. | Ao reativar a ligação e gerar tráfego, a negociação IKEv1/IPsec restabelece o túnel automaticamente. | Por executar |
| CS-02 | Desligar CENTRAL-SRV-DC (10.0.30.12) e testar autenticação no N1-SW1. | Falha na autenticação primária via RADIUS após timeout. | O fallback local (aaa authentication login default group radius local) permite acesso administrativo de recuperação. | Por executar |
| CS-03 | Desligar CENTRAL-SRV-DNS (10.0.30.10) e testar acesso a intranet.empresa.lan vs 10.0.30.13. | Resolução de nomes falha (nslookup e URL por nome não resolvem). | Acesso direto por IP (http://10.0.30.13) mantém-se funcional. | Por executar |
| CS-04 | Simular origem na DMZ (CENTRAL-SRV-EXTRA, 10.0.40.10) a tentar iniciar ligação para 10.0.30.10 ou 10.0.99.1. | Tráfego bloqueado na interface Vlan40 e/ou na firewall central. | Isolamento da DMZ preservado sem acesso não autorizado a servidores internos ou gestão. | Por executar |

## 3. Referências

* Especificação de requisitos: relatorios/requisitos-v2.md.
* Plano de endereçamento: relatorios/enderecamento-v2.md.
* Plano do projeto: Plano_GANTT_WBS.pdf e Relatorio_Performance_I.pdf (Grupo 3).

# Resultados dos testes (Packet Tracer 9.0.0)

**Responsável:** João Ferraz (Técnico)
**Ficheiro de rede:** `packet-tracer/rede-v1.pkt`
**Regra:** só entram testes realmente executados. Nada previsto. Os falhanços ficam registados com a causa e a correção.
**IDs:** provisórios (P-xx). A coluna TA-xx fica por preencher até existir o plano de testes de aceitação corrigido.

| ID | TA-xx | Comando | Saída resumida | Passou ou falhou | Data e hora reais |
|---|---|---|---|---|---|
| P-01 | | INET-RTR: `show ip interface brief` | Gi0/1 198.51.100.1 up/up. Gi0/0 203.0.113.1 down/down (ainda sem cabo para a CENTRAL-FW1, esperado) | Passou (Gi0/1). Gi0/0 por testar | 15/12/2026 18:45 |
| P-02 | | INET-RTR: `ping 198.51.100.10` | 4/5 (80%), 1.º pacote perdido no ARP | Passou | 15/12/2026 18:45 |
| P-03 | | INET-RTR: `ping 198.51.100.20` | 4/5 (80%), 1.º pacote perdido no ARP | Passou | 15/12/2026 18:45 |
| P-04 | | INET-PC1: `ping 198.51.100.10` | 4/4, 0% perda, TTL=128 | Passou | 15/12/2026 18:45 |
| P-05 | | CENTRAL-SW1: `show vlan brief` | VLAN 30 (Gi1/0/2-5), VLAN 40 (Gi1/0/6), VLAN 99 sem portas | Passou | 15/12/2026 18:47 |
| P-06 | | CENTRAL-SW1: `show ip interface brief` (SVIs) | Vlan30 10.0.30.1 up/up, Vlan40 10.0.40.1 up/up, Vlan99 10.0.99.1 up/down (sem portas na VLAN 99, esperado) | Passou (Vlan30 e Vlan40). Vlan99 por testar | 15/12/2026 18:47 |
| P-07 | | CENTRAL-SW1: `ping` a 10.0.30.10, .11, .12, .13 e 10.0.40.10 | 4/5 (80%) em cada, 1.º pacote perdido no ARP | Passou | 15/12/2026 18:47 |
| P-08 | | CENTRAL-SRV-DHCP: `nslookup intranet.empresa.lan` | Servidor 10.0.30.10, resposta 10.0.30.13 | Passou | 15/12/2026 18:47 |
| P-09 | | CENTRAL-SRV-DHCP: `nslookup extranet.empresa.lan` | Servidor 10.0.30.10, resposta 10.0.40.10 | Passou | 15/12/2026 18:47 |
| P-10 | | CENTRAL-SRV-DHCP: `ping 10.0.40.10` | 4/4, 0% perda, TTL=127 (encaminhado entre VLAN 30 e 40) | Passou | 15/12/2026 18:47 |
| P-11 | | CENTRAL-SRV-DHCP: browser `http://10.0.30.13` | Página "Intranet" | Passou | 15/12/2026 18:47 |
| P-12 | | N1-SW1: configuração do pacote com `switchport mode trunk` na Gi1/0/2, sem `encapsulation dot1q` | 48/48 comandos aceites, sem erro | Passou. O risco do trunk no 3650 não se confirmou no PT 9.0.0 | 15/12/2026 18:48 |
| P-13 | | N1-SW1: `show interfaces trunk` e N1-SW2: `show interfaces trunk` | Gi1/0/2 e Gi0/1 em trunking, 802.1q, VLANs 10,20,99 ativas | Passou | 15/12/2026 18:48 |
| P-14 | | N1-SW1: `show ip interface brief` | Vlan10, Vlan20, Vlan99 up/up. Gi1/0/1 (10.1.255.1) down/down (N1-FW1 ainda sem configuração) | Passou (SVIs). Gi1/0/1 por testar | 15/12/2026 18:48 |
| P-15 | | N1-SW1: `show ip route` | Só rotas ligadas das VLANs 10, 20 e 99. A rota 0.0.0.0/0 via 10.1.255.2 não está instalada porque o next-hop está down. Causa: N1-FW1 por configurar | Por testar depois do bloco B1 | 15/12/2026 18:48 |
| P-16 | | N1-SW2: `show ip interface brief \| include Vlan99` | Vlan99 10.1.99.2 up/up | Passou | 15/12/2026 18:48 |
| P-17 | | ASA (colada pelo João, equipamento a confirmar): `show version`, `show interface ip brief`, `show running-config policy-map` | ASA 9.6(1), ASA5506. Gi1/1 a Gi1/8 e Management1/1 existem, todas administratively down. `global_policy` com inspect dns, ftp e tftp, sem icmp. `enable` e `show running-config service-policy` dão erro de sintaxe | Passou (portas reais Gi1/1 a Gi1/8 confirmadas) | 15/12/2026 20:01 |
| P-18 | | MCP: `pt_cli` em N1-FW1; `pt_terminal` por PC auxiliar com cabo de consola; sonda via `pt_send_raw` | Todas falharam com "the device has no console". A API do PT não dá consola da ASA 5506-X nem por cabo de consola | Falhou. Causa: limite do MCP. Correção: blocos colados à mão na CLI da ASA (B1, B2, C1, C2). PC auxiliar removido | 15/12/2026 20:02 |
| P-19 | | N1-FW1 (colado pelo João): bloco B1 completo | Todas as linhas aceites, sem erro. `write memory` [OK], 1432 bytes. Gi1/1 ficou down ao fazer `no shutdown` (ponta da CENTRAL-FW1 ainda desligada) | Passou (configuração aceite) | 15/12/2026 20:04 |
| P-20 | | N1-SW1: `ping 10.1.255.2` e `show ip route` | Ping 4/5 (80%). Rota `S* 0.0.0.0/0 via 10.1.255.2` instalada. Gi1/2 da N1-FW1 up/up (lido por MCP) | Passou | 15/12/2026 20:04 |
| P-21 | | N1-FW1: Gi1/1 (172.16.1.2) para a central | Down, link cross para CENTRAL-FW1 Gi1/1 que está administratively down | Por testar depois do bloco B2 | 15/12/2026 20:04 |
| P-22 | | CENTRAL-FW1 (colado pelo João): bloco B2 completo | Todas as linhas rejeitadas com "% Invalid input" no prompt `ciscoasa>`. Nada aplicado | Falhou. Causa: a CLI estava em modo utilizador (`>`), faltou `enable` (Enter na password). Correção: repetir o B2 depois de `enable` | 15/12/2026 20:05 |
| P-23 | | CENTRAL-FW1 (colado pelo João): bloco B2 repetido depois de `enable` | Aceite, exceto 2 linhas com "% Invalid input": `same-security-traffic permit inter-interface` e `nat (inside,outside) static interface service tcp 80 80`. `write memory` [OK], 2310 bytes. Gi1/1, Gi1/5 e Gi1/6 up/up (lido por MCP) | Passou em parte. Falharam 2 linhas. Causa: sintaxe não aceite pela ASA 9.6(1) do PT. Correção: por decidir (ver P-25) | 15/12/2026 20:07 |
| P-24 | | N1-SW1: `ping` a 172.16.1.1, 10.0.30.10, 10.0.30.11, 10.0.30.13 | 0/5 em todos. Simulation mode (N1-PRN1 a CENTRAL-SRV-DNS): a N1-FW1 descarta o ICMP porque o next-hop 10.0.30.10 não está na tabela ARP, ou seja, trata o destino como rede ligada em Gi1/2. `pt_read_routes` mostra nas duas ASA rotas ligadas extra (10.0.0.0/30, 172.16.0.0/30) além das corretas | Falhou. Causa provável (por confirmar com `show route` na N1-FW1): rota ligada por classe criada pelo PT a esconder a rota predefinida. Correção proposta: rotas /16 explícitas na N1-FW1 | 15/12/2026 20:07 |
| P-25 | | Opções para as 2 linhas rejeitadas do B2 | Sem teste ainda. `same-security-traffic` só afeta tráfego nó a nó (WAN para WAN). NAT estático afeta só a extranet (RF7) | Por testar | 15/12/2026 20:07 |

# Resultados dos testes (Packet Tracer 9.0.0)

**Responsável:** João Ferraz (Técnico)
**Ficheiro de rede:** `packet-tracer/rede-v1.pkt`
**Regra:** só entram testes realmente executados. Nada previsto. Os falhanços ficam registados com a causa e a correção.
**IDs:** P-xx por execução. A correspondência com TA-xx (plano de testes v2.1) e CS-xx está no resumo no fim.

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
| P-26 | TA-03 | N1-PC1: DHCP (`ipconfig /all`), espera de 45 s | Sem lease: IP, gateway, DNS e servidor DHCP a 0.0.0.0 | Falhou. Causa provável: o caminho do nó 1 ao central continua sem funcionar (P-24, P-27) | 17/12/2026 13:21 a 13:26 |
| P-27 |  | N1-SW1: `ping 10.0.30.10`, `.11`, `.13` | 0/5 nos três | Falhou. Igual a P-24 | 17/12/2026 13:21 a 13:26 |
| P-28 | TA-08, TA-09 | CENTRAL-SRV-DHCP: `nslookup` e `ping intranet.empresa.lan`, browser `http://intranet.empresa.lan` | DNS responde 10.0.30.13, ping 4/4, página "Intranet". Feito no central, não a partir do nó 1 | Passou | 17/12/2026 13:21 a 13:26 |
| P-29 | CS-03 | CENTRAL-SRV-DNS desligado. CENTRAL-SRV-DC: `nslookup`, `ping` e browser por nome; `ping` e browser por 10.0.30.13 | Por nome: `DNS request timed out`, ping não termina em 60 s, browser sem resposta em 30 s. Por IP: ping 4/4, página "Intranet" | Passou (comportamento esperado) | 17/12/2026 13:21 a 13:26 |
| P-30 | CS-03 | CENTRAL-SRV-DNS religado. CENTRAL-SRV-INTRA: `nslookup intranet.empresa.lan` | Resposta 10.0.30.13 | Passou (recuperação) | 17/12/2026 13:21 a 13:26 |
| P-31 | CS-04, TA-08 | CENTRAL-SRV-EXTRA (DMZ): `ping 10.0.30.10` | 3/4 respostas (1.º perdido), TTL=127. A DMZ chega ao servidor DNS | Falhou. Causa: a ACL DMZ-IN existe na CENTRAL-SW1 mas não está aplicada (P-33) | 17/12/2026 13:21 a 13:26 |
| P-32 | CS-04 | CENTRAL-SRV-EXTRA: `ping 10.0.99.1` | 0/4. Não prova isolamento: a Vlan99 está up/down (sem portas) | Inconclusivo | 17/12/2026 13:21 a 13:26 |
| P-33 | CS-04 | CENTRAL-SW1: `show ip interface Vlan40` | `Inbound access list is not set`. O pacote (CENTRAL-SW1.txt) prevê `ip access-group DMZ-IN in` | Falhou. Correção proposta: aplicar a linha na Vlan40 e repetir CS-04 | 17/12/2026 13:21 a 13:26 |
| P-34 | CS-04 (execução 2) | CENTRAL-SW1: `ip access-group DMZ-IN in` na Vlan40. CENTRAL-SRV-EXTRA: `ping 10.0.30.10` e `ping 10.0.99.1`. Controlo: CENTRAL-SRV-DHCP, `ping` e browser para 10.0.40.10 | Mesma sessão. `Destination host unreachable`, 0/4 em ambos, 8 correspondências no `deny`. Controlo: ping 4/4 e página "Extranet". `show ip interface Vlan40` continua a dizer `Inbound access list is not set` | Passou (só na sessão) | 17/12/2026 13:44 a 13:45 |
| P-35 | CS-04 (execução 3) | `write memory`, gravar e reabrir `rede-v1.pkt`. CENTRAL-SRV-EXTRA: `ping 10.0.30.10` | 3/4 respostas (1.º perdido). `deny` sem correspondências. A DMZ chega a 10.0.30.10 | Falhou. Causa provável, não confirmada: o PT 9.0.0 não persiste o access-group nesta SVI | 17/12/2026 13:44 a 13:45 |

## Limitação do simulador

O MCP do Packet Tracer não dá consola da ASA 5506-X (P-18). Nesta ronda não se fez nada à mão nas ASA, por isso os testes que dependem delas ou do IPsec não foram executados.

## Resumo por teste (17/12/2026)

| ID | Resultado | Referência | Notas |
|---|---|---|---|
| TA-01 | não executado (ASA e IPsec sem consola no MCP) | | |
| TA-02 | não executado (ASA e IPsec sem consola no MCP) | | Os nós 2 a 4 também não estão construídos |
| TA-03 | falhou | P-26 | Só o nó 1 foi testado. Nós 2 a 4 não construídos |
| TA-04 | não executado | | WPA2 por configurar (não é possível pelo MCP) e DHCP central sem caminho (P-27) |
| TA-05 | não executado | | Fora do âmbito desta ronda. N1-PC1 ficou sem IP (P-26) |
| TA-06 | não executado (ASA e IPsec sem consola no MCP) | | |
| TA-07 | não executado | | Teste documental, fora do âmbito desta ronda |
| TA-08 | falhou | P-28, P-31, P-35 | A DMZ chega à rede interna. Intranet passa dentro do central. Extranet por NAT estático não testada (P-23) |
| TA-09 | não executado | P-28 | Só a resolução DNS no central passou. Autenticação por testar; a partir do N1-PC1 não há IP |
| TA-10 | não executado | | Fora do âmbito desta ronda; inclui as tabelas das ASA |
| TA-11 | não executado | | Fora do âmbito desta ronda |
| CS-01 | não executado (ASA e IPsec sem consola no MCP) | | |
| CS-02 | não executado (ASA e IPsec sem consola no MCP) | | |
| CS-03 | passou | P-29, P-30 | Executado com clientes do central, não do nó 1 |
| CS-04 | falhou | P-31 a P-35 | Execução 1: falhou, ACL não aplicada. Execução 2 (mesma sessão): passou. Execução 3 (depois de gravar e reabrir): falhou. Causa provável, não confirmada: o PT 9.0.0 não persiste o access-group nesta SVI |

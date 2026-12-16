# Notas de revisão do pacote v1: Duarte Sousa

**Data:** 15/12/2026
**Autor:** Duarte Sousa (Analista e Arquiteto)
**Referência:** packet-tracer/pacote/ (v1.0)

## 1. Correções aplicadas ao pacote v1

- Inspeção ICMP nas ASA (CENTRAL-FW1.txt e N1-FW1.txt): acrescentado inspect icmp na policy-map global_policy para permitir retorno de tráfego ICMP através das firewalls.
- Filtro de entrada no túnel (N1-FW1.txt): acrescentada a ACL FROM-TUNNEL na interface outside com no sysopt connection permit-vpn para bloquear acesso vindo do túnel à VLAN de gestão 10.1.99.0/27.
- Encapsulamento Trunk (N1-SW1.txt): acrescentado switchport trunk encapsulation dot1q antes de switchport mode trunk na porta Gi1/0/2 do Catalyst 3650.
- Marcadores de segredos: substituídos os marcadores por identificadores de laboratório (KEY_IPSEC_N1_LAB a KEY_IPSEC_N4_LAB), a trocar localmente no Packet Tracer sem publicar chaves reais no GitHub.

## 2. Notas técnicas para o João (suporte aos testes TA-01 a TA-11)

1. Ausência de NAT em N1-FW1.txt: intencional. Todo o NAT (PAT de saída OBJ-PRIVADA e NAT estático da Extranet OBJ-EXTRANET) está centralizado em CENTRAL-FW1.txt.
2. Configurações gráficas (GUI) fora dos .txt: os SSIDs EMPRESA-N1 a EMPRESA-N4 com WPA2-PSK nos APs (TA-04), os oito pools DHCP (TA-03, TA-04) e os registos DNS (TA-08, TA-09) são configurados diretamente na GUI do Packet Tracer.
3. AAA e RADIUS (TA-09): os switches L3 ainda não têm o bloco aaa new-model nos .txt base para não bloquear o acesso antes de validar a conectividade IP; aplicar apenas na fase final com username admin privilege 15 secret PASSWORD_LAB e radius-server host 10.0.30.12 key KEY_RADIUS_LAB.
4. Replicação para nós 2, 3 e 4: ao adaptar N1-FW1.txt, N1-SW1.txt e N1-SW2.txt, ajustar o número do nó, o IP da interface WAN e a sub-rede de gestão 10.<N>.99.0/27 nas ACLs BLOQUEIA-GESTAO e FROM-TUNNEL.

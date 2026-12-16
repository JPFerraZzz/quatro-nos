# Plano de Testes de Aceitação

**Autor:** Duarte Sousa (Analista e Arquiteto)
**Versão:** 2.0
**Data:** 15/12/2026
**Estado:** planeado; **nenhum teste foi ainda executado no Packet Tracer**.

## 1. Objetivo e critérios de aprovação

Validar no ambiente simulado (Cisco Packet Tracer 9.0.0) que a implementação cumpre os requisitos funcionais do enunciado (RF1 a RF5), os requisitos funcionais derivados (RFD-01 a RFD-06) e os requisitos não funcionais (RNF-01 a RNF-04) definidos na especificação de requisitos v2.0. Um teste só é considerado **PASSOU** após execução real e recolha da respetiva evidência (saída de comando ou captura de ecrã). Os testes que dependem de configuração ainda não incluída nos ficheiros .txt atuais do pacote estão assinalados como **Depende de configuração a acrescentar**.

## 2. Matriz de testes de aceitação

| ID | Requisito | Equipamentos envolvidos | Procedimento de teste | Resultado esperado | Estado |
|---|---|---|---|---|---|
| **TA-01** | RF1, RF4, RNF-01 | N1-FW1 a N4-FW1, CENTRAL-FW1 | Gerar tráfego entre um host de cada nó e o servidor central (10.0.30.13); executar show crypto ikev1 sa e show crypto ipsec sa nas firewalls. | Associações IKEv1 e IPsec ativas; contadores de pacotes encapsulados e descapsulados a incrementar. | Por testar |
| **TA-02** | RF1 | N1-PC1, N2-PC1, N3-PC1, N4-PC1, CENTRAL-FW1 | Executar ping entre hosts de nós distintos e enviar PDU em Simulation mode de N1-PC1 para N2-PC1. | Resposta ICMP bem-sucedida; em Simulation mode, o pacote atravessa obrigatoriamente CENTRAL-FW1. | Por testar |
| **TA-03** | RF2, RF3 | N1-PC1 a N4-PC1, CENTRAL-SRV-DHCP | Nos PCs cablados dos 4 nós, executar ipconfig /renew e ipconfig. | Atribuição automática de IP no intervalo 10.N.10.11 a 10.N.10.254, máscara /24, gateway 10.N.10.1 e DNS 10.0.30.10. | Por testar |
| **TA-04** | RF2, RF3 | N1-TAB1 a N4-TAB1, N1-AP1 a N4-AP1, CENTRAL-SRV-DHCP | Associar cada tablet ao SSID EMPRESA-N<n> (WPA2-PSK) e renovar DHCP. | Atribuição automática de IP no intervalo 10.N.20.11 a 10.N.20.254, máscara /24, gateway 10.N.20.1 e DNS 10.0.30.10. | Depende de configuração a acrescentar |
| **TA-05** | RFD-01 | N1-PC1, N1-TAB1, N1-SW1, N2-SW1 | Executar ping 10.1.99.1 (gestão local) e ping 10.2.99.1 (gestão remota) a partir de hosts de utilizador. | Sem resposta (bloqueio pelas ACLs BLOQUEIA-GESTAO nos switches L3 e FROM-NODES na firewall central). | Por testar |
| **TA-06** | RF5, RFD-02 | N1-PC1 a N4-PC1, CENTRAL-FW1, INET-SRV | Executar ping 198.51.100.10 e abrir http://198.51.100.10 no browser; verificar show xlate em CENTRAL-FW1. | Acesso bem-sucedido à Internet simulada com tradução PAT para o endereço exterior 203.0.113.2. | Por testar |
| **TA-07** | RFD-03 | Documentação (requisitos.md) | Rever a secção de estudo de ligação à Internet no relatório de requisitos. | Comparação documentada entre as opções de acesso dos operadores e justificação técnica da solução adotada. | Por documentar |
| **TA-08** | RFD-04 | N1-PC1, INET-PC1, CENTRAL-SRV-INTRA, CENTRAL-SRV-EXTRA | Abrir http://intranet.empresa.lan a partir de N1-PC1; abrir http://203.0.113.2 a partir de INET-PC1; testar ping 10.0.30.10 a partir de CENTRAL-SRV-EXTRA. | Intranet acessível internamente; Extranet acessível externamente via NAT estático; DMZ impedida de iniciar tráfego para a VLAN 30. | Por testar |
| **TA-09** | RFD-05 | N1-PC1, CENTRAL-SRV-DNS, CENTRAL-SRV-DC, N1-SW1 | Executar nslookup dc.empresa.lan e ping dc.empresa.lan em N1-PC1; testar login administrativo no N1-SW1 via RADIUS (10.0.30.12). | Resolução DNS correta e autenticação centralizada funcional com fallback local validado. | Depende de configuração a acrescentar |
| **TA-10** | RNF-03 | CENTRAL-FW1, CENTRAL-SW1, N1-FW1, N1-SW1 | Executar show ip route nos switches L3 e show route nas firewalls. | Tabelas de encaminhamento sem sobreposição de sub-redes e com sumarização 10.N.0.0/16 por nó. | Por testar |
| **TA-11** | RNF-02, RNF-04 | Topologia / Switches | Verificar estado de encaminhamento dinâmico/redundância e acesso de gestão remota (SSH) conforme escopo aprovado. | Comportamento registado e coerente com o âmbito definido para a entrega. | Depende de configuração a acrescentar |

# Glossário de Termos

* **Projeto:** Quatro Nós (Laboratório de Redes, Grupo 3, ISPGAYA 2026/2027)
* **Versão:** 1.0
* **Data:** 2026-12-17
* **Autores:** Gonçalo Moura (lista de termos), redação final João Ferraz
* **Estado:** Entregue (2ª milestone)

## Histórico de Versões

| Versão | Data | Autor | Descrição |
| :--- | :--- | :--- | :--- |
| 1.0 | 2026-12-17 | Gonçalo Moura (lista de termos), redação final João Ferraz | Criação do glossário de termos técnicos do projeto para a 2ª milestone (formatação segundo `relatorios/modelo-documento.md` por Pedro Lopes). |

## Índice

1. Objetivo
2. Glossário de Termos
3. Referências

## 1. Objetivo

Reunir e definir os principais termos técnicos, protocolos e conceitos utilizados na arquitetura, implementação e documentação do projeto Quatro Nós (Laboratório de Redes, Grupo 3, ISPGAYA 2026/2027).

## 2. Glossário de Termos

| Termo | Definição |
| :--- | :--- |
| **AAA** | Autenticação, autorização e contabilização de acessos. No projeto, o servidor CENTRAL-SRV-DC (10.0.30.12) autentica o acesso administrativo aos switches, com contingência local. |
| **ACL** | Lista de regras que permite ou bloqueia tráfego por origem, destino e protocolo. A DMZ-IN isola a DMZ. |
| **AP** | Ponto de acesso Wi-Fi que liga dispositivos sem fios à rede cablada. |
| **ASA** | Família de firewalls da Cisco, usada em cada nó e no central. |
| **Broadcast** | Mensagem enviada a todos os dispositivos do mesmo segmento de rede. |
| **DHCP** | Serviço que atribui endereços IP automaticamente. O servidor central é o CENTRAL-SRV-DHCP (10.0.30.11) e os switches encaminham os pedidos com `ip helper-address`. |
| **DMZ** | Zona isolada da rede interna onde ficam os serviços expostos ao exterior (VLAN 40, 10.0.40.0/24). |
| **DNS** | Serviço que traduz nomes em endereços IP. O CENTRAL-SRV-DNS (10.0.30.10) serve o domínio `empresa.lan`. |
| **Extranet** | Serviço da empresa acessível a parceiros externos de forma controlada. No projeto fica na DMZ. |
| **Firewall** | Equipamento que filtra o tráfego entre redes segundo regras. |
| **Gateway** | Endereço do equipamento que encaminha o tráfego de uma rede para as outras (por exemplo 10.N.10.1). |
| **Hub-and-spoke** | Topologia em que os nós remotos só se ligam ao nó central, que encaminha o tráfego entre eles. |
| **Intranet** | Serviços internos da empresa, acessíveis só pela rede interna (CENTRAL-SRV-INTRA, 10.0.30.13). |
| **IPsec** | Conjunto de protocolos que cifra e autentica tráfego IP, usado nas VPN entre os nós e o central. |
| **Máscara de sub-rede** | Indica que parte do endereço IP identifica a rede e que parte identifica o dispositivo. |
| **NAT** | Tradução de endereços IP privados em endereços públicos. |
| **/n (notação CIDR)** | Número de bits da máscara. Por exemplo, /24 equivale a 255.255.255.0. |
| **PAT** | NAT com tradução de portas, que permite a muitos dispositivos partilharem um só endereço público (203.0.113.2 no projeto). |
| **PoE** | Alimentação elétrica pelo cabo de rede, usada nos pontos de acesso. |
| **SLA** | Acordo que define o nível de serviço garantido por um fornecedor, como disponibilidade e tempo de resposta. Nas ligações empresariais consultadas, preço e SLA ficaram "sob consulta". |
| **SSH** | Acesso remoto seguro, por linha de comandos e cifrado, aos equipamentos de rede. |
| **SVI** | Interface virtual de um switch de camada 3 que serve de gateway a uma VLAN. |
| **Trunk** | Ligação de rede que permite transportar tráfego de várias VLANs através de uma única ligação física, utilizando o protocolo IEEE 802.1Q. No projeto, o switch Cisco Catalyst 2960 transporta as VLANs 10, 20 e 99. |
| **VLAN** | Rede lógica separada dentro do mesmo switch. No projeto, a VLAN 10 é o cabo, a 20 o Wi-Fi e a 99 a gestão. |
| **VPN** | Ligação cifrada entre redes através de uma rede pública. |
| **Wi-Fi** | Rede sem fios segundo a norma IEEE 802.11. No projeto, o SSID `EMPRESA-N<n>` usa WPA2. |

## 3. Referências

* Modelo de documentação standard: `relatorios/modelo-documento.md`
* Relatório de especificação de requisitos: `relatorios/requisitos-v2.md`
* Plano de endereçamento: `relatorios/enderecamento-v2.md`
* Repositório oficial do projeto: https://github.com/JPFerraZzz/quatro-nos
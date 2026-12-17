# Relatório de Testes de Aceitação

* **Autores:** Duarte Sousa (Analista e Arquiteto) e João Ferraz (Técnico)
* **Data:** 2026-12-17
* **Versão:** 3.2
* **Estado:** Atualizado com os resultados de `relatorios/resultados-testes.md` (P-01 a P-35)

## Histórico de versões

| Versão | Data | Autor | Descrição das alterações |
| :--- | :--- | :--- | :--- |
| 1.0 | 2026-12-15 | Duarte Sousa | Versão inicial do plano de testes de aceitação (TA-01 a TA-11). |
| 2.0 | 2026-12-15 | Duarte Sousa | Alinhamento da numeração de requisitos e estados conforme o pacote Packet Tracer. |
| 2.1 | 2026-12-17 | Duarte Sousa | Adaptação ao formato padrão do documento. |
| 3.0 | 2026-12-17 | Duarte Sousa | Alteração do título para Relatório de Testes de Aceitação e adição da coluna Resultado. |
| 3.1 | 2026-12-17 | Duarte Sousa e João Ferraz | Definição de Duarte Sousa e João Ferraz como autores. |
| 3.2 | 2026-12-17 | Duarte Sousa e João Ferraz | Preenchimento da coluna Resultado com os dados de `relatorios/resultados-testes.md` (P-01 a P-35). |

## Índice

1. Objetivo e critérios de aprovação
2. Matriz de testes de aceitação e resultados (TA-01 a TA-11)
3. Referências

## 1. Objetivo e critérios de aprovação

Este relatório regista os testes de aceitação da rede no Cisco Packet Tracer 9.0.0 face aos requisitos definidos em `relatorios/requisitos-v2.md` (RF1 a RF5, RFD-01 a RFD-06 e RNF-01 a RNF-04), mantendo os identificadores TA-01 a TA-11 inalterados e refletindo os resultados publicados em `relatorios/resultados-testes.md` (P-01 a P-35).

## 2. Matriz de testes de aceitação e resultados (TA-01 a TA-11)

| ID | Requisito | Equipamentos envolvidos | Procedimento de teste | Resultado esperado | Resultado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TA-01 | RF1, RF4, RNF-01 | N1-FW1 a N4-FW1, CENTRAL-FW1 | Gerar tráfego entre um host de cada nó e o servidor central (10.0.30.13); verificar associações IKEv1 e IPsec e contadores nas firewalls. | Associações IKEv1 e IPsec ativas, com contadores de pacotes encapsulados e descapsulados a incrementar. | não executado (ASA e IPsec sem consola no MCP) |
| TA-02 | RF1 | N1-PC1, N2-PC1, N3-PC1, N4-PC1, CENTRAL-FW1 | Executar ping entre hosts de nós distintos e enviar PDU em Simulation mode de N1-PC1 para N2-PC1. | Resposta ICMP bem-sucedida; em Simulation mode, o pacote atravessa o nó central. | não executado (ASA e IPsec sem consola no MCP). Os nós 2 a 4 também não estão construídos |
| TA-03 | RF2, RF3 | N1-PC1 a N4-PC1, CENTRAL-SRV-DHCP | Nos PCs cablados dos 4 nós, executar ipconfig /renew e ipconfig. | Atribuição automática de IP no intervalo 10.N.10.11 a 10.N.10.254, máscara /24, gateway 10.N.10.1 e DNS 10.0.30.10. | falhou (P-26; sem ASA o nó 1 não chega ao central). Só o nó 1 foi testado. Nós 2 a 4 não construídos |
| TA-04 | RF2, RF3 | N1-TAB1 a N4-TAB1, N1-AP1 a N4-AP1, CENTRAL-SRV-DHCP | Associar cada tablet ao SSID EMPRESA-N<n> (WPA2-PSK) e renovar DHCP. | Atribuição automática de IP no intervalo 10.N.20.11 a 10.N.20.254, máscara /24, gateway 10.N.20.1 e DNS 10.0.30.10. | não executado. WPA2 por configurar (não é possível pelo MCP) e DHCP central sem caminho (P-27) |
| TA-05 | RFD-01 | N1-PC1, N1-TAB1, N1-SW1, N2-SW1 | Executar ping para endereços de gestão local (10.1.99.1) e remota (10.2.99.1) a partir de hosts de utilizador. | Tráfego bloqueado sem resposta para as VLANs de gestão. | não executado. Fora do âmbito desta ronda. N1-PC1 ficou sem IP (P-26) |
| TA-06 | RF5, RFD-02 | N1-PC1 a N4-PC1, CENTRAL-FW1, INET-SRV | Executar ping para 198.51.100.10 e aceder por HTTP a partir de hosts dos nós; verificar traduções na firewall central. | Acesso à Internet simulada funcional com tradução PAT para o endereço exterior 203.0.113.2. | não executado (ASA e IPsec sem consola no MCP) |
| TA-07 | RFD-03 | Documentação (relatorios/requisitos-v2.md) | Rever a secção de estudo de ligação à Internet no relatório de requisitos. | Comparação das opções dos operadores (com preços e SLA sob consulta) registada. | não executado. Teste documental, fora do âmbito desta ronda |
| TA-08 | RFD-04 | N1-PC1, INET-PC1, CENTRAL-SRV-INTRA, CENTRAL-SRV-EXTRA | Aceder à Intranet internamente, à Extranet a partir do exterior e testar bloqueio de origem na DMZ para a rede interna. | Intranet acessível internamente, Extranet acessível via NAT estático e DMZ impedida de iniciar ligação para a rede interna. | falhou (P-28, P-31, P-35). A ACL DMZ-IN bloqueia com a sessão aberta, mas o Packet Tracer não a guarda ao gravar e reabrir (a linha `ip access-group DMZ-IN in` do pacote está correta; problema do simulador, causa provável não confirmada). Intranet passa dentro do central. Extranet por NAT estático não testada (P-23) |
| TA-09 | RFD-05 | N1-PC1, CENTRAL-SRV-DNS, CENTRAL-SRV-DC, N1-SW1 | Testar resolução de nomes internos (nslookup / ping) e autenticação centralizada com contingência local. | Resolução DNS correta e autenticação funcional conforme configuração aplicada. | não executado (P-28). Só a resolução DNS no central passou. Autenticação por testar; a partir do N1-PC1 não há IP |
| TA-10 | RNF-03 | CENTRAL-FW1, CENTRAL-SW1, N1-FW1, N1-SW1 | Consultar tabelas de encaminhamento nos switches L3 e firewalls. | Prefixos sem sobreposição e blocos sumarizáveis por nó (10.N.0.0/16) e no central (10.0.0.0/16). | não executado. Fora do âmbito desta ronda; inclui as tabelas das ASA |
| TA-11 | RNF-02, RNF-04 | Topologia / Equipamentos de rede | Verificar encaminhamento dinâmico/redundância e acesso de gestão remota (SSH) conforme escopo aprovado. | Comportamento registado de acordo com o âmbito definido para a entrega. | não executado. Fora do âmbito desta ronda |

## 3. Referências

* Especificação de requisitos: `relatorios/requisitos-v2.md`.
* Plano de endereçamento: `relatorios/enderecamento-v2.md`.
* Resultados dos testes publicados pelo João: `relatorios/resultados-testes.md`.

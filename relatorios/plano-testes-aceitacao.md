# Plano de Testes de Aceitação

* **Autor:** Duarte Sousa (Analista e Arquiteto)
* **Data:** 2026-12-17
* **Versão:** 2.1
* **Estado:** Planeado para a 2.ª milestone; nenhum teste foi ainda executado no Packet Tracer

## Histórico de versões

| Versão | Data | Autor | Descrição das alterações |
| :--- | :--- | :--- | :--- |
| 1.0 | 2026-12-15 | Duarte Sousa | Versão inicial do plano de testes de aceitação (TA-01 a TA-11). |
| 2.0 | 2026-12-15 | Duarte Sousa | Alinhamento da numeração de requisitos (RF1 a RF5, RFD-01 a RFD-06, RNF-01 a RNF-04) e estados conforme o pacote Packet Tracer. |
| 2.1 | 2026-12-17 | Duarte Sousa | Adaptação ao formato padrão (data AAAA-MM-DD, histórico de versões, índice, numeração de secções e referências). |

## Índice

1. Objetivo e critérios de aprovação
2. Rastreabilidade e estados de execução
3. Matriz de testes de aceitação (TA-01 a TA-11)
4. Fecho do relatório de testes após execução
5. Referências

## 1. Objetivo e critérios de aprovação

Este documento define os testes de aceitação da rede no Cisco Packet Tracer 9.0.0 face aos requisitos funcionais do enunciado (RF1 a RF5), aos requisitos funcionais derivados (RFD-01 a RFD-06) e aos requisitos não funcionais (RNF-01 a RNF-04).

Um caso de teste só pode ser considerado concluído com sucesso após execução real no Packet Tracer e registo da respetiva evidência (saída de comandos ou capturas de ecrã). Os testes que dependem de configurações ainda não presentes nos ficheiros .txt base do pacote encontram-se assinalados como "Depende de configuração a acrescentar".

## 2. Rastreabilidade e estados de execução

* **Por testar:** caso de teste definido e com base de configuração prevista no pacote, mas ainda sem execução registada.
* **Por documentar:** caso de teste dependente de conteúdo documental ainda não concluído (caso do TA-07, pendente dos dados do Diogo).
* **Depende de configuração a acrescentar:** caso de teste que exige comandos ou definições adicionais que ainda não constam na base atual dos ficheiros .txt.
* **Passou / Falhou:** estados reservados exclusivamente para o registo após execução real na consola ou GUI do Packet Tracer.

## 3. Matriz de testes de aceitação (TA-01 a TA-11)

| ID | Requisito | Equipamentos envolvidos | Procedimento de teste | Resultado esperado | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TA-01 | RF1, RF4, RNF-01 | N1-FW1 a N4-FW1, CENTRAL-FW1 | Gerar tráfego entre um host de cada nó e o servidor central (10.0.30.13); verificar associações IKEv1 e IPsec e contadores nas firewalls. | Associações IKEv1 e IPsec ativas, com contadores de pacotes encapsulados e descapsulados a incrementar. | Por testar |
| TA-02 | RF1 | N1-PC1, N2-PC1, N3-PC1, N4-PC1, CENTRAL-FW1 | Executar ping entre hosts de nós distintos e enviar PDU em Simulation mode de N1-PC1 para N2-PC1. | Resposta ICMP bem-sucedida; em Simulation mode, o pacote atravessa o nó central. | Por testar |
| TA-03 | RF2, RF3 | N1-PC1 a N4-PC1, CENTRAL-SRV-DHCP | Nos PCs cablados dos 4 nós, executar ipconfig /renew e ipconfig. | Atribuição automática de IP no intervalo 10.N.10.11 a 10.N.10.254, máscara /24, gateway 10.N.10.1 e DNS 10.0.30.10. | Por testar |
| TA-04 | RF2, RF3 | N1-TAB1 a N4-TAB1, N1-AP1 a N4-AP1, CENTRAL-SRV-DHCP | Associar cada tablet ao SSID EMPRESA-N<n> (WPA2-PSK) e renovar DHCP. | Atribuição automática de IP no intervalo 10.N.20.11 a 10.N.20.254, máscara /24, gateway 10.N.20.1 e DNS 10.0.30.10. | Depende de configuração a acrescentar |
| TA-05 | RFD-01 | N1-PC1, N1-TAB1, N1-SW1, N2-SW1 | Executar ping para endereços de gestão local (10.1.99.1) e remota (10.2.99.1) a partir de hosts de utilizador. | Tráfego bloqueado sem resposta para as VLANs de gestão. | Por testar |
| TA-06 | RF5, RFD-02 | N1-PC1 a N4-PC1, CENTRAL-FW1, INET-SRV | Executar ping para 198.51.100.10 e aceder por HTTP a partir de hosts dos nós; verificar traduções na firewall central. | Acesso à Internet simulada funcional com tradução PAT para o endereço exterior 203.0.113.2. | Por testar |
| TA-07 | RFD-03 | Documentação (relatorios/requisitos.md) | Rever a secção de estudo de ligação à Internet no relatório de requisitos com os dados dos operadores (MEO, Vodafone, NOS). | Comparação das três opções (com preços e SLA numérico sob consulta) e justificação da escolha registadas. | Por documentar |
| TA-08 | RFD-04 | N1-PC1, INET-PC1, CENTRAL-SRV-INTRA, CENTRAL-SRV-EXTRA | Aceder à Intranet internamente, à Extranet a partir do exterior e testar bloqueio de origem na DMZ para a rede interna. | Intranet acessível internamente, Extranet acessível via NAT estático e DMZ impedida de iniciar ligação para a rede interna. | Por testar |
| TA-09 | RFD-05 | N1-PC1, CENTRAL-SRV-DNS, CENTRAL-SRV-DC, N1-SW1 | Testar resolução de nomes internos (nslookup / ping) e autenticação centralizada com contingência local. | Resolução DNS correta e autenticação funcional conforme configuração aplicada. | Depende de configuração a acrescentar |
| TA-10 | RNF-03 | CENTRAL-FW1, CENTRAL-SW1, N1-FW1, N1-SW1 | Consultar tabelas de encaminhamento nos switches L3 e firewalls. | Prefixos sem sobreposição e blocos sumarizáveis por nó (10.N.0.0/16) e no central (10.0.0.0/16). | Por testar |
| TA-11 | RNF-02, RNF-04 | Topologia / Equipamentos de rede | Verificar encaminhamento dinâmico/redundância e acesso de gestão remota (SSH) conforme escopo aprovado. | Comportamento registado de acordo com o âmbito definido para a entrega. | Depende de configuração a acrescentar |

## 4. Fecho do relatório de testes após execução

Assim que o João concluir a execução dos casos de teste no Packet Tracer, este plano serve de base para o relatório final de testes de aceitação, substituindo o estado de cada linha por "Passou" ou "Falhou", anexando as evidências recolhidas e registando eventuais não conformidades ou correções aplicadas.

## 5. Referências

* Especificação de requisitos: relatorios/requisitos.md (versão 2.0).
* Plano de endereçamento: relatorios/enderecamento-v2.md (versão 2.0).
* Notas de revisão do pacote Packet Tracer: packet-tracer/pacote/alteracoes-do-duarte.md.
* Plano do projeto: Plano_GANTT_WBS.pdf e Relatorio_Performance_I.pdf (Grupo 3).

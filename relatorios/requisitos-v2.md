# Relatório de Especificação de Requisitos

* **Autor:** Duarte Sousa (Analista e Arquiteto)
* **Data:** 2026-12-17
* **Versão:** 2.0
* **Estado:** Consolidado para a 2.ª milestone (pendente dos dados do Diogo no estudo de ligação à Internet e de confirmação docente de termos em aberto)

## Histórico de versões

| Versão | Data | Autor | Descrição das alterações |
| :--- | :--- | :--- | :--- |
| 1.0 | 2026-11-11 | Duarte Sousa | Versão inicial com requisitos funcionais e não funcionais base. |
| 2.0 | 2026-12-17 | Duarte Sousa | Alinhamento da numeração (RF1 a RF5, RFD-01 a RFD-06, RNF-01 a RNF-04), inclusão da estrutura do estudo de ligação à Internet e secções padrão do documento. |

## Índice

1. Objetivo e âmbito
2. Rastreabilidade com o enunciado oficial
3. Requisitos funcionais do enunciado (RF1 a RF5)
4. Requisitos funcionais derivados (RFD-01 a RFD-06)
5. Requisitos não funcionais (RNF-01 a RNF-04)
6. Estudo da ligação à Internet e serviços partilhados
7. Pressupostos, limitações e pontos em aberto
8. Referências

## 1. Objetivo e âmbito

Este documento especifica os requisitos da rede empresarial multi-site (quatro nós remotos e um nó central) desenvolvida no Cisco Packet Tracer 9.0.0 pelo Grupo 3 no âmbito da unidade curricular de Laboratório de Redes (ISPGAYA, ano letivo 2026/2027).

## 2. Rastreabilidade com o enunciado oficial

O enunciado do projeto estabelece cinco requisitos funcionais principais. Para garantir rastreabilidade direta com o plano de testes de aceitação, este documento mantém `RF1` a `RF5` correspondentes ao enunciado e separa os requisitos detalhados ou complementares em `RFD-01` a `RFD-06` e os requisitos não funcionais em `RNF-01` a `RNF-04`.

## 3. Requisitos funcionais do enunciado (RF1 a RF5)

| Código | Requisito | Critério de aceitação |
| :--- | :--- | :--- |
| RF1 | Interligar os quatro nós ao nó central em rede. | Um host de cada nó comunica com hosts dos outros três nós e do nó central; em Simulation mode, o tráfego inter-nós passa pelo nó central. |
| RF2 | Suportar 350 equipamentos geridos por nó, com margem de crescimento. | O plano de endereçamento assegura pelo menos 350 hosts por nó e margem mínima de 25%, com atribuição DHCP verificada num host representativo. |
| RF3 | Disponibilizar rede cablada e rede Wi-Fi em cada nó. | Dispositivos cablados e dispositivos Wi-Fi de cada nó obtêm endereço na respetiva VLAN e alcançam o nó central. |
| RF4 | Disponibilizar firewall em cada nó ligada ao nó central. | Cada nó dispõe de firewall com interfaces interna e externa, ligação ao nó central e controlo de tráfego/segmentação. |
| RF5 | Disponibilizar nó central com firewall, servidores e saída para a Internet. | Os serviços centrais são acessíveis a partir dos quatro nós e o tráfego de saída para a Internet simulada passa pelo nó central. |

## 4. Requisitos funcionais derivados (RFD-01 a RFD-06)

| Código | Requisito derivado | Critério de aceitação |
| :--- | :--- | :--- |
| RFD-01 | Isolamento das VLANs de gestão face às redes de utilizadores. | Hosts das redes cablada e Wi-Fi não alcançam endereços das VLANs de gestão locais ou remotas. |
| RFD-02 | Tradução de endereços para saída de rede privada e publicação de serviços em DMZ. | Saída para a Internet simulada com PAT no nó central e acesso externo à Extranet na DMZ via NAT estático. |
| RFD-03 | Estudo comparativo de ligação à Internet para a empresa. | Comparação documentada das opções dos operadores (MEO Fibra@Web, Vodafone Net Premium e NOS Empresas) com justificação da escolha. |
| RFD-04 | Serviços de Intranet, Extranet em DMZ e articulação com SharePoint ou Google Drive. | Intranet acessível internamente, Extranet isolada na DMZ e enquadramento documental da utilização de SharePoint ou Google Drive. |
| RFD-05 | Domínio representativo, resolução DNS interna e autenticação centralizada. | Resolução de nomes internos e demonstração de autenticação centralizada com contingência local. |
| RFD-06 | Planeamento e registo de testes da solução. | Existência de casos de teste associados aos requisitos e registo dos respetivos resultados (passou, falhou ou pendente). |

## 5. Requisitos não funcionais (RNF-01 a RNF-04)

| Código | Requisito não funcional | Critério de aceitação |
| :--- | :--- | :--- |
| RNF-01 | Proteção do tráfego entre nós e nó central por VPN IPsec. | Túneis IPsec ativos entre as firewalls dos nós e a firewall central, com encapsulamento e desencapsulamento verificados. |
| RNF-02 | Encaminhamento dinâmico e redundância. | Comportamento de encaminhamento e recuperação perante falha registado e testado conforme o âmbito definido. |
| RNF-03 | Endereçamento sem sobreposições e sumarizável. | Prefixos distintos sem sobreposição e blocos sumarizáveis por nó (10.N.0.0/16) e no nó central (10.0.0.0/16). |
| RNF-04 | Gestão segura dos equipamentos de rede. | Acesso administrativo protegido (SSH a partir da rede de gestão), sujeito a confirmação de configuração nos equipamentos. |

## 6. Estudo da ligação à Internet e serviços partilhados

### 6.1 Comparação de ligações de operadores (RFD-03)

O estudo compara três ofertas empresariais indicadas pelo levantamento de equipamentos: MEO Fibra@Web, Vodafone Net Premium e NOS Empresas.

| Operador / Oferta | IP fixo | Tipo de apoio | Preço | SLA numérico | Página / Fonte indicada |
| :--- | :--- | :--- | :--- | :--- | :--- |
| MEO Fibra@Web | [A preencher com dados do Diogo] | [A preencher com dados do Diogo] | Sob consulta | Sob consulta | [A inserir URL indicado pelo Diogo] |
| Vodafone Net Premium | [A preencher com dados do Diogo] | [A preencher com dados do Diogo] | Sob consulta | Sob consulta | [A inserir URL indicado pelo Diogo] |
| NOS Empresas | [A preencher com dados do Diogo] | [A preencher com dados do Diogo] | Sob consulta | Sob consulta | [A inserir URL indicado pelo Diogo] |

Justificação da escolha: [A preencher com a justificação técnica final após inserir os detalhes do Diogo, mantendo a coerência com o enlace simulado 203.0.113.0/30 e com os requisitos de VPN e publicação de serviços].

### 6.2 Intranet, Extranet e plataformas cloud (RFD-04)

A Intranet interna reside na rede de servidores do nó central para acesso a partir dos nós internos, enquanto a Extranet fica isolada na DMZ com acesso externo controlado. O enquadramento de SharePoint ou Google Drive complementa a partilha documental e colaboração da organização, distinguindo o que é simulado no Packet Tracer do que é documentado a nível arquitetural.

## 7. Pressupostos, limitações e pontos em aberto

* O Cisco Packet Tracer não dispõe de um servidor Active Directory completo nem de serviços cloud reais de SharePoint ou Google Drive, pelo que esses componentes são representados por serviços simulados ou documentados.
* Os preços e o SLA numérico das ligações dos operadores constam como sob consulta até confirmação oficial junto de cada operador.
* A unidade USB física (PEN) foi confirmada como suporte de entrega da documentação.
* Mantêm-se pendentes de confirmação formal com o docente os termos e critérios exatos associados a Modelos de BI, interfaces gráficos, processo de instalação Easy-to-use e formato standard dos documentos.

## 8. Referências

* Enunciado da unidade curricular: ISPGAYA, Projeto de Redes de Computadores (Laboratório de Redes, 2026/2027).
* Plano de gestão do projeto: Plano_GANTT_WBS.pdf e Relatorio_Performance_I.pdf (Grupo 3).
* Plano de endereçamento: relatorios/enderecamento-v2.md.
* Levantamento de ligações e equipamentos: entrega do Diogo Tavares (2026-12-15, 18:21) e relatorios/PEN-indice.md.

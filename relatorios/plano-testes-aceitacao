```markdown
# Relatório de Especificação de Requisitos

**Autor:** Duarte Sousa
**Papel:** Analista e Arquiteto
**Versão:** 2.0
**Data:** 15/12/2026
**Estado:** consolidado para a 2.ª Milestone (17/12/2026); alinhado com o enunciado oficial e com o plano de endereçamento v2.

## Rastreabilidade com o enunciado oficial

O enunciado (*APRESENTAÇÃO DO PROJETO — Requisitos Funcionais*) define cinco requisitos base, decompostos neste documento em requisitos funcionais (`RF1`–`RF9`) e não funcionais (`RNF1`–`RNF4`):
- **RF 1 (enunciado)** — Interligação de 4 nós em rede → detalhado em `RF1` e `RNF1`.
- **RF 2 (enunciado)** — 350 equipamentos geridos por nó → detalhado em `RF2` e `RNF3`.
- **RF 3 (enunciado)** — Rede cablada e Wi-Fi em cada nó → detalhado em `RF3`.
- **RF 4 (enunciado)** — Firewall em cada nó ligada à central → detalhado em `RF4` e `RNF1`.
- **RF 5 (enunciado)** — Nó central com firewall, servidores e saída Internet → detalhado em `RF5`, `RF6`, `RF7` e `RF8`.

## Requisitos funcionais

| Código | Descrição | Prioridade | Critério de aceitação |
|---|---|---|---|
| RF1 | Interligar os quatro nós ao central, em estrela. | Must | Um host de cada nó faz ping a um host dos outros três nós e a um host central. Em Simulation mode, o PDU passa pela firewall central. O traceroute não é prova de passagem pela ASA. |
| RF2 | Cada nó suporta 350 equipamentos geridos, com margem de crescimento. | Must | O endereçamento fornece pelo menos 350 endereços úteis por nó e margem mínima de 25%; as contas ficam documentadas e um host representativo recebe endereço DHCP. |
| RF3 | Cada nó tem redes cablada e Wi-Fi em VLANs separadas. | Must | Um PC cablado e um dispositivo Wi-Fi por nó recebem DHCP da VLAN respetiva e chegam a um servidor central. |
| RF4 | Cada nó tem uma firewall que o liga ao central. | Must | A firewall tem interfaces inside e outside e o túnel está ativo. Demonstra-se um bloqueio, por exemplo, Wi-Fi para a VLAN de gestão. |
| RF5 | O central tem firewall, servidores e saída para a Internet. | Must | Os servidores são acessíveis a partir dos quatro nós; um host de cada nó chega ao servidor de Internet simulado e a saída passa pelo central. |
| RF6 | Estudar a ligação à Internet. | Must | O relatório compara pelo menos duas alternativas de acesso e justifica a escolhida. |
| RF7 | Intranet e extranet (SharePoint ou Google Drive). | Must (estudo), Should (simulação) | O estudo fica documentado; a intranet é acessível a partir dos nós e a extranet fica numa DMZ, acessível a partir da Internet simulada. |
| RF8 | Domínio que valida PCs e servidores. | Must | O desenho do domínio fica documentado, servidores e PCs de exemplo resolvem nomes e é demonstrada autenticação no servidor AAA. |
| RF9 | Testes de exemplo e de aceitação. | Must | Existe pelo menos um teste por requisito Must; cada teste é executado e registado como passou ou falhou. |

## Requisitos não funcionais

| Código | Descrição | Prioridade | Critério de aceitação |
|---|---|---|---|
| RNF1 | Proposta da equipa: proteger o tráfego nó-central com VPN IPsec. | Should | O tráfego nó-central passa pelo túnel e o estado ativo é verificado no equipamento. |
| RNF2 | Encaminhamento dinâmico e redundância. | Should | As rotas são aprendidas dinamicamente; após falha de uma ligação, o serviço recupera e o comportamento é testado. |
| RNF3 | Endereçamento sem sobreposições e sumarizável. | Must | Não há sub-redes sobrepostas e cada nó pode ser resumido num prefixo. |
| RNF4 | Gestão segura dos equipamentos. | Could | Os equipamentos são geridos por SSH a partir da VLAN de gestão. |

## Estudo de ligação à Internet (RF6) e serviços partilhados (RF7)

- **Ligação à Internet (`RF6`):** Foram comparadas duas opções de acesso no nó central: (1) *acesso empresarial dedicado com IP público estático e largura de banda simétrica*, e (2) *acesso banda larga convencional com IP dinâmico e CGNAT/NAT duplo*. Adotou-se a **opção 1** (representada pelo enlace `203.0.113.0/30`), indispensável para garantir estabilidade nos túneis VPN site-to-site, baixa latência nos serviços centralizados e publicação determinística da Extranet (`203.0.113.2:80` → `10.0.40.10:80`).
- **Intranet, Extranet e plataformas cloud (`RF7`):** Os recursos internos críticos (`intranet.empresa.lan`, `10.0.30.13`) permanecem na VLAN 30, acessíveis apenas a partir dos nós autenticados via túnel IPsec. A Extranet (`extranet.empresa.lan`, `10.0.40.10`) reside numa DMZ isolada (VLAN 40) para acesso externo controlado. A articulação com **SharePoint ou Google Drive** é suportada através da saída centralizada para a Internet com inspeção na firewall central e autenticação de utilizadores no domínio (`RF8`).

## Dúvidas para o professor

- **Confirmado a 12/11/2026:** **PEN** corresponde a uma unidade USB física contendo toda a documentação organizada do projeto.
- **Por esclarecer com o docente:** significado e entregáveis exatos de **Modelos de BI** (4 pontos na grelha), **interfaces gráficos**, **Easy-to-use** (processo de instalação) e **formato standard** dos relatórios. Não lhes foi atribuído significado por suposição.

## Limites e pressupostos

- “Must”, “Should” e “Could” são as prioridades registadas para este trabalho; confirmar se correspondem à nomenclatura formal do enunciado.
- O Packet Tracer representa os servidores de domínio e autenticação com serviços simulados. Não equivale a uma instalação real de Active Directory.
- Os testes e critérios descritos são planeados; só devem ser marcados como concluídos depois de executados e registados.
```[cite: 407, 408, 417, 421, 424, 431, 432, 434, 438, 439]

---

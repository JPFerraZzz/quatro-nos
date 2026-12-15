# Validação Operacional da Conectividade e Segurança em Redes Empresariais Multi-Site Simuladas

* **Projeto:** Quatro Nós (Laboratório de Redes, Grupo 3, ISPGAYA 2026/2027)
* **Versão:** 0.1
* **Data:** 2026-12-15
* **Autores:** Pedro Lopes (Secretário); coautores do Grupo 3 (por confirmar)
* **Estado:** Rascunho
* **Milestone alvo:** Milestone final (2027-01-06, peso 2)
* **Local de publicação:** por confirmar (a validar com o docente)

## Histórico de Versões

| Versão | Data | Autor | Descrição |
| :--- | :--- | :--- | :--- |
| 0.1 | 2026-12-15 | Pedro Lopes (Secretário) | Criação do esboço inicial com foco em conectividade, testes de aceitação e testes de sobrevivência. |

## Índice

1. Resumo
2. Introdução
3. Enquadramento
4. Metodologia
5. Resultados
6. Discussão
7. Conclusão
8. Referências

## 1. Resumo

Este trabalho analisa a validação operacional de uma rede empresarial multi-site desenhada e simulada em Cisco Packet Tracer 9.0.0. A arquitetura integra quatro nós remotos, com 350 equipamentos cada, acesso por cabo e Wi-Fi e firewall dedicada por nó, interligados a um nó central equipado com firewall, servidores internos e saída para a internet. A investigação responde à questão: *Em que medida a validação por testes de aceitação e testes de sobrevivência em ambiente simulado garante a continuidade de serviço e a integridade da comunicação cifrada entre múltiplos nós empresariais?* Os resultados experimentais, métricas de convergência e taxas de aprovação de testes ficam marcados como por confirmar até à conclusão da simulação da 2ª milestone.

## 2. Introdução

Redes empresariais distribuídas exigem equilíbrio entre segmentação de tráfego, proteção perimetral e disponibilidade contínua dos serviços centrais. Na ausência de infraestrutura física dedicada, a simulação permite validar configurações antes da entrada em produção, mas requer critérios de verificação objetivos.

O presente relatório científico documenta o trabalho do Grupo 3 em Laboratório de Redes (ISPGAYA 2026/2027) sobre o projeto Quatro Nós. O objetivo principal é avaliar o grau de confiança operacional obtido através de duas baterias complementares de verificação: testes de aceitação e testes de sobrevivência.

**Pergunta de investigação:** Em que medida a validação por testes de aceitação e testes de sobrevivência em ambiente simulado garante a continuidade de serviço e a integridade da comunicação cifrada entre múltiplos nós empresariais?

O documento organiza-se da seguinte forma: a secção 3 apresenta o enquadramento técnico; a secção 4 detalha a metodologia de topologia e testes; a secção 5 reserva-se aos resultados obtidos; a secção 6 discute limitações e desvios; a secção 7 sintetiza as conclusões; e a secção 8 lista as referências verificadas.

## 3. Enquadramento

### 3.1. Segmentação de redes com VLANs

A norma IEEE 802.1Q define o funcionamento de redes em ponte e de redes locais virtuais (VLANs), permitindo separar logicamente domínios de difusão sobre a mesma infraestrutura física. Em cenários com 350 equipamentos por nó, a segmentação reduz tráfego desnecessário e delimita políticas de acesso entre grupos de utilizadores e serviços.

### 3.2. Filtragem perimetral e políticas de firewall

De acordo com a publicação NIST SP 800-41 Rev. 1, as firewalls controlam o fluxo de tráfego entre redes com diferentes níveis de confiança, devendo bloquear por omissão todo o tráfego de entrada e saída que não seja explicitamente autorizado. A validação destas políticas exige testes planeados sobre portas, protocolos e direção do tráfego.

### 3.3. Integridade e confidencialidade em túneis IPsec

A arquitetura de segurança IPsec, especificada na RFC 4301, protege o tráfego na camada de rede através de associações de segurança (SA) e dos protocolos ESP e AH. Em ligações entre nós remotos e o nó central, o modo túnel protege o pacote interno contra interceção e alteração em trânsito.

### 3.4. Simulação operacional em Cisco Packet Tracer

O Cisco Packet Tracer é uma ferramenta oficial da Cisco Networking Academy para modelação de topologias e diagnóstico de falhas de conectividade em ambiente virtual. A versão 9.0.0 serve de base experimental deste projeto, sendo necessário considerar o seu comportamento perante cenários de carga e falha face a equipamentos físicos.

## 4. Metodologia

### 4.1. Arquitetura simulada

A topologia de referência do projeto Quatro Nós compreende:

* **Quatro nós remotos:** 350 equipamentos por nó, conectividade por cabo e Wi-Fi, segmentação lógica em VLANs e firewall perimetral dedicada em cada nó.
* **Um nó central:** firewall central, servidores de suporte operacional e ligação de saída para a internet.
* **Interligação cifrada:** túneis IPsec entre os nós remotos e o nó central (parâmetros finais de cifra e políticas por confirmar após validação do pacote em `packet-tracer/pacote/`).
* **Plano de endereçamento e requisitos:** baseados em `relatorios/requisitos.md` e `relatorios/enderecamento-v1.md` (versões finais por confirmar).

### 4.2. Testes de aceitação

Os testes de aceitação verificam o cumprimento dos requisitos funcionais e de segurança em condições normais de operação, incluindo:

* Conectividade intra-VLAN e inter-VLAN autorizada em cada nó remoto (por confirmar).
* Bloqueio efetivo de tráfego não autorizado nas firewalls locais e central (por confirmar).
* Estabelecimento e cifragem de tráfego nos túneis IPsec entre nós remotos e nó central (por confirmar).
* Acesso dos utilizadores por cabo e Wi-Fi aos servidores centrais e à internet (por confirmar).

### 4.3. Testes de sobrevivência

Os testes de sobrevivência avaliam a continuidade de serviço perante falhas induzidas no simulador, tais como quedas de ligações, indisponibilidade de um nó ou interrupção de túneis (cenários exatos e critérios de recuperação por confirmar a partir do entregável *Testes de sobrevivência do projeto I*).

## 5. Resultados

### 5.1. Resultados dos testes de aceitação

Secção a preencher após execução dos testes em Cisco Packet Tracer 9.0.0 e consolidação do *Relatório de testes de aceitação* (valores por confirmar).

### 5.2. Resultados dos testes de sobrevivência

Secção a preencher com os dados recolhidos no entregável *Testes de sobrevivência do projeto I* (valores por confirmar).

### 5.3. Síntese de indicadores

| Indicador | Critério de validação | Resultado observado | Estado |
| :--- | :--- | :--- | :--- |
| Conectividade cabo e Wi-Fi nos 4 nós | Por confirmar | Por confirmar | Por confirmar |
| Aplicação de políticas de firewall | Por confirmar | Por confirmar | Por confirmar |
| Integridade e cifragem dos túneis IPsec | Por confirmar | Por confirmar | Por confirmar |
| Recuperação em testes de sobrevivência | Por confirmar | Por confirmar | Por confirmar |

## 6. Discussão

A discussão final será redigida após análise dos resultados da secção 5 (por confirmar), cobrindo três eixos:

1. Eficácia dos testes de aceitação na deteção precoce de erros de configuração em VLANs, ACLs e firewalls.
2. Impacto das falhas simuladas na continuidade de serviço e na renegociação dos túneis IPsec.
3. Limitações do ambiente Cisco Packet Tracer 9.0.0 face a redes empresariais reais de dimensão equivalente.

## 7. Conclusão

Secção a concluir após a recolha de resultados das milestones 2 e final (por confirmar). Deverá responder diretamente à pergunta de investigação, sintetizar o grau de garantia operacional alcançado e identificar melhorias futuras para a topologia Quatro Nós.

## 8. Referências

* Cisco Networking Academy. *What is Cisco Packet Tracer?*. Disponível em: https://www.netacad.com/cisco-packet-tracer
* IEEE Standards Association (2022). *IEEE Std 802.1Q-2022: Standard for Local and Metropolitan Area Networks - Bridges and Bridged Networks*. Disponível em: https://standards.ieee.org/standard/802_1Q-2022.html
* Kent, S., & Seo, K. (2005). *RFC 4301: Security Architecture for the Internet Protocol*. RFC Editor / IETF. Disponível em: https://www.rfc-editor.org/info/rfc4301/
* NIST (2009). *Special Publication 800-41 Revision 1: Guidelines on Firewalls and Firewall Policy*. National Institute of Standards and Technology. Disponível em: https://csrc.nist.gov/pubs/sp/800/41/r1/final
* Grupo 3 de Laboratório de Redes (ISPGAYA 2026/2027). *Repositório do projeto Quatro Nós*. Disponível em: https://github.com/JPFerraZzz/quatro-nos

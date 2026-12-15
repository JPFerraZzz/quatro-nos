# Notas do João sobre o pacote v1

**Autor:** João Ferraz (Técnico)
**Data:** 15/12/2026
**Estado:** erros encontrados na leitura. Ainda nada confirmado em execução no Packet Tracer. Os ficheiros do Duarte não foram alterados.

## Erros e lacunas no pacote

| # | Ficheiro | Problema | Como fica na execução |
|---|---|---|---|
| 1 | `N1-FW1.txt`, `CENTRAL-FW1.txt` | Não há `inspect icmp` nem `policy-map`. Sem isto, o ping de resposta é bloqueado na ASA. | Acrescentado pelo João nos blocos ASA (`blocos-asa-joao.md`). |
| 2 | `N1-FW1.txt` | Não há ACL na interface `outside`. O tráfego iniciado fora (nó 2, 3 ou 4 e servidores centrais para o nó 1) fica bloqueado, o que contradiz o RF1. | Acrescentado pelo João: ACL `OUTSIDE-IN`. |
| 3 | `N1-FW1.txt`, `CENTRAL-FW1.txt` | Os marcadores `<CHAVE-IPSEC-Nx>` não são comandos. | Nos blocos uso `PASSWORD_LAB`. Nunca vai chave real para o repositório. |
| 4 | `N1-SW1.txt` | `switchport mode trunk` na Gi1/0/2 pode ser rejeitado no 3650 sem `switchport trunk encapsulation dot1q` (o Duarte já o apontou). | Executo `switchport trunk encapsulation dot1q` antes do `mode trunk` se der erro. Registo o resultado. |
| 5 | `N1-FW1.txt` | A ACL cripto `permit ip 10.1.0.0 255.255.0.0 any` manda tudo para o túnel, incluindo a Internet. Coerente com a decisão D2, mas o nó fica isolado se o túnel cair. | Mantém-se. Fica como cenário do CS-01. |
| 6 | `README.md` | O catálogo do MCP anuncia as portas da ASA como Gi1/0 a Gi1/7. As reais são Gi1/1 a Gi1/8. | Confirmo no equipamento antes de colar (bloco A0). |
| 7 | `N1-SW1.txt` | O DHCP depende do túnel e do `ip helper-address 10.0.30.11`. O pool escolhido no servidor Server-PT pode não casar com o relay. | Testo primeiro sem IPsec. Se falhar, registo a causa. |
| 8 | `relatorios/plano-testes-aceitacao.md` | O conteúdo é o Relatório de Especificação de Requisitos v2, não um plano de testes. Não há IDs TA-xx. | Avisado pelo João ao Duarte. Uso IDs P-xx. |
| 9 | `alteracoes-do-duarte`, `enderecamento-v2.md`, `plano-testes-aceitacao.md`, `testes-sobrevivencia-1.md` | Têm cercas de código e marcas `[cite: ...]` coladas, e `alteracoes-do-duarte` não tem extensão. | Avisado pelo João ao Duarte. |

## Pontos por confirmar na execução

- A ASA 5506-X do PT 9.0.0 aceita `crypto ikev1`?
- A tradução estática `nat (inside,outside) static interface service tcp 80 80` funciona no PT?
- O tráfego nó a nó passa por dois túneis na ASA central?

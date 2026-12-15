# Blocos para colar nas ASA (nó 1 e central)

**Autor:** João Ferraz (Técnico)
**Data:** 15/12/2026
**Estado:** não testado. Base: `N1-FW1.txt` e `CENTRAL-FW1.txt` do Duarte.

Regras:
- Colar um bloco de cada vez, na CLI da ASA, em modo privilegiado. Colar a saída antes do bloco seguinte.
- Linhas marcadas `! JOAO` foram acrescentadas pelo João e não estavam no pacote.
- `PASSWORD_LAB` é um marcador. A chave é de laboratório. Nunca guardar chaves reais no repositório nem em capturas.
- Ordem: A0 (diagnóstico), B1 (nó 1), B2 (central), testes sem IPsec, C1 e C2 (IPsec).

## A0. Diagnóstico (só leitura), em N1-FW1 e CENTRAL-FW1

```
show version
show interface ip brief
show running-config policy-map
```

Serve para confirmar as portas reais (Gi1/1 a Gi1/8) e se já existe `global_policy`. Na N1-FW1 a CLI abriu em modo privilegiado (`ciscoasa#`) e o `enable` deu erro. Na CENTRAL-FW1 abriu em modo utilizador (`ciscoasa>`): é preciso `enable`, com Enter na password. Olhar para o prompt antes de colar. `show running-config service-policy` também não existe nesta versão.

Resultado em N1-FW1 (15/12/2026): ASA 9.6(1), portas Gi1/1 a Gi1/8 e Management1/1 confirmadas, `global_policy` existe com `inspect dns`, `ftp` e `tftp`, sem `inspect icmp`.

## B1. N1-FW1, base sem IPsec

```
configure terminal
hostname N1-FW1
interface GigabitEthernet1/1
 nameif outside
 security-level 0
 ip address 172.16.1.2 255.255.255.252
 no shutdown
interface GigabitEthernet1/2
 nameif inside
 security-level 100
 ip address 10.1.255.2 255.255.255.252
 no shutdown
route outside 0.0.0.0 0.0.0.0 172.16.1.1
route inside 10.1.0.0 255.255.0.0 10.1.255.1
! JOAO: tráfego dos outros nós e dos servidores centrais para o nó 1
access-list OUTSIDE-IN extended deny ip any 10.1.99.0 255.255.255.224
access-list OUTSIDE-IN extended permit ip 10.0.0.0 255.0.0.0 10.1.0.0 255.255.0.0
access-group OUTSIDE-IN in interface outside
! JOAO: inspeção de ICMP (a global_policy já existe na ASA 9.6(1) do PT)
policy-map global_policy
 class inspection_default
  inspect icmp
end
write memory
```

Verificar: `show interface ip brief`, `show route`, `show access-list OUTSIDE-IN`, `show running-config policy-map`.

## B2. CENTRAL-FW1, base sem IPsec

```
configure terminal
hostname CENTRAL-FW1
same-security-traffic permit inter-interface
interface GigabitEthernet1/1
 nameif WAN1
 security-level 10
 ip address 172.16.1.1 255.255.255.252
 no shutdown
interface GigabitEthernet1/2
 nameif WAN2
 security-level 10
 ip address 172.16.2.1 255.255.255.252
 no shutdown
interface GigabitEthernet1/3
 nameif WAN3
 security-level 10
 ip address 172.16.3.1 255.255.255.252
 no shutdown
interface GigabitEthernet1/4
 nameif WAN4
 security-level 10
 ip address 172.16.4.1 255.255.255.252
 no shutdown
interface GigabitEthernet1/5
 nameif outside
 security-level 0
 ip address 203.0.113.2 255.255.255.252
 no shutdown
interface GigabitEthernet1/6
 nameif inside
 security-level 100
 ip address 10.0.255.2 255.255.255.252
 no shutdown
route outside 0.0.0.0 0.0.0.0 203.0.113.1
route inside 10.0.0.0 255.255.0.0 10.0.255.1
route WAN1 10.1.0.0 255.255.0.0 172.16.1.2
route WAN2 10.2.0.0 255.255.0.0 172.16.2.2
route WAN3 10.3.0.0 255.255.0.0 172.16.3.2
route WAN4 10.4.0.0 255.255.0.0 172.16.4.2
object network OBJ-PRIVADA
 subnet 10.0.0.0 255.0.0.0
 nat (any,outside) dynamic interface
object network OBJ-EXTRANET
 host 10.0.40.10
 nat (inside,outside) static interface service tcp 80 80
access-list FROM-NODES extended deny ip any 10.0.99.0 255.255.255.224
access-list FROM-NODES extended deny ip any 10.1.99.0 255.255.255.224
access-list FROM-NODES extended deny ip any 10.2.99.0 255.255.255.224
access-list FROM-NODES extended deny ip any 10.3.99.0 255.255.255.224
access-list FROM-NODES extended deny ip any 10.4.99.0 255.255.255.224
access-list FROM-NODES extended permit ip 10.0.0.0 255.0.0.0 any
access-group FROM-NODES in interface WAN1
access-group FROM-NODES in interface WAN2
access-group FROM-NODES in interface WAN3
access-group FROM-NODES in interface WAN4
access-list FROM-OUTSIDE extended permit tcp any host 10.0.40.10 eq 80
access-group FROM-OUTSIDE in interface outside
! JOAO: inspeção de ICMP (a global_policy já existe na ASA 9.6(1) do PT)
policy-map global_policy
 class inspection_default
  inspect icmp
end
write memory
```

Verificar: `show interface ip brief`, `show route`, `show nat`, `show access-list`, `show running-config policy-map`.

## Testes sem IPsec (executar antes de C1 e C2)

- N1-SW1 a ping `10.1.255.2`, depois `10.0.30.1`.
- N1-PC1 a ping `10.0.30.13`, depois `198.51.100.10` (PAT). Na central: `show xlate`.

## C1. N1-FW1, IPsec IKEv1 (só depois de a conectividade sem IPsec passar)

```
configure terminal
crypto ikev1 policy 10
 authentication pre-share
 encryption aes
 hash sha
 group 2
 lifetime 86400
crypto ipsec ikev1 transform-set TS-EMPRESA esp-aes esp-sha-hmac
access-list VPN-CENTRAL extended permit ip 10.1.0.0 255.255.0.0 any
crypto map CMAP 10 match address VPN-CENTRAL
crypto map CMAP 10 set peer 172.16.1.1
crypto map CMAP 10 set ikev1 transform-set TS-EMPRESA
crypto map CMAP interface outside
crypto ikev1 enable outside
tunnel-group 172.16.1.1 type ipsec-l2l
tunnel-group 172.16.1.1 ipsec-attributes
 ikev1 pre-shared-key PASSWORD_LAB
end
write memory
```

## C2. CENTRAL-FW1, IPsec IKEv1 para o nó 1

```
configure terminal
no sysopt connection permit-vpn
crypto ikev1 policy 10
 authentication pre-share
 encryption aes
 hash sha
 group 2
 lifetime 86400
crypto ipsec ikev1 transform-set TS-EMPRESA esp-aes esp-sha-hmac
access-list VPN-N1 extended permit ip any 10.1.0.0 255.255.0.0
crypto map CMAP-W1 10 match address VPN-N1
crypto map CMAP-W1 10 set peer 172.16.1.2
crypto map CMAP-W1 10 set ikev1 transform-set TS-EMPRESA
crypto map CMAP-W1 interface WAN1
crypto ikev1 enable WAN1
tunnel-group 172.16.1.2 type ipsec-l2l
tunnel-group 172.16.1.2 ipsec-attributes
 ikev1 pre-shared-key PASSWORD_LAB
end
write memory
```

Verificar nas duas: `show crypto ikev1 sa`, `show crypto ipsec sa`. Gerar tráfego antes (ping do N1-PC1 a `10.0.30.13`).

## Switches (via MCP, não são blocos para colar)

Em `N1-SW1`, antes de `switchport mode trunk` na Gi1/0/2, se o IOS rejeitar o trunk:

```
interface GigabitEthernet1/0/2
 switchport trunk encapsulation dot1q
```

(acrescentado pelo João, só se der erro)

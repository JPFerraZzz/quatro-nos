```markdown
# Testes de Sobrevivência I — Guião e Registo

**Responsável pela execução:** João Ferraz (Técnico)
**Apoio / Arquitetura:** Duarte Sousa (Analista e Arquiteto)
**Prazo:** 17/12/2026 (2.ª Milestone)
**Estado:** planeado; **por executar no Packet Tracer**.

## Cenários de falha a testar

| ID | Cenário / Falha simulada | Impacto esperado | Critério de recuperação / mitigação | Resultado |
|---|---|---|---|---|
| **CS-01** | Desativar interface WAN (`Gi1/1`) em `N1-FW1` ou interromper o túnel IPsec com `CENTRAL-FW1`. | Nó 1 perde acesso a servidores centrais (`DNS`, `DHCP`, `DC`, `Intranet`), Internet e nós 2–4; clientes já com lease mantêm comunicação local intra-nó, mas novos pedidos DHCP centralizados falham. | Ao reativar a ligação e gerar tráfego, a negociação IKEv1/IPsec restabelece o túnel automaticamente. | Por executar |
| **CS-02** | Desligar `CENTRAL-SRV-DC` (`10.0.30.12`) e testar autenticação no `N1-SW1`. | Falha na autenticação primária via RADIUS após timeout. | O fallback local (`aaa authentication login default group radius local`) permite acesso administrativo de recuperação. | Por executar |
| **CS-03** | Desligar `CENTRAL-SRV-DNS` (`10.0.30.10`) e testar acesso a `intranet.empresa.lan` vs `10.0.30.13`. | Resolução de nomes falha (`nslookup` e URL por nome não resolvem). | Acesso direto por IP (`http://10.0.30.13`) mantém-se funcional. | Por executar |
| **CS-04** | Simular origem na DMZ (`CENTRAL-SRV-EXTRA`, `10.0.40.10`) a tentar iniciar ligação para `10.0.30.10` ou `10.0.99.1`. | Tráfego bloqueado na interface `Vlan40` e/ou na firewall central. | Isolamento da DMZ preservado sem acesso não autorizado a servidores internos ou gestão. | Por executar |
```[cite: 424, 425, 427, 430, 431, 434, 436]

---

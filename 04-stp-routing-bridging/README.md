# Lab 4 — Spanning Tree e interação entre routing e bridging

Este exercício junta encaminhamento de camada 3 (OSPF) e de camada 2 (STP) na mesma rede.
- **Equipamentos:** routers, switches de camada 2 e switch-routers (switches multicamada). Os switches são routers c3725 com o módulo NM-16ESW.
- **Objetivo:** controlar os dois níveis separadamente. Os custos OSPF decidem por que routers passa o tráfego, e o spanning tree decide por que switches passa dentro da LAN.

Os primeiros exercícios do guia (eleição da root bridge, custos de porta, aprendizagem de endereços MAC e análise de BPDUs) ficam todos refletidos aqui.

## Topologia

```mermaid
flowchart LR
    PC1[PC1] ---|"222.222.50.0/24"| SwR4[SwR4]
    SwR4 ---|"222.222.30.0/24"| R2[R2]
    R2 ---|"222.222.20.0/24"| R1["R1<br/>Lo0 222.222.60.100"]
    R1 ---|"222.222.10.0/24"| SwR3[SwR3]
    subgraph LAN ["LAN 222.222.40.0/24 (STP)"]
        SwR4 ---|"f1/0 — f1/2"| Sw1[Sw1]
        SwR4 ---|"f1/1 — f1/2"| Sw2[Sw2]
        Sw1 ---|"f1/0 — f1/1"| Sw2
        Sw1 ---|"f1/1 — f1/1"| SwR3
        Sw2 ---|"f1/0 — f1/0"| SwR3
    end
```

| Equipamento | Endereços | Função |
|---|---|---|
| R1 | 222.222.10.1, 222.222.20.1, Lo0 222.222.60.100 | Router OSPF |
| R2 | 222.222.20.2, 222.222.30.2 | Router OSPF |
| SwR3 | 222.222.10.3, Vlan1 222.222.40.3 | Switch-router (OSPF + STP) |
| SwR4 | 222.222.50.4, 222.222.30.4, Vlan1 222.222.40.4 | Switch-router, **root bridge** |
| Sw1 / Sw2 | Vlan1 222.222.40.1 / .2 (gateway 222.222.40.4) | Switches de camada 2 com IP de gestão |
| PC1 | 222.222.50.100 (gateway 222.222.50.4) | Host |

## Requisitos e solução

**1. R1-Lo0 → PC1 deve atravessar a LAN 222.222.40.0/24, mas PC1 → R1-Lo0 deve passar pelo R2.** Só se podiam alterar os custos das interfaces nessa LAN.
- No SwR4: `ip ospf cost 100` na Vlan1.
- O custo OSPF conta-se à saída. Por isso, o SwR4 passa a preferir o caminho pelo R2 para chegar a 222.222.60.0/24.
- O sentido contrário não é afetado: o SwR3 continua a sair pela LAN, com o custo baixo da sua Vlan1.

**2. O tráfego entre SwR4 e SwR3 na LAN deve passar pelo Sw1 e nunca pelo Sw2. O SwR4 deve ser a root bridge e o Sw2 deve ter todas as portas em blocking, exceto a root port.** Os custos de porta por omissão são 19 (Fast Ethernet).

| Configuração | Efeito |
|---|---|
| SwR4: `spanning-tree vlan 1 priority 32767` | Prioridade abaixo do valor por omissão, por isso o SwR4 é eleito root bridge |
| Sw2 f1/2: `spanning-tree cost 100` | O caminho direto do Sw2 para a raiz custa 100. A root port passa a ser a f1/1, via Sw1 (19 + 19 = 38), e a f1/2 fica em blocking |
| SwR3 f1/1: `spanning-tree cost 15` | O SwR3 chega à raiz via Sw1 com custo 34. No segmento Sw2–SwR3, o SwR3 (34) tem custo menor que o Sw2 (38) e fica com a porta designada. A f1/0 do Sw2 fica em blocking |

Spanning tree resultante:

```mermaid
flowchart TB
    SwR4["SwR4 (raiz)"] -->|"root port f1/2"| Sw1[Sw1]
    Sw1 -->|"root port f1/1"| SwR3[SwR3]
    Sw1 -->|"root port f1/1"| Sw2[Sw2]
    SwR4 -.-|"blocking (Sw2 f1/2)"| Sw2
    SwR3 -.-|"blocking (Sw2 f1/0)"| Sw2
```

**3. Sw1 e Sw2 devem responder a ping de qualquer equipamento.**
- Os switches de camada 2 comportam-se como hosts para o nível 3.
- Têm IP na interface Vlan1 e `ip default-gateway`.

Configurações: [`configs/`](configs/)

## Verificação

```
show spanning-tree brief          (root bridge, root ports, portas em blocking)
show ip route ospf
traceroute 222.222.60.100                         (no PC1: deve passar pelo R2)
ping 222.222.50.100 source 222.222.60.100         (no R1)
traceroute 222.222.50.100 source 222.222.60.100   (no R1: deve passar pelo SwR3)
show mac-address-table
```

**Conclusão:** os custos STP não influenciam os custos OSPF e vice-versa. Os dois níveis têm de ser desenhados em conjunto para obter o caminho pretendido.

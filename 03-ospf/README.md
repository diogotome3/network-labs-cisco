# Lab 3 — Encaminhamento link-state com OSPFv2 e OSPFv3

OSPF numa área única: custos de interface, LSDB, protocolo Hello, eleição de DR/BDR, flooding e remoção de LSAs. O primeiro exercício é em IPv4 (OSPFv2) e o segundo em IPv6 (OSPFv3), sobre a mesma topologia.

## Topologia

```mermaid
flowchart LR
    R3[R3] ---|"rede A"| R1[R1]
    R1 ---|"rede B · série"| R2[R2]
    R2 ---|"rede C · série"| R4[R4]
    R3 --- SW(["rede D (switch)"])
    R2 --- SW
    R4 --- SW
    R4 ---|"rede E"| PC1[PC1]
```

| Rede | OSPFv2 (a) | OSPFv3 (b) | Ligação | Tipo |
|---|---|---|---|---|
| A | 222.222.20.0/24 | 2001:db8:cafe:2::/64 | R1 f0/0 — R3 f0/0 | Ethernet |
| B | 222.222.10.0/24 | 2001:db8:cafe:1::/64 | R1 s0/0 — R2 s0/0 | Série PPP (ponto-a-ponto) |
| C | 222.222.40.0/24 | 2001:db8:cafe:4::/64 | R2 s0/1 — R4 s0/0 | Série PPP (ponto-a-ponto) |
| D | 222.222.30.0/24 | 2001:db8:cafe:3::/64 | R2, R3, R4 | Broadcast de trânsito (elege DR/BDR) |
| E | 222.222.50.0/24 | 2001:db8:cafe:5::/64 | R4 f0/1 — PC1 | Stub |

Router IDs: R*n* = *n*.*n*.*n*.*n*.

---

## a) OSPFv2 com ajuste de custos

**Ponto de partida.** Com os custos por omissão (Fast Ethernet = 10, série = 64), o R3 tem duas rotas de igual custo (74) para as redes série:
- para 222.222.10.0/24: via R1 (10 + 64) e via R2 (10 + 64);
- para 222.222.40.0/24: via R2 (10 + 64) e via R4 (10 + 64).

**Objetivo.** Que o R3 tenha **um único caminho para cada destino**, mudando apenas custos de interface:

| Interface | Custo | Efeito |
|---|---|---|
| R3 f0/0 | 10 → **5** | 222.222.10.0/24 passa a ser alcançado só via R1 (5 + 64 = 69 < 74) |
| R4 s0/0 | 64 → **50** | 222.222.40.0/24 passa a ser alcançado só via R4 (10 + 50 = 60 < 74) |

Configurações: [`a-ospfv2/configs/`](a-ospfv2/configs/)

## b) OSPFv3

- **Ativação por interface:** cria-se o processo com `ipv6 router ospf 1` e um `router-id` (obrigatório, porque não há endereços IPv4 de onde o derivar). Depois ativa-se o processo em cada interface com `ipv6 ospf 1 area 0`.
- **LSDB:** a topologia fica separada do endereçamento. As Router-LSAs e Network-LSAs deixam de ter prefixos, que passam a ser anunciados em Intra-Area-Prefix-LSAs. Há ainda Link-LSAs por ligação.
- **PC1:** obtém o endereço por SLAAC.

Configurações: [`b-ospfv3/configs/`](b-ospfv3/configs/)

---

## Verificação

```
show ip ospf neighbor             show ipv6 ospf neighbor
show ip route ospf                show ipv6 route ospf
show ip ospf database             show ipv6 ospf database
show ip ospf database router      show ipv6 ospf database prefix
show ip ospf interface brief
```

Experiências feitas com o Wireshark (filtro `ospf`):
- **Hello:** periodicidade de 10 s, endereço 224.0.0.5 e lista de vizinhos ativos.
- **Eleição de DR/BDR na rede D:** sem desligar nenhum router, levar o router que não era DR nem BDR a passar a DR, e o antigo DR a passar a BDR.
- **Flooding:** ao mudar um custo, a Router-LSA é reanunciada com o LS Sequence Number incrementado. Os LS Update são confirmados por LS Acknowledge.
- **Remoção de LSAs:** ao desligar a interface do DR, a Network-LSA correspondente é removida com LS Age = MaxAge.

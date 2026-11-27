# Lab 6 — Encaminhamento inter-domínio com BGP

BGP entre sistemas autónomos, em dois exercícios:
- **a) Dois AS ligados por eBGP:**
  - redistribuição entre OSPF e BGP;
  - injeção de uma rota por omissão no OSPF;
  - agregação de prefixos.
- **b) Três AS ligados em anel:**
  - sessões eBGP entre os AS e iBGP dentro de cada AS;
  - `next-hop-self` e redistribuição mútua OSPF ↔ BGP.

---

## a) Redistribuição, rota por omissão e agregação

### Topologia

```mermaid
flowchart LR
    subgraph AS110 ["AS 110 — OSPF"]
        R1[R1] ---|"222.110.10.0/24"| R2[R2]
        R1 ---|"222.110.20.0/24"| R3[R3]
        R2 ---|"222.110.30.0/24"| R3
    end
    subgraph AS120 ["AS 120"]
        R4[R4] ---|"222.120.10.0/24"| R5[R5]
    end
    R3 ===|"eBGP · 10.110.120.0/24"| R4
```

### Solução

- **R3 (fronteira do AS 110):**
  - redistribui o OSPF no BGP (`redistribute ospf 1`);
  - anuncia ao AS 120 apenas o agregado `222.110.0.0/16`, com `aggregate-address ... summary-only`, em vez das três redes /24.
- **Rota por omissão no OSPF:**
  - o AS 110 tem uma única saída para o exterior (o R3);
  - em vez de redistribuir no OSPF as rotas aprendidas por BGP, o R3 injeta uma rota por omissão com `default-information originate always`;
  - o R1 e o R2 ficam com uma única entrada `O*E2 0.0.0.0/0`.
- **R4:** anuncia a rede 222.120.10.0/24.
- **R5:** sai sempre pelo R4, através de uma rota estática por omissão.

Antes da rota por omissão, testou-se a redistribuição BGP → OSPF com `redistribute bgp 110 metric-type 1 subnets`. Isso permitiu comparar as rotas externas E1 e E2 e analisar as AS-External-LSAs (tipo 5).

Configurações: [`a-redistribuicao-agregacao/configs/`](a-redistribuicao-agregacao/configs/)

---

## b) eBGP e iBGP entre três AS

### Topologia

```mermaid
flowchart LR
    subgraph AS110 ["AS 110 — OSPF"]
        R1[R1] --- R2[R2]
        R1 --- R3[R3]
        R2 ---|"iBGP"| R3
    end
    subgraph AS120 ["AS 120"]
        R4[R4] ---|"iBGP"| R5[R5]
    end
    subgraph AS130 ["AS 130"]
        R6[R6] --- PC1[PC1]
    end
    R3 ===|"eBGP"| R4
    R2 ===|"eBGP"| R6
    R5 ===|"eBGP"| R6
```

| Sessão | Tipo | Rede |
|---|---|---|
| R3 — R4 | eBGP (AS 110 ↔ 120) | 10.110.120.0/24 |
| R2 — R6 | eBGP (AS 110 ↔ 130) | 10.110.130.0/24 |
| R5 — R6 | eBGP (AS 120 ↔ 130) | 10.120.130.0/24 |
| R2 — R3 | iBGP (AS 110), `next-hop-self` | 222.110.30.0/24 |
| R4 — R5 | iBGP (AS 120), `next-hop-self` | 222.120.10.0/24 |

Redes de cada AS: AS 110 222.110.{10,20,30}.0/24 · AS 120 222.120.10.0/24 · AS 130 222.130.10.0/24.

### Solução

- **Porquê iBGP:** com três AS em anel, cada AS tem dois routers de fronteira. A informação BGP tem de ser partilhada entre eles por iBGP, para que cada um conheça as rotas aprendidas pelo outro.
- **`next-hop-self`:** em cada sessão iBGP, o router de fronteira passa a ser o próximo salto das rotas externas que anuncia. Sem isto, o vizinho iBGP recebia como next hop um endereço da ligação eBGP, que não conhece.
- **AS 110:** o R2 e o R3 fazem redistribuição mútua.
  - `redistribute ospf 1` no BGP anuncia as redes internas.
  - `redistribute bgp 110` no OSPF dá ao R1 as rotas externas. O R1 fica com uma única entrada para cada rede externa, apontando para o router de fronteira mais próximo.
- **Ciclos:** o atributo AS_PATH evita ciclos entre os três AS. Por exemplo, o R6 aprende dois caminhos para o AS 110 (direto e via AS 120) e instala apenas o melhor.

Configurações: [`b-ebgp-ibgp-3-as/configs/`](b-ebgp-ibgp-3-as/configs/)

---

## Verificação

```
show ip bgp summary               (estado das sessões)
show ip bgp                       (Network, Next Hop, Path de cada prefixo)
show ip route bgp
show ip ospf database external    (AS-External-LSAs)
traceroute 222.130.10.6           (no R1)
ping 222.120.10.5 source 222.110.20.1
```

Com o Wireshark (filtro `bgp`) analisaram-se:
- o estabelecimento da sessão TCP na porta 179;
- as mensagens OPEN, UPDATE e KEEPALIVE;
- o campo Withdrawn Routes quando um prefixo deixa de ser anunciado.

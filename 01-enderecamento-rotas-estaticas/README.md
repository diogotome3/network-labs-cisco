# Lab 1 — Endereçamento IPv4/IPv6 e rotas estáticas

Endereçamento IPv4 e IPv6, ARP, Neighbor Discovery, autoconfiguração SLAAC e encaminhamento com rotas estáticas.

---

## a) Rotas estáticas IPv4

### Topologia

```mermaid
flowchart LR
    PC1[PC1] --- N10([222.222.10.0/24])
    N10 ---|f0/1| R1[R1]
    N10 ---|f0/1| R3[R3]
    R1 ---|"f0/0 — 222.222.30.0/24 — f0/1"| R2[R2]
    R3 ---|f0/0| N20([222.222.20.0/24])
    R2 ---|f0/0| N20
    N20 --- PC2[PC2]
```

As LANs 222.222.10.0/24 e 222.222.20.0/24 são segmentos partilhados (hubs no GNS3).

### Endereçamento

| Equipamento | Interface | Endereço | Default gateway |
|---|---|---|---|
| R1 | f0/0 · f0/1 | 222.222.30.1 · 222.222.10.1 | — |
| R2 | f0/0 · f0/1 | 222.222.20.2 · 222.222.30.2 | — |
| R3 | f0/0 · f0/1 | 222.222.20.3 · 222.222.10.3 | — |
| PC1 | f0/0 | 222.222.10.100 | 222.222.10.1 (R1) |
| PC2 | f0/0 | 222.222.20.100 | 222.222.20.2 (R2) |

### Configuração

- Cada router conhece as redes a que está ligado. Só precisa de rota estática para as redes que estão a um salto: o R1 para 222.222.20.0/24 e o R2 para 222.222.10.0/24.
- O R3 está ligado às duas LANs e não precisa de rotas.
- Com os gateways escolhidos, o tráfego PC1 → PC2 vai por R1 → R2 e o tráfego PC2 → PC1 faz o caminho inverso. O R3 só é usado se um dos PCs o tiver como gateway.

Configurações: [`a-ipv4-rotas-estaticas/configs/`](a-ipv4-rotas-estaticas/configs/)

---

## b) Rotas estáticas IPv6 com SLAAC

### Topologia

```mermaid
flowchart LR
    PC1[PC1] --- NB([2001:db8:beca:1::/64])
    NB ---|f0/0| R2[R2]
    NB ---|f0/0| R3[R3]
    R2 ---|"f0/1 — 2001:db8:cafe:1::/64 — f0/0"| R1[R1]
    R1 ---|f0/1| NF([2001:db8:face:1::/64])
    R3 ---|f0/1| NF
    NF --- PC2[PC2]
```

### Endereçamento

O último hexteto de cada endereço de router é o número do router.

| Equipamento | Interface | Endereço |
|---|---|---|
| R1 | f0/0 · f0/1 | 2001:db8:cafe:1::1/64 · 2001:db8:face:1::1/64 |
| R2 | f0/0 · f0/1 | 2001:db8:beca:1::2/64 · 2001:db8:cafe:1::2/64 |
| R3 | f0/0 · f0/1 | 2001:db8:beca:1::3/64 · 2001:db8:face:1::3/64 |
| PC1, PC2 | f0/0 | SLAAC (prefixo anunciado pelos routers + EUI-64) |

### Configuração

- `ipv6 unicast-routing` ativa o encaminhamento IPv6 nos routers. Também os põe a enviar Router Advertisements, que os PCs usam para gerar o endereço global e aprender o default gateway.
- Cada router tem uma única rota estática, para a rede que não lhe está diretamente ligada:
  - R1 → beca via R2;
  - R2 → face via R1;
  - R3 → cafe via R2.
- Nas LANs com dois routers, o PC aprende os dois pelos Router Advertisements e escolhe um como default router. Isto torna o caminho de ida diferente do de volta, o que se vê com `traceroute`.

Configurações: [`b-ipv6-rotas-estaticas/configs/`](b-ipv6-rotas-estaticas/configs/)

---

## Verificação

```
show ip interface brief          show ipv6 interface brief
show ip route                    show ipv6 route
show arp                         show ipv6 neighbors
traceroute 222.222.20.100        traceroute 2001:db8:face:1:<id-interface-PC2>
```

Também se analisou o seguinte com o Wireshark:
- o ARP em IPv4 e o Neighbor Solicitation/Advertisement em IPv6 (multicast solicited-node);
- o processo de DAD (deteção de endereços duplicados);
- o papel dos endereços de camada 2 e de camada 3 em cada salto.

# Lab 5 — VLANs, trunks 802.1Q e encaminhamento entre VLANs

São dois exercícios com temas diferentes:
- **a) VLANs com OSPF e STP:** a rede do Lab 4 passa a ter duas VLANs no mesmo troço de camada 2. Cada VLAN tem a sua sub-rede e o seu próprio spanning tree.
- **b) Router-on-a-stick:** um router com uma única ligação física faz o encaminhamento entre VLANs através de subinterfaces 802.1Q.

O exercício introdutório do guia (VLANs isoladas e depois ligadas por um switch-router) fica coberto por estes dois.

---

## a) VLANs com OSPF e um spanning tree por VLAN

### Topologia

A topologia física é a do [Lab 4](../04-stp-routing-bridging/), mas a antiga LAN 222.222.40.0/24 passa a ter duas VLANs. Todas as ligações entre switches são trunks 802.1Q.

```mermaid
flowchart LR
    PC1[PC1] ---|"222.222.50.0/24"| SwR4[SwR4]
    SwR4 ---|"222.222.30.0/24"| R2[R2]
    R2 ---|"222.222.20.0/24"| R1["R1<br/>Lo0 222.222.60.100"]
    R1 ---|"222.222.10.0/24"| SwR3[SwR3]
    subgraph L2 ["Trunks 802.1Q — VLAN 1: 222.222.41.0/24 · VLAN 2: 222.222.42.0/24"]
        SwR4 --- Sw1["Sw1<br/>raiz VLAN 1"]
        SwR4 --- Sw2["Sw2<br/>raiz VLAN 2"]
        Sw1 --- Sw2
        Sw1 --- SwR3
        Sw2 --- SwR3
    end
```

| Equipamento | VLAN 1 (222.222.41.0/24) | VLAN 2 (222.222.42.0/24) | Outros |
|---|---|---|---|
| SwR3 | .3 | .3 | f0/0 222.222.10.3 |
| SwR4 | .4 | .4 | f0/0 222.222.50.4, f0/1 222.222.30.4 |
| Sw1 | .1 (gateway .3) | .1 | camada 2, root bridge da VLAN 1 |
| Sw2 | .2 | .2 (gateway .4) | camada 2, root bridge da VLAN 2 |

### Requisito

- **PC1 → R1-Lo0:** deve seguir pela **VLAN 1** e passar pelo **Sw1** (e não pelo Sw2).
- **R1-Lo0 → PC1:** deve seguir pela **VLAN 2** e passar pelo **Sw2** (e não pelo Sw1).

### Solução

**Nível 3 (OSPF).** O custo conta-se à saída de cada router, por isso cada switch-router escolhe a VLAN de saída de forma independente:

| Interface | Custo OSPF | Efeito |
|---|---|---|
| SwR4 Vlan2 | 100 | O SwR4 envia o tráfego para R1-Lo0 pela VLAN 1 |
| SwR4 f0/1 | 100 | O SwR4 não envia esse tráfego pelo R2 |
| SwR3 Vlan1 | 100 | O SwR3 envia o tráfego para o PC1 pela VLAN 2 |

**Nível 2 (PVST).** O Cisco corre um spanning tree por VLAN:
- `spanning-tree vlan 1 priority 4096` no **Sw1** faz dele a raiz da VLAN 1;
- `spanning-tree vlan 2 priority 4096` no **Sw2** faz dele a raiz da VLAN 2.

Assim, o tráfego de cada VLAN entre SwR4 e SwR3 passa pela raiz dessa VLAN.

**VLAN 2 e trunks.** A VLAN 2 é criada em todos os switches com `vlan database`, e as ligações entre switches ficam em `switchport mode trunk`.

Configurações: [`a-vlans-ospf-stp/configs/`](a-vlans-ospf-stp/configs/)

---

## b) Router-on-a-stick

### Topologia

```mermaid
flowchart LR
    PC1["PC1<br/>VLAN 10"] ---|"f1/5 access"| Sw1[Sw1]
    Sw1 ---|"f1/0 — trunk 802.1Q — f1/0"| Sw2[Sw2]
    Sw2 ---|"f1/5 access"| PC2["PC2<br/>VLAN 10"]
    Sw2 ---|"f1/10 access"| PC3["PC3<br/>VLAN 20"]
    Sw1 ---|"f1/1 — trunk 802.1Q"| R3["R3<br/>f0/0.10 · f0/0.20"]
```

| VLAN | Sub-rede | Gateway (subinterface do R3) | Hosts |
|---|---|---|---|
| 10 | 192.168.10.0/24 | f0/0.10 — 192.168.10.3 | PC1 .101, PC2 .102 |
| 20 | 192.168.20.0/24 | f0/0.20 — 192.168.20.3 | PC3 .103 |

### Solução

- **Switches:** as VLANs 10 e 20 são criadas nos dois switches, as portas dos PCs ficam em `switchport access vlan`, e as ligações Sw1–Sw2 e Sw1–R3 ficam em trunk.
- **Router:** o R3 não precisa do módulo de switching. Cada subinterface (`encapsulation dot1Q <vlan>`) recebe as tramas marcadas com uma VLAN e serve de gateway dessa sub-rede.
- **Routing:** não é preciso protocolo de encaminhamento, porque as duas redes estão diretamente ligadas ao R3.

Configurações: [`b-router-on-a-stick/configs/`](b-router-on-a-stick/configs/)

---

## Verificação

```
show vlan-switch brief            (portas de cada VLAN)
show interfaces trunk
show spanning-tree vlan 1 brief
show spanning-tree vlan 2 brief
show ip route
traceroute 222.222.60.100                          (no PC1, exercício a)
traceroute 222.222.50.100 source 222.222.60.100    (no R1, exercício a)
ping 192.168.20.103                                (no PC1, exercício b: entre VLANs, via R3)
```

Com o Wireshark num trunk vê-se a etiqueta 802.1Q nas tramas da VLAN 2 e a ausência dela na VLAN 1 (VLAN nativa).

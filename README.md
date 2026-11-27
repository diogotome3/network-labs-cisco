# Laboratórios de Arquitetura de Redes — Cisco IOS em GNS3

Exercícios práticos da unidade curricular **Arquitetura de Redes (AR)**, da Licenciatura em Engenharia de Telecomunicações e Informática do Instituto Superior Técnico (2025/26).

As redes foram emuladas em **GNS3** com routers **Cisco c3725 (IOS 12.4)** e analisadas com o **Wireshark**. Cada laboratório tem:
- o exercício final, que reúne toda a matéria desse lab;
- a topologia do GNS3;
- a configuração de todos os equipamentos;
- uma explicação das decisões tomadas e de como verificar o resultado.

Quando um laboratório tinha dois exercícios com temas diferentes, estão os dois incluídos.

## Conteúdo

| Lab | Tema | Conceitos e protocolos |
|---|---|---|
| [1](01-enderecamento-rotas-estaticas/) | Endereçamento e rotas estáticas | IPv4, IPv6, ARP, Neighbor Discovery, SLAAC, rotas estáticas IPv4/IPv6 |
| [2](02-rip-ripng/) | Encaminhamento por vetor de distâncias | RIP, RIPng, ligações série PPP, split-horizon, convergência |
| [3](03-ospf/) | Encaminhamento link-state | OSPFv2, OSPFv3, custos, LSDB e tipos de LSA, Hello, DR/BDR, flooding |
| [4](04-stp-routing-bridging/) | Bridging e interação camada 2 / camada 3 | STP (root bridge, custos de porta, estados), switches multicamada, OSPF |
| [5](05-vlans/) | VLANs | VLANs, trunks 802.1Q, um spanning tree por VLAN, router-on-a-stick |
| [6](06-bgp/) | Encaminhamento inter-domínio | eBGP, iBGP, `next-hop-self`, redistribuição OSPF ↔ BGP, rota por omissão, agregação |

## Estrutura

```
NN-tema/
├── README.md               objetivo, topologia, endereçamento, decisões e verificação
└── <exercício>/
    ├── <exercício>.gns3    topologia do GNS3 (equipamentos e ligações)
    └── configs/
        └── <equipamento>.cfg   comandos IOS prontos a colar na consola
```

## Como reproduzir

1. Instalar o [GNS3](https://www.gns3.com/) (2.2 ou superior) e adicionar a imagem `c3725-adventerprisek9-mz.124-25d`. A imagem não está incluída, porque o IOS da Cisco não pode ser redistribuído.
2. Abrir o ficheiro `.gns3` do exercício e arrancar todos os equipamentos.
3. Colar na consola de cada equipamento o conteúdo do respetivo `configs/<equipamento>.cfg`. Os ficheiros começam em `configure terminal` e terminam com `write memory`.

Notas sobre o ambiente:
- **PCs:** são routers c3725 com `no ip routing`, por recomendação do guia (o VPCS do GNS3 não é fiável).
- **Switches (`Sw`) e switch-routers (`SwR`):** são c3725 com o módulo de switching NM-16ESW.
- **Ligações série:** usam o módulo WIC-2T.

# Lab 2 — Encaminhamento dinâmico com RIP e RIPng

RIP (vetor de distâncias) em IPv4 e RIPng em IPv6, numa rede com ligações série PPP e Ethernet. Os dois exercícios usam a mesma topologia, o que permite comparar diretamente os dois protocolos.

## Topologia

```mermaid
flowchart LR
    PC1[PC1] ---|"rede 1"| R1[R1]
    R1 ---|"rede 2 · série PPP"| R2[R2]
    R2 ---|"rede 3 · série PPP"| R3[R3]
    R1 ---|"rede 4"| R4[R4]
    R3 --- N5(["rede 5"])
    R4 --- N5
    N5 --- PC2[PC2]
```

| Rede | IPv4 (a) | IPv6 (b) | Ligação |
|---|---|---|---|
| 1 | 222.222.10.0/24 | 2001:db8:cafe:1::/64 | PC1 — R1 f0/0 |
| 2 | 222.222.20.0/24 | 2001:db8:cafe:2::/64 | R1 s0/0 — R2 s0/0 (PPP) |
| 3 | 222.222.30.0/24 | 2001:db8:cafe:3::/64 | R2 s0/1 — R3 s0/0 (PPP) |
| 4 | 222.222.40.0/24 | 2001:db8:cafe:4::/64 | R1 f0/1 — R4 f0/0 |
| 5 | 222.222.50.0/24 | 2001:db8:cafe:5::/64 | R3 f0/0, R4 f0/1, PC2 (hub) |

Regra de endereçamento: o router Rb ligado à rede *a* tem o endereço 222.222.*a*.*b* em IPv4 e 2001:db8:cafe:*a*::*b* em IPv6.

---

## a) RIP (IPv4)

- **Ligações série:** usam `encapsulation ppp` nos dois extremos (módulo WIC-2T no c3725).
- **Redes anunciadas:** cada router declara em `router rip` as redes a que está diretamente ligado.
- **Split-horizon desligado:** `no ip split-horizon` em todas as interfaces, como pedia o guia. Assim, cada router anuncia as rotas também para o vizinho de quem as aprendeu, e isso permite observar o efeito nas mensagens e na convergência.
- **Duas rotas no R3:** o R3 aprende duas rotas de igual custo (2 saltos) para 222.222.10.0/24, uma via R2 e outra via R4, e usa ambas.

Configurações: [`a-rip-ipv4/configs/`](a-rip-ipv4/configs/)

## b) RIPng (IPv6)

- **Configuração por interface:** ao contrário do RIP, o RIPng não usa `network`. Cria-se o processo (`ipv6 router rip 1`) e ativa-se em cada interface com `ipv6 rip 1 enable`.
- **Next hops:** são os endereços link-local dos vizinhos.
- **Mensagens:** são enviadas para o grupo multicast FF02::9, porta UDP 521.
- **PCs:** configuram-se sozinhos por SLAAC.

Configurações: [`b-ripng-ipv6/configs/`](b-ripng-ipv6/configs/)

---

## Verificação

```
show ip protocols                show ipv6 protocols
show ip route rip                show ipv6 route rip
show ip interface Serial0/0      (confirma split-horizon desligado)
traceroute 222.222.50.100
```

Com o Wireshark (filtros `rip` e `ripng`) estudou-se o seguinte:
- **Mensagens periódicas:** as Responses, enviadas a cada 30 s.
- **Arranque a frio:** a convergência quando todos os equipamentos arrancam ao mesmo tempo.
- **Falha de um router:** desligou-se o R1 e acompanhou-se a evolução da tabela do R4. As rotas passam a *possibly down* ao fim de 180 s e são removidas mais tarde.

# Laboratório de Redes 1 — Endereçamento IP, Virtualização e Comunicação entre Hosts

Simulação de duas redes de uma empresa fictícia (Financeiro e TI), isoladas uma da outra e conectadas por um roteador Linux configurado manualmente via linha de comando, construído do zero com VirtualBox e Alpine Linux, em hardware limitado.

## Objetivo

Simular duas redes de uma empresa fictícia (Financeiro e TI), isoladas uma da outra, conectadas por um roteador Linux configurado manualmente via linha de comando. No final, um host de uma rede consegue se comunicar com um host da outra rede, e o tráfego é observado com `tcpdump` e Wireshark.

Além de validar essa comunicação, o objetivo deste projeto é usar a mesma infraestrutura como base contínua de estudos, em vez de recomeçar do zero a cada novo tópico, a topologia construída aqui vai sendo evoluída ao longo de outros laboratórios (VLANs, DHCP, DNS, NAT, firewall, VPN, roteamento dinâmico, logs centralizados, entre outros). Este repositório tende a crescer e se atualizar conforme essa trilha avança.

> **Se você também tem hardware limitado:** essa é uma infraestrutura propositalmente leve, 5 VMs Alpine Linux rodando com 256–512 MB de RAM cada, tranquilas mesmo em notebooks mais antigos. Sinta-se à vontade para usar este projeto como ponto de partida para seus próprios estudos de redes.

## Topologia

Foi escolhida a topologia em **estrela**, pela facilidade de monitoramento e registro de histórico de conexões por meio de logs, como todo o tráfego passa pelo roteador, o monitoramento de anomalias e a detecção de tráfego suspeito se tornam mais simples.

Essa topologia também é resiliente: se um cabo ou placa de rede de algum host falhar (ou estiver desligado), o restante da rede continua em operação, a rede como um todo não depende de nenhum dispositivo além do roteador (Rot).

![Topologia da rede](img/1.png)

## Planejamento de endereçamento (subnetting)

Rede base: `192.168.10.0/24` → `255.255.255.0` (`11111111.11111111.11111111.00000000`)

**Pegando 2 bits emprestados do 4º octeto** para criar duas sub-redes:

```
255 = 11111111 → 8 bits
255 = 11111111 → 8 bits
255 = 11111111 → 8 bits
192 = 11000000 → 2 bits emprestados

Total de bits de rede: 8+8+8+2 = 26 bits → /26
Bits de host restantes: 32 - 26 = 6 bits
Total de IPs por sub-rede: 2^6 = 64
Máscara resultante: 255 - 64 = 192 → 255.255.255.192
Hosts utilizáveis: 64 - 2 = 62
```

### Sub-rede Financeiro (192.168.10.0/26)

- **Endereço de rede:** 192.168.10.0
- **Máscara:** 255.255.255.192
- **Faixa de IPs válidos:** 192.168.10.1 – 192.168.10.62
- **Broadcast:** 192.168.10.63

| Dispositivo | IP | Máscara | Gateway | Função |
|---|---|---|---|---|
| Roteador (eth0) | 192.168.10.1 | 255.255.255.192 | N/A | Gateway do Financeiro |
| PC1-Financeiro | 192.168.10.2 | 255.255.255.192 | 192.168.10.1 | Computador 1 |
| PC2-Financeiro | 192.168.10.3 | 255.255.255.192 | 192.168.10.1 | Computador 2 |
| *Reservado/livre* | 192.168.10.4–.62 | 255.255.255.192 | 192.168.10.1 | Expansões futuras |

### Sub-rede TI (192.168.20.0/26)

- **Endereço de rede:** 192.168.20.0
- **Máscara:** 255.255.255.192
- **Faixa de IPs válidos:** 192.168.20.1 – 192.168.20.62
- **Broadcast:** 192.168.20.63

| Dispositivo | IP | Máscara | Gateway | Função |
|---|---|---|---|---|
| Roteador (eth1) | 192.168.20.1 | 255.255.255.192 | N/A | Gateway do TI |
| PC1-TI | 192.168.20.2 | 255.255.255.192 | 192.168.20.1 | Computador 1 |
| PC2-TI | 192.168.20.3 | 255.255.255.192 | 192.168.20.1 | Computador 2 |
| *Reservado/livre* | 192.168.20.4–.62 | 255.255.255.192 | 192.168.20.1 | Expansões futuras |

## Montagem no VirtualBox

Considerando limitações de hardware, o Alpine Linux foi escolhido por ser extremamente leve, permitindo rodar as 5 VMs simultaneamente:

- 2 VMs conectadas à rede interna `rede-financeiro`
- 2 VMs conectadas à rede interna `rede-ti`
- 1 VM **Rot** (roteador), com duas placas de rede, uma em cada rede interna

![VMs criadas no VirtualBox](img/2.png)

As redes internas do VirtualBox são isoladas por padrão, sem acesso à internet nem ao computador físico, existindo apenas entre as VMs conectadas a elas.

### Obstáculo encontrado #1 — instalação sem internet

Como a Rede Interna é isolada, o instalador do Alpine (`setup-alpine`) não conseguia baixar os pacotes necessários (mirror inacessível). **Solução:** o adaptador de rede foi temporariamente reconectado a **NAT** (com IP via DHCP) só durante a instalação de cada VM; depois de instalado o sistema e as ferramentas necessárias (incluindo `tcpdump`), o adaptador foi revertido para a Rede Interna correta.

![tcpdump rodando via NAT na Rot, durante a instalação](img/3.png)

## Configuração de IP

Com o sistema instalado, o endereço IP de cada máquina foi configurado via linha de comando, seguindo o planejamento definido:

```bash
ip addr add 192.168.10.2/26 dev eth0
ip link set eth0 up
```

![Configuração de IP em cada host](img/4.png)

Em seguida, a rota padrão de cada host foi definida:

```bash
ip route add default via 192.168.10.1
```

Na **Rot**, além do endereço IP em cada interface, foi necessário habilitar o encaminhamento de pacotes entre as duas placas de rede, sem isso, o roteamento entre as sub-redes não funciona:

```bash
sysctl -w net.ipv4.ip_forward=1
```

![Configuração da Rot](img/5.png)

### Obstáculo encontrado #2 — ordem dos comandos importa

Ao tentar `ip route add` antes de a interface estar corretamente configurada (IP atribuído + interface ativa + roteador ligado), o sistema retornou `Network unreachable`. **Causa:** a rota só pode ser adicionada quando o gateway está de fato alcançável, isso exige que a VM Rot esteja ligada e a interface local já configurada antes de definir a rota. **Lição:** ligar todas as VMs primeiro, configurar `ip addr`/`ip link` em cada uma, e só então definir as rotas.

## Testes de conectividade

Com tudo configurado, foi realizado teste de conectividade entre hosts de sub-redes diferentes, usando `ping`:

**Financeiro → TI:**

![Ping Financeiro para TI](img/6.png)

**TI → Financeiro:**

![Ping TI para Financeiro](img/7.png)

**Validação na Rot:**

![Validação na Rot](img/8.png)

Conexão e comunicação entre hosts e redes validadas com sucesso.

![Configuração de ip de VMs](img/configurado.png)

## Configuração persistente (IP estático permanente)

Por padrão, os comandos `ip addr`/`ip route` são temporários, perdidos a cada reinicialização. Para tornar a configuração permanente, o arquivo `/etc/network/interfaces` foi editado em cada VM:

**Configuração de host (exemplo):**

![Configuração persistente de host](img/9.png)

**Configuração da Rot:**

![Configuração persistente da Rot](img/10.png)

## Captura e análise de tráfego

Com a rede validada, foi iniciada a captura de pacotes na Rot, para observar e analisar o comportamento do tráfego:

```bash
tcpdump -i eth0 -w captura.pcap
```

![Captura em andamento](img/11.png)

O arquivo `.pcap` foi então exportado para análise no Wireshark, no computador host:

![Análise no Wireshark](img/12.png)

## Análise do tráfego capturado

A captura totalizou **81 pacotes**, distribuídos da seguinte forma:

| Tipo de pacote | Quantidade | Percentual |
|---|---|---|
| ICMP (ping) | 36 | 44,4% |
| ARP | 17 | 21,0% |
| Consultas DNS (sem sucesso) | 16 | 19,8% |
| ICMP Destination Unreachable | 12 | 14,8% |

### Conectividade entre sub-redes: 100% de sucesso

18 requisições ICMP (ping) enviadas, **18 respostas recebidas - 0% de perda de pacotes**. Três pares distintos de hosts foram testados: `192.168.10.3 ↔ 192.168.20.2`, `192.168.10.3 ↔ 192.168.20.3` e `192.168.10.2 ↔ 192.168.20.2`, confirmando que o roteamento funciona de forma consistente, não apenas numa combinação isolada.

Evidência adicional: o **TTL** parte de 64 na origem e chega como 63 no destino — a redução de exatamente 1 indica que o pacote atravessou exatamente **1 roteador** (a Rot), validando que a topologia se comporta exatamente como desenhada.

### Resolução ARP: comportamento esperado

Os 17 pacotes ARP (`Who has` / `is at`) confirmam que cada host resolveu corretamente o endereço MAC do roteador antes de iniciar a comunicação, comportamento padrão da camada de enlace, e evidência de que a Rede Interna do VirtualBox entrega broadcast corretamente entre as VMs conectadas a ela.

### Anomalia identificada: consultas DNS para um endereço fora da topologia

16 consultas DNS partindo de `192.168.20.2` e `192.168.20.3`, todas direcionadas a `192.168.24.1:53`, um endereço que **não pertence a nenhuma das duas sub-redes planejadas**. Todas resultaram em resposta de erro do roteador.

**Causa mais provável:** durante a instalação (Obstáculo #1), os hosts receberam via DHCP, enquanto conectados a NAT, um servidor DNS (`192.168.24.1`) que não existe na Rede Interna isolada. Ao reverter o adaptador, o arquivo `/etc/resolv.conf` manteve essa referência antiga.

**Comportamento do roteador validado:** mesmo diante de um destino inexistente, a Rot respondeu corretamente com ICMP *Destination Unreachable* em vez de descartar o pacote silenciosamente, comportamento esperado de um roteador Linux bem configurado.

**Ação de melhoria identificada:** corrigir (ou remover) a entrada de DNS inválida em `/etc/resolv.conf` nos hosts PC1-TI e PC2-TI, o laboratório não depende de resolução DNS externa para funcionar.

## Como reproduzir este laboratório na sua máquina

Este repositório inclui tudo o que é necessário para recriar o ambiente do zero, sem precisar baixar imagens de disco prontas (que seriam pesadas demais para o GitHub). Em vez disso, um script automatiza a criação das VMs, e você faz a instalação do sistema operacional normalmente.

### Pré-requisitos

- [VirtualBox](https://www.virtualbox.org/) instalado
- ISO do [Alpine Linux](https://alpinelinux.org/downloads/) baixada (versão Standard, x86_64)

### Passo a passo

1. **Baixe este repositório** (Code → Download ZIP, ou `git clone`)
2. **Abra `scripts/criar_vms.bat`** em um editor de texto e ajuste duas linhas: o caminho do `VBoxManage.exe` (se for diferente do padrão) e o caminho onde você salvou a ISO do Alpine
3. **Execute `scripts/criar_vms.bat`** — isso cria as 5 VMs já com RAM ajustada (256–512 MB), firmware BIOS (evita o problema de UEFI/Secure Boot descrito abaixo), redes internas conectadas conforme a topologia, e a ISO já montada
4. **Instale o Alpine em cada VM** seguindo o processo `setup-alpine` descrito na seção "Montagem no VirtualBox" acima, durante a instalação, o adaptador de rede precisa estar temporariamente em NAT (o script já deixa em Rede Interna; troque manualmente para NAT só durante a instalação de pacotes, depois reverta)
5. **Copie o conteúdo de `configs/`** para o arquivo `/etc/network/interfaces` de cada VM correspondente (e o conteúdo de `configs/rot-sysctl.txt` para `/etc/sysctl.conf` na Rot), depois rode `rc-update add networking boot` em cada uma para tornar a configuração permanente
6. **Use `scripts/iniciar_lab.bat`** para ligar as 5 VMs de uma vez, nas próximas vezes

> **Sobre a ISO não estar incluída:** por licenciamento e por bom senso de tamanho de repositório, a ISO do Alpine não é redistribuída aqui, baixe direto da fonte oficial linkada acima.

### Obstáculos já resolvidos pelo script

- **UEFI/Secure Boot causando falha de boot:** o script já cria as VMs com `--firmware bios`, evitando esse problema de origem
- **Mirror inacessível durante a instalação:** a Rede Interna é isolada por design; alterne manualmente para NAT durante a instalação de pacotes, como descrito no passo 4

## Lições aprendidas

- Rede Interna do VirtualBox exige acesso temporário a NAT para instalar pacotes — planejar esse passo evita retrabalho
- A ordem de configuração importa: interface ativa → IP atribuído → rota definida, sempre nessa sequência
- Configuração de rede via `ip addr`/`ip route` é temporária; persistência exige editar `/etc/network/interfaces`
- Analisar o tráfego capturado revela detalhes que passam despercebidos durante a configuração (como o DNS órfão)

## Próximos passos

Esta mesma topologia será evoluída, sem recomeçar do zero, para estudar:

- **VLANs** — segmentação lógica de rede
- **Servidor DHCP** — distribuição automática de IP
- **Servidor DNS** — resolução de nomes interna
- **NAT** — tradução de endereço para saída simulada à internet
- **Servidor Proxy** — filtragem e log de tráfego web
- **Firewall entre sub-redes** (iptables/nftables) — base conceitual de segurança de rede
- **VPN** (WireGuard) — túnel criptografado entre redes
- **Roteamento dinâmico** (OSPF via FRRouting) — múltiplos caminhos e adaptação automática
- **Logs centralizados** (rsyslog) — base conceitual para SIEM
- **Sincronização de horário** (NTP) — consistência de timestamp para investigação de incidentes
- **Bastion host com SSH endurecido** — prática de acesso seguro
- **Captura de tráfego variada** (HTTP, FTP, DNS) — aprofundamento da análise em Wireshark

Cada um desses laboratórios terá seu próprio registro de documentação, reaproveitando a base já validada aqui.

---

*Laboratório pessoal de estudos — Redes de Computadores e Infraestrutura.*

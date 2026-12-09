# 01 — Configuração do ambiente

## 1. Introdução

Esta etapa apresenta os procedimentos realizados para instalação, configuração e validação do ambiente virtual utilizado no laboratório de segurança da informação.

O ambiente foi desenvolvido utilizando o VirtualBox, com duas máquinas virtuais conectadas por uma rede Host-only, permitindo a realização de testes de segurança em um ambiente controlado.

## 2. Configuração da rede Host-only

Foi configurada uma rede exclusiva de hospedeiro no VirtualBox, permitindo a comunicação entre as máquinas virtuais e o computador hospedeiro.

### 2.1. Configuração do adaptador

| Parâmetro | Valor |
|---|---|
| Endereço IPv4 | 192.168.56.1 |
| Máscara de rede | 255.255.255.0 |
| Rede | 192.168.56.0/24 |

![Configuração da rede Host-only](../screenshots/ambiente/01-rede-host-only.png)

### 2.2. Servidor DHCP

O servidor DHCP do VirtualBox foi utilizado para atribuição automática dos endereços IPv4 das máquinas virtuais.

| Parâmetro | Valor |
|---|---|
| Servidor DHCP | Habilitado |
| Endereço do servidor | 192.168.56.100 |
| Máscara de rede | 255.255.255.0 |
| Limite inferior | 192.168.56.101 |
| Limite superior | 192.168.56.254 |

![Configuração do servidor DHCP](../screenshots/ambiente/02-servidor-dhcp.png)

## 3. Metasploitable 2

O Metasploitable 2 é uma distribuição Linux intencionalmente vulnerável, desenvolvida para atividades educacionais e testes de segurança.

### 3.1. Configuração da máquina virtual

A máquina virtual foi criada utilizando o disco original do Metasploitable 2, disponibilizado no formato VMDK.

O disco foi conectado à controladora IDE do VirtualBox.

| Parâmetro | Configuração |
|---|---|
| Sistema operacional | Ubuntu Linux (32 bits) |
| Memória RAM | 1024 MB |
| Processadores | 1 vCPU |
| Disco virtual | Metasploitable.vmdk |
| Controladora | IDE |
| Rede | Host-only |

### 3.2. Configuração de rede

Foi habilitado somente o adaptador Host-only, evitando a conexão direta do sistema vulnerável com redes externas.

![Configuração de rede do Metasploitable 2](../screenshots/ambiente/03-metasploitable-configuracao-rede.png)

### 3.3. Validação da configuração

Após a inicialização do sistema, foram executados os comandos:

```bash
ifconfig eth0
route -n
```

Os resultados permitiram identificar o endereço IPv4 e verificar a tabela de roteamento.

| Parâmetro | Resultado |
|---|---|
| Interface | eth0 |
| Endereço IPv4 | 192.168.56.101 |
| Máscara | 255.255.255.0 |
| Gateway padrão | Ausente |

A tabela de roteamento apresentou somente uma rota para a rede local do laboratório.

![Validação da configuração IP](../screenshots/ambiente/04-metasploitable-configuracao-ip.png)

## 4. Kali Linux

O Kali Linux foi utilizado como plataforma para execução das ferramentas de auditoria e análise de segurança.

### 4.1. Configuração da máquina virtual

| Parâmetro | Configuração |
|---|---|
| Distribuição | Kali Linux 2026.3 |
| Arquitetura | AMD64 |
| Memória RAM | 4096 MB |
| Processadores | 2 vCPUs |
| Disco virtual | 40 GB |
| Formato | VDI |
| Alocação | Dinâmica |

### 4.2. Configuração inicial de rede

Durante a preparação do sistema, foram utilizados dois adaptadores de rede:

- Adaptador 1: Host-only, destinado à comunicação com o laboratório.
- Adaptador 2: NAT, destinado temporariamente ao acesso à internet.

![Adaptador Host-only](../screenshots/ambiente/05-kali-adaptador-host-only.png)

![Adaptador NAT](../screenshots/ambiente/06-kali-adaptador-nat.png)

### 4.3. Configuração das interfaces

Durante a configuração inicial, foi identificado que uma das interfaces de rede não possuía endereço IPv4 atribuído.

Para verificar o estado das interfaces, foram utilizados os comandos:

```bash
ip -br addr
nmcli device status
nmcli connection show
```

A interface eth0 foi ativada utilizando o NetworkManager:

```bash
sudo nmcli device connect eth0
```

Posteriormente, foi criado um perfil independente para a interface NAT:

```bash
sudo nmcli connection add type ethernet ifname eth1 con-name NAT ipv4.method auto ipv6.method disabled

sudo nmcli connection up NAT
```

Após esses procedimentos, ambas as interfaces receberam endereços IPv4.

| Interface | Modo | Endereço IPv4 |
|---|---|---|
| eth0 | Host-only | 192.168.56.102 |
| eth1 | NAT | 10.0.3.15 |

![Configuração das interfaces](../screenshots/ambiente/07-kali-configuracao-ip.png)

A tabela de roteamento foi verificada utilizando:

```bash
ip route
```

![Tabela de roteamento](../screenshots/ambiente/08-kali-tabela-roteamento.png)

### 4.4. Validação da conectividade

A comunicação entre o Kali Linux e o Metasploitable 2 foi verificada utilizando o protocolo ICMP.

```bash
ping -c 4 192.168.56.101
```

![Conectividade com o Metasploitable 2](../screenshots/ambiente/09-kali-conectividade-metasploitable.png)

O acesso temporário à internet também foi verificado durante a preparação do ambiente.

```bash
ping -c 4 8.8.8.8
ping -c 4 kali.org
```

![Conectividade com a internet](../screenshots/ambiente/10-kali-conectividade-internet.png)

## 5. Verificação das ferramentas

Foi elaborado um pequeno script Bash para verificar a disponibilidade das ferramentas previstas no projeto.

```bash
for ferramenta in medusa nmap enum4linux smbclient ftp burpsuite firefox firefox-esr wireshark curl; do
    if command -v "$ferramenta" >/dev/null 2>&1; then
        echo "$ferramenta: INSTALADO"
    else
        echo "$ferramenta: NÃO ENCONTRADO"
    fi
done
```

### 5.1. Ferramentas disponíveis

| Ferramenta | Status |
|---|---|
| Medusa | Instalado |
| Nmap | Instalado |
| Enum4linux | Instalado |
| SMBclient | Instalado |
| FTP Client | Instalado |
| Burp Suite | Instalado |
| Firefox | Instalado |
| Wireshark | Instalado |
| cURL | Instalado |

![Verificação das ferramentas](../screenshots/ambiente/11-kali-verificacao-ferramentas.png)

## 6. Isolamento do laboratório

Após a preparação do Kali Linux, o adaptador NAT foi desabilitado no VirtualBox.

Dessa forma, ambas as máquinas virtuais permaneceram conectadas exclusivamente à rede Host-only.

![Adaptador NAT desabilitado](../screenshots/ambiente/12-kali-adaptador-nat-desabilitado.png)

### 6.1. Validação da tabela de roteamento

Foram executados os comandos:

```bash
ip -br addr
ip route
```

Foi confirmada a ausência de uma rota padrão IPv4 para redes externas.

![Configuração da rede isolada](../screenshots/ambiente/13-kali-rede-isolada.png)

### 6.2. Validação do isolamento

A comunicação entre as máquinas virtuais foi novamente verificada:

```bash
ping -c 4 192.168.56.101
```

Também foi realizada uma consulta à tabela de roteamento para verificar a existência de uma rota para um endereço externo:

```bash
ip route get 8.8.8.8
```

O resultado obtido foi:

```text
RTNETLINK answers: Network is unreachable
```

O resultado confirmou a ausência de uma rota IPv4 para o endereço externo consultado, mantendo a comunicação local entre as máquinas virtuais.

![Validação do isolamento](../screenshots/ambiente/14-kali-validacao-isolamento.png)

## 7. Arquitetura final

```text
+------------------------------------------------------------+
|                      Computador Host                       |
|                         VirtualBox                         |
|                                                            |
|  +------------------------+    +------------------------+  |
|  |       Kali Linux       |    |    Metasploitable 2    |  |
|  |    192.168.56.102      |    |    192.168.56.101      |  |
|  |                        |    |                        |  |
|  | Medusa                 |    | FTP                    |  |
|  | Nmap                   |    | HTTP                   |  |
|  | Enum4linux             |    | SMB                    |  |
|  | SMBclient              |    | DVWA                   |  |
|  | FTP Client             |    |                        |  |
|  | Burp Suite             |    |                        |  |
|  | Firefox                |    |                        |  |
|  | Wireshark              |    |                        |  |
|  | cURL                   |    |                        |  |
|  +-----------+------------+    +-----------+------------+  |
|              |                             |               |
|              +--------------+--------------+               |
|                             |                              |
|                      Rede Host-only                        |
|                     192.168.56.0/24                        |
|                                                            |
|                  Sem rota padrão externa                   |
+------------------------------------------------------------+
```

### Endereçamento final

| Dispositivo | Endereço IPv4 |
|---|---|
| Computador hospedeiro | 192.168.56.1 |
| Servidor DHCP | 192.168.56.100 |
| Metasploitable 2 | 192.168.56.101 |
| Kali Linux | 192.168.56.102 |

## 8. Snapshots

A criação de snapshots permite preservar o estado inicial das máquinas virtuais e restaurar o ambiente caso ocorram alterações indesejadas durante os testes.

O snapshot de referência recebe o nome:

`01 - Ambiente inicial configurado`

![Snapshot do Kali Linux](../screenshots/ambiente/15-kali-snapshot.png)

## 9. Conclusão

A configuração do ambiente permitiu estabelecer uma infraestrutura virtual controlada para o desenvolvimento das atividades práticas de segurança da informação.

Foram validados o endereçamento IPv4, a comunicação entre as máquinas virtuais, a disponibilidade das ferramentas e a ausência de uma rota padrão IPv4 para redes externas.

O ambiente encontra-se preparado para a próxima etapa do projeto, que consiste no reconhecimento e na identificação dos serviços disponíveis no Metasploitable 2.


## Configuração do Metasploitable 2

A máquina virtual Metasploitable 2 foi criada no VirtualBox utilizando o disco virtual original no formato VMDK, conectado à controladora IDE.

A interface de rede foi configurada no modo Host-only, permitindo a comunicação com o computador hospedeiro e com as demais máquinas virtuais pertencentes à mesma rede.

### Validação da configuração de rede

Após a inicialização do sistema operacional, foram executados os seguintes comandos:

```bash
ifconfig eth0
route -n
```

O primeiro comando permitiu identificar o endereço IPv4 atribuído à interface de rede, enquanto o segundo permitiu verificar a tabela de roteamento.

| Parâmetro | Resultado |
|---|---|
| Endereço IPv4 | 192.168.56.101 |
| Máscara de rede | 255.255.255.0 |
| Rede | 192.168.56.0/24 |
| Gateway padrão | Ausente |
| Atribuição de endereço | DHCP |

A tabela de roteamento apresentou somente uma rota para a rede local do laboratório, sem rota padrão para redes externas.

Essa configuração contribui para o isolamento do ambiente vulnerável, restringindo a comunicação IPv4 à rede Host-only.

### Evidência da configuração

![Configuração de rede do Metasploitable 2](../screenshots/ambiente/04-metasploitable-configuracao-ip.png)

![alt text](../screenshots/ambiente/01-rede-host-only.png)
![alt text](../screenshots/ambiente/02-servidor-dhcp.png)
![alt text](../screenshots/ambiente/03-metasploitable-configuracao-rede.png)
![alt text](../screenshots/ambiente/04-metasploitable-configuracao-ip.png)
![alt text](../screenshots/ambiente/05-kali-adaptador-host-only.png)
![alt text](../screenshots/ambiente/06-kali-adaptador-nat.png)
![alt text](../screenshots/ambiente/07-kali-configuracao-ip.png)
![alt text](../screenshots/ambiente/08-kali-tabela-roteamento.png)
![alt text](../screenshots/ambiente/09-kali-conectividade-metasploitable.png)
![alt text](../screenshots/ambiente/10-kali-conectividade-internet.png)
![alt text](../screenshots/ambiente/11-kali-verificacao-ferramentas.png)
![alt text](../screenshots/ambiente/12-kali-adaptador-nat-desabilitado.png)
![alt text](../screenshots/ambiente/13-kali-rede-isolada.png)
![alt text](../screenshots/ambiente/14-kali-validacao-isolamento.png)
![alt text](../screenshots/ambiente/15-kali-snapshot.png)
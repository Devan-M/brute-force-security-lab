# Brute Force Security Lab

![Status](https://img.shields.io/badge/Status-Em%20desenvolvimento-yellow)
![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?logo=kalilinux&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?logo=virtualbox&logoColor=white)
![Security](https://img.shields.io/badge/Cybersecurity-Pentest-red)
![License](https://img.shields.io/badge/License-MIT-green)

## 📖 Sobre o projeto

Este projeto consiste na implementação de um laboratório virtual de segurança da informação, desenvolvido com finalidade acadêmica e educacional, para estudar técnicas de ataques de força bruta contra serviços de autenticação.

O laboratório utiliza o Kali Linux e a ferramenta Medusa, em conjunto com ambientes intencionalmente vulneráveis, permitindo compreender como falhas nos mecanismos de autenticação podem comprometer a segurança de sistemas computacionais.

Além da perspectiva ofensiva, o projeto aborda medidas defensivas, mecanismos de prevenção, monitoramento e boas práticas de segurança.

## 🎯 Objetivos

- Configurar um ambiente virtual isolado para testes de segurança.
- Compreender o funcionamento dos ataques de força bruta.
- Conhecer os recursos e módulos da ferramenta Medusa.
- Identificar serviços de rede disponíveis no ambiente de laboratório.
- Estudar mecanismos de autenticação em FTP, aplicações web e SMB.
- Compreender as diferenças entre brute force, dictionary attack e password spraying.
- Avaliar os riscos associados à utilização de credenciais fracas.
- Documentar os procedimentos e resultados obtidos.
- Identificar e propor medidas de prevenção e mitigação.

## 🛠️ Tecnologias e ferramentas

| Tecnologia | Finalidade |
|---|---|
| VirtualBox | Virtualização do ambiente de testes |
| Kali Linux | Sistema operacional voltado à segurança da informação |
| Metasploitable 2 | Ambiente intencionalmente vulnerável |
| Medusa | Auditoria de mecanismos de autenticação |
| Nmap | Reconhecimento e identificação de serviços |
| DVWA | Aplicação web intencionalmente vulnerável |
| FTP | Serviço de transferência de arquivos |
| SMB | Serviço de compartilhamento de recursos em rede |
| Git | Controle de versionamento |
| GitHub | Armazenamento e compartilhamento da documentação |
| Markdown | Documentação técnica |

## 🏗️ Arquitetura do laboratório

O ambiente será composto por duas máquinas virtuais executadas no VirtualBox e conectadas por meio de uma rede Host-only.

```text
+------------------------------------------------------------+
|                      Computador Host                       |
|                                                            |
|                         VirtualBox                         |
|                                                            |
|  +------------------------+    +------------------------+  |
|  |       Kali Linux       |    |    Metasploitable 2    |  |
|  |                        |    |                        |  |
|  | Medusa                 |    | FTP (21/TCP)           |  |
|  | Nmap                   |    | HTTP (80/TCP)          |  |
|  | Enum4linux             |    | NetBIOS (139/TCP)      |  |
|  | SMBclient              |    | SMB (445/TCP)          |  |
|  | FTP Client             |    |                        |  |
|  | Burp Suite             |    | Aplicação Web:         |  |
|  | Firefox                |    | - DVWA                 |  |
|  | Wireshark              |    |                        |  |
|  | cURL                   |    |                        |  |
|  | Ping                   |    |                        |  |
|  +-----------+------------+    +-----------+------------+  |
|              |                             |               |
|              +--------------+--------------+               |
|                             |                              |
|                      Rede Host-only                        |
|                     192.168.56.0/24                        |
+------------------------------------------------------------+
```

A configuração Host-only permite a comunicação entre as máquinas virtuais e o computador hospedeiro, sem conectá-las diretamente à rede física externa.

Os endereços IP definitivos serão registrados após a configuração do ambiente.

## 📂 Estrutura do repositório

```text
brute-force-security-lab/
├── README.md
├── LICENSE
├── .gitignore
├── wordlists/
│   ├── usuarios.txt
│   └── senhas.txt
├── docs/
│   ├── 01-configuracao-ambiente.md
│   ├── 02-ftp.md
│   ├── 03-dvwa.md
│   ├── 04-smb.md
│   └── 05-mitigacao.md
└── screenshots/
    ├── ambiente/
    ├── ftp/
    ├── dvwa/
    └── smb/
```

### Organização dos diretórios

- `docs/`: documentação detalhada dos procedimentos, testes e resultados.
- `wordlists/`: listas de usuários e senhas fictícias utilizadas exclusivamente no laboratório.
- `screenshots/`: evidências visuais das atividades realizadas.
- `README.md`: apresentação geral do projeto.
- `LICENSE`: licença de utilização do conteúdo.
- `.gitignore`: definição dos arquivos que não devem ser versionados.

## 📚 Fundamentação teórica

### Ataque de força bruta (Brute Force)

Um ataque de força bruta consiste na realização de sucessivas tentativas de autenticação, utilizando diferentes combinações de credenciais, com o objetivo de identificar uma combinação válida.

Sua eficácia depende de fatores como complexidade das senhas, quantidade de combinações possíveis e mecanismos de proteção implementados pelo sistema.

### Ataque de dicionário (Dictionary Attack)

O ataque de dicionário utiliza listas previamente elaboradas de possíveis senhas, em vez de testar todas as combinações possíveis de caracteres.

Essa técnica explora a tendência de usuários utilizarem senhas comuns, previsíveis ou de baixa complexidade.

### Password Spraying

O password spraying consiste na utilização de uma ou poucas senhas contra diferentes contas de usuários.

Diferentemente de uma tentativa tradicional de força bruta direcionada a uma única conta, essa abordagem distribui as tentativas entre várias contas, podendo dificultar a identificação por mecanismos simples de bloqueio individual.

### Enumeração de usuários

A enumeração de usuários consiste na identificação de contas existentes em determinado sistema ou serviço.

A exposição indevida dessas informações pode facilitar ataques contra mecanismos de autenticação.

### Medusa

Medusa é uma ferramenta de auditoria de autenticação que oferece suporte a diferentes protocolos e serviços de rede por meio de módulos específicos.

Neste projeto, sua utilização será restrita aos serviços disponíveis no ambiente virtual de laboratório.

## 🔬 Metodologia

O desenvolvimento do projeto será dividido nas seguintes etapas:

### Etapa 1 — Configuração do ambiente

- Preparação das máquinas virtuais.
- Configuração da rede Host-only.
- Identificação dos endereços IP.
- Validação da comunicação entre as máquinas.
- Verificação das ferramentas disponíveis.

### Etapa 2 — Reconhecimento

- Identificação dos serviços disponíveis no ambiente.
- Análise das portas de comunicação.
- Identificação dos protocolos utilizados.
- Registro das informações relevantes para os testes.

### Etapa 3 — Testes de autenticação em FTP

Estudo da resistência do serviço FTP a tentativas sucessivas de autenticação, utilizando credenciais fictícias e listas de senhas elaboradas especificamente para o laboratório.

Serão analisados:

- Funcionamento da autenticação.
- Utilização de credenciais fracas.
- Respostas do serviço às tentativas.
- Mecanismos de proteção disponíveis.
- Recomendações de segurança.

### Etapa 4 — Testes de autenticação em aplicação web (DVWA)

Utilização da Damn Vulnerable Web Application (DVWA) para estudar vulnerabilidades relacionadas aos mecanismos de autenticação em aplicações web.

Serão analisados:

- Funcionamento dos formulários de autenticação.
- Requisições e respostas HTTP.
- Tratamento de credenciais inválidas.
- Limitação de tentativas.
- Mecanismos de proteção da aplicação.

### Etapa 5 — Password Spraying e SMB

Estudo dos riscos associados à exposição de informações sobre usuários e à utilização de senhas previsíveis em serviços SMB.

Serão abordados:

- Conceitos de enumeração de usuários.
- Funcionamento da autenticação SMB.
- Diferenças entre força bruta e password spraying.
- Políticas de bloqueio de contas.
- Monitoramento de tentativas de autenticação.

### Etapa 6 — Análise e mitigação

Após a realização dos testes, serão avaliadas as vulnerabilidades identificadas e apresentadas recomendações para reduzir os riscos associados aos mecanismos de autenticação.

## 🛡️ Medidas de prevenção e mitigação

Entre as principais medidas de proteção contra ataques relacionados à autenticação, destacam-se:

| Medida | Finalidade |
|---|---|
| Senhas fortes e exclusivas | Reduzir a previsibilidade das credenciais |
| Autenticação multifator (MFA) | Adicionar uma camada de proteção |
| Rate limiting | Limitar a frequência das tentativas |
| Bloqueio temporário de contas | Restringir tentativas sucessivas |
| Fail2ban | Identificar e bloquear comportamentos suspeitos em serviços compatíveis |
| Monitoramento de logs | Identificar atividades anormais |
| Segmentação de rede | Restringir o acesso aos serviços |
| Firewall | Controlar conexões de rede |
| Atualização de sistemas | Corrigir vulnerabilidades conhecidas |
| Desativação de serviços desnecessários | Reduzir a superfície de ataque |
| Substituição do FTP por SFTP | Proteger credenciais e dados em trânsito |
| Desativação do SMBv1 | Reduzir riscos associados a versões obsoletas |
| Mensagens de autenticação genéricas | Dificultar a enumeração de usuários |

As medidas deverão ser aplicadas de acordo com as características de cada serviço e avaliadas considerando seus impactos sobre a disponibilidade do sistema.

## 📊 Resultados

Os resultados serão registrados conforme a execução das atividades práticas.

| Cenário | Serviço | Status |
|---|---|---|
| Configuração do laboratório | VirtualBox | Pendente |
| Reconhecimento | Nmap | Pendente |
| Teste de força bruta | FTP | Pendente |
| Teste de autenticação web | DVWA | Pendente |
| Estudo de password spraying | SMB | Pendente |
| Análise de mitigação | Segurança defensiva | Pendente |

## 📸 Evidências

As capturas de tela e demais evidências serão adicionadas ao diretório `screenshots/` durante o desenvolvimento do projeto.

A documentação detalhada de cada cenário será disponibilizada no diretório `docs/`.

## 🚀 Progresso do projeto

- [x] Definição do escopo.
- [x] Seleção das ferramentas.
- [x] Instalação do Kali Linux.
- [x] Instalação do Metasploitable 2.
- [x] Configuração da rede Host-only.
- [x] Validação da comunicação entre as máquinas virtuais.
- [x] Verificação das ferramentas instaladas.
- [x] Desativação do acesso externo.
- [x] Validação do isolamento da rede.
- [x] Criação dos snapshots.
- [ ] Reconhecimento dos serviços.
- [ ] Elaboração das wordlists.
- [ ] Testes em FTP.
- [ ] Testes em DVWA.
- [ ] Estudos e testes em SMB.
- [ ] Análise das medidas de mitigação.
- [ ] Documentação final.

## ⚖️ Aviso legal e ético

Este projeto foi desenvolvido exclusivamente para fins acadêmicos, educacionais e de pesquisa em segurança da informação.

As atividades práticas serão realizadas em ambiente virtual controlado, utilizando sistemas próprios e intencionalmente vulneráveis.

A utilização das técnicas e ferramentas apresentadas contra sistemas, redes ou serviços de terceiros sem autorização expressa pode constituir atividade ilegal.

O objetivo deste projeto é promover o aprendizado, a conscientização sobre segurança digital e a adoção de boas práticas de proteção de sistemas computacionais.

## 🔗 Referências

- [Kali Linux](https://www.kali.org/)
- [Medusa](https://github.com/jmk-foofus/medusa)
- [Nmap](https://nmap.org/)
- [Metasploitable 2](https://sourceforge.net/projects/metasploitable/)
- [DVWA](https://github.com/digininja/DVWA)
- [VirtualBox](https://www.virtualbox.org/)
- [OWASP](https://owasp.org/)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [MITRE ATT&CK — Brute Force](https://attack.mitre.org/techniques/T1110/)

## 📄 Licença

Este projeto está licenciado sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE) para obter mais informações.

## 👨‍💻 Autor

**Devan Marçal**

Engenheiro Eletricista e estudante de Análise e Desenvolvimento de Sistemas, com interesse em desenvolvimento de software, infraestrutura, segurança da informação e tecnologias de backend.

[GitHub](https://github.com/Devan-M)

---

Projeto desenvolvido como parte de uma atividade acadêmica de segurança da informação.
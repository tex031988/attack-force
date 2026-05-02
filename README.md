#  Laboratório de Ataques de Força Bruta com Kali Linux e Medusa

##  Descrição

Este projeto tem como objetivo demonstrar, na prática, ataques de força bruta em diferentes serviços utilizando o Kali Linux e a ferramenta Medusa, em um ambiente controlado com máquinas virtuais vulneráveis.

Os testes foram realizados em um laboratório local com foco educacional, visando compreender vulnerabilidades e aplicar medidas de mitigação.

---

##  Objetivos

- Simular ataques de força bruta em serviços reais
- Utilizar ferramentas de segurança ofensiva (Kali Linux + Medusa)
- Identificar vulnerabilidades comuns
- Propor soluções de segurança
- Documentar todo o processo técnico

---

## Ambiente Utilizado

- VirtualBox
- Kali Linux (máquina atacante)
- Metasploitable 2 (máquina vulnerável)
- DVWA (aplicação web vulnerável)

### Configuração de Rede

- Tipo: Host-Only
- Kali Linux IP: `192.168.56.101`
- Metasploitable IP: `192.168.56.102`

---

## Testes Realizados

---

### 🔹 1. Ataque de Força Bruta em FTP

####  Serviço:
- FTP (porta 21)

####  Comando utilizado:

```bash
medusa -h 192.168.56.102 -u msfadmin -P wordlists/senhas.txt -M ftp
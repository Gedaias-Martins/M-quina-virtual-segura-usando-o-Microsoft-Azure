# M-quina-virtual-segura-usando-o-Microsoft-Azure
Repositório com a documentação e os artefatos de referência para o provisionamento e endurecimento (hardening) de uma máquina virtual no Microsoft Azure.

# Máquina Virtual Linux Segura no Microsoft Azure

Documentação técnica e scripts de referência para provisionamento e endurecimento (*hardening*) de uma máquina virtual Linux no Microsoft Azure, seguindo práticas de defesa em profundidade e menor privilégio.

## Arquitetura e Controles de Segurança
- **Acesso Remoto Seguro (SSH):** Autenticação baseada exclusivamente em chave assimétrica (RSA/Ed25519), com login de `root` e autenticação por senha desabilitados.
- **Segurança de Rede (VNet & NSG):** Sub-rede dedicada com *Network Security Group* (NSG) restringindo tráfego de entrada apenas às portas estritamente necessárias e origens autorizadas.
- **Firewall Local (UFW):** Filtragem adicional no nível do sistema operacional com política padrão de bloqueio de entrada (*deny incoming*).
- **Proteção contra Força Bruta:** Monitoramento e bloqueio automático de tentativas repetidas de acesso via SSH (`Fail2Ban`).
- **Atualizações e Manutenção:** Aplicação automática de patches críticos de segurança (`unattended-upgrades`).
- **Proteção de Dados:** Criptografia de discos gerenciados (SSE/ADE) e segregação de recursos em *Resource Group* dedicado.

## Estrutura do Projeto
- `scripts/deploy-vm.sh` — Exemplo sanitizado de criação da VM e NSG via Azure CLI.
- `scripts/hardening-linux.sh` — Script de pós-instalação para configuração de SSH, firewall e atualizações.
- `docs/security-checklist.md` — Lista de verificação de controles aplicados.

## Fluxo de Implantação
1. Provisionar o *Resource Group*, a VNet, o NSG e a VM Linux com chave SSH.
2. Validar as regras de entrada no NSG (restringindo o IP de origem).
3. Executar o script de *hardening* dentro da instância e testar o novo acesso SSH antes de encerrar a sessão atual.

## Aviso de Segurança
Este repositório contém apenas modelos e scripts sanitizados para fins de documentação e portfólio. Chaves privadas (`.pem`), endereços IP reais, *Subscription IDs* e credenciais não são versionados.

#!/usr/bin/env bash
set -euo pipefail

# 1. Atualizar pacotes do sistema
sudo apt-get update && sudo apt-get upgrade -y

# 2. Instalar ferramentas essenciais de segurança
sudo apt-get install -y ufw fail2ban unattended-upgrades

# 3. Configurar firewall local (UFW)
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw --force enable

# 4. Endurecer configuração do servidor SSH
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sudo sed -i 's/^#*PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sudo sed -i 's/^#*PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo sed -i 's/^#*PubkeyAuthentication.*/PubkeyAuthentication yes/' /etc/ssh/sshd_config
sudo sed -i 's/^#*MaxAuthTries.*/MaxAuthTries 3/' /etc/ssh/sshd_config

sudo sshd -t
sudo systemctl reload ssh || sudo systemctl reload sshd

# 5. Habilitar Fail2Ban e atualizações automáticas de segurança
sudo systemctl enable --now fail2ban
sudo dpkg-reconfigure -plow unattended-upgrades

# Chaves e certificados
*.pem
*.ppk
*.key
*.pub
id_rsa*
id_ed25519*

# Variáveis de ambiente e segredos
.env
*.local
secrets.*

# Sistema operacional
.DS_Store
Thumbs.db

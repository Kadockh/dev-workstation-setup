# Configuração do Ambiente de Desenvolvimento WSL 2 no Windows

Este guia completo te ajudará a configurar o Windows Subsystem for Linux (WSL) 2 no Windows 10/11 para criar um ambiente de desenvolvimento robusto e produtivo.

## 📋 Índice

- [Pré-requisitos](#pré-requisitos)
- [Instalação do WSL 2](#instalação-do-wsl-2)
- [Configuração Inicial](#configuração-inicial)
- [Distribuições Recomendadas](#distribuições-recomendadas)
- [Configuração do Ambiente de Desenvolvimento](#configuração-do-ambiente-de-desenvolvimento)
- [Solução de Problemas](#solução-de-problemas)
- [Recursos Adicionais](#recursos-adicionais)

## 🔧 Pré-requisitos

### Requisitos do Sistema

- **Windows 10**: Versão 1903 ou superior (Build 18362+)
- **Windows 11**: Qualquer versão
- **RAM**: Mínimo 4GB (recomendado 8GB+)
- **Espaço em disco**: Pelo menos 1GB livre

### Verificação de Compatibilidade

1. Pressione `Win + R`, digite `winver` e pressione Enter
2. Verifique se sua versão do Windows atende aos requisitos mínimos
3. Confirme se a virtualização está habilitada na BIOS/UEFI

## 🚀 Instalação do WSL 2

### Passo 1: Habilitar o Subsistema Windows para Linux

Abra o **PowerShell como Administrador** e execute:

```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```

### Passo 2: Habilitar o Recurso de Máquina Virtual

Execute o comando abaixo no PowerShell como Administrador:

```powershell
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

Abre o PowerShell como administrador e roda:

```powershell
wsl --install -d Ubuntu-22.04
```
### Passo 3: Reiniciar o Sistema

**⚠️ Importante**: Reinicie o computador para concluir a instalação dos recursos.

### Passo 4: Baixar o Pacote de Atualização do Kernel Linux

1. Acesse: [Pacote de Atualização do Kernel Linux WSL 2](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)
2. Baixe e execute o instalador
3. Siga as instruções na tela

### Passo 5: Definir WSL 2 como Versão Padrão

Abra o PowerShell e execute:

```powershell
wsl --set-default-version 2
```

### Passo 6: Instalar uma Distribuição Linux

1. Abra a **Microsoft Store**
2. Procure por "Linux" ou escolha uma das opções:
   - Ubuntu (recomendado para iniciantes)
   - Ubuntu 20.04 LTS
   - Ubuntu 22.04 LTS
   - Debian
   - Kali Linux
3. Clique em **Instalar**

## ⚙️ Configuração Inicial

### Primeira Execução

1. Inicie a distribuição Linux pelo Menu Iniciar
2. Aguarde a descompactação dos arquivos (1-2 minutos)
3. Crie um usuário e senha quando solicitado

### Verificar a Instalação

```bash
# Verificar versão do WSL
wsl --version

# Listar distribuições instaladas
wsl --list --verbose

# Verificar se está usando WSL 2
wsl -l -v
```

## 🐧 Distribuições Recomendadas

| Distribuição         | Uso Recomendado       | Dificuldade   |
| -------------------- | --------------------- | ------------- |
| **Ubuntu 22.04 LTS** | Desenvolvimento geral | Fácil         |
| **Ubuntu 20.04 LTS** | Estabilidade          | Fácil         |
| **Debian**           | Servidores            | Intermediário |
| **Kali Linux**       | Segurança/Pentesting  | Avançado      |

## 💻 Configuração do Ambiente de Desenvolvimento

### Atualizar o Sistema

```bash
sudo apt update && sudo apt upgrade -y
```

### Instalar Ferramentas Essenciais

```bash
# Ferramentas básicas
sudo apt install -y curl wget git vim nano htop tree

# Node.js (usando NodeSource)
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs

# Python e pip
sudo apt install -y python3 python3-pip python3-venv

# Docker (opcional)
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
```

### Configurar Git

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu.email@exemplo.com"
```

### Instalar Zsh e Oh My Zsh (Opcional)

```bash
# Instalar Zsh
sudo apt install -y zsh

# Instalar Oh My Zsh
sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# Definir Zsh como shell padrão
chsh -s $(which zsh)
```

## 🔧 Solução de Problemas

### Problema: WSL não inicia

```powershell
# Verificar status do WSL
wsl --status

# Reiniciar o serviço WSL
wsl --shutdown
wsl
```

### Problema: Distribuição não aparece

```powershell
# Listar distribuições disponíveis
wsl --list --online

# Instalar distribuição específica
wsl --install -d Ubuntu-22.04
```

### Problema: Performance lenta

1. Verifique se está usando WSL 2: `wsl -l -v`
2. Mova arquivos para dentro do sistema de arquivos WSL
3. Evite trabalhar com arquivos no `/mnt/c/`

### Problema: Erro de virtualização

1. Verifique se a virtualização está habilitada na BIOS
2. Execute no PowerShell como Admin:

```powershell
bcdedit /set hypervisorlaunchtype auto
```

## 📚 Recursos Adicionais

### Comandos Úteis do WSL

```powershell
# Parar todas as distribuições
wsl --shutdown

# Iniciar distribuição específica
wsl -d Ubuntu-22.04

# Exportar distribuição
wsl --export Ubuntu-22.04 C:\backup\ubuntu.tar

# Importar distribuição
wsl --import Ubuntu-Backup C:\WSL\Ubuntu-Backup C:\backup\ubuntu.tar
```

### Integração com VS Code

1. Instale a extensão "WSL" no VS Code
2. Abra o terminal integrado: `Ctrl + Shift + '`
3. Conecte-se ao WSL: `Ctrl + Shift + P` → "WSL: Connect to WSL"

### Acesso aos Arquivos do Windows

```bash
# Acessar arquivos do Windows
cd /mnt/c/Users/SeuUsuario/Documents

# Acessar arquivos do WSL no Windows
# Caminho: \\wsl$\Ubuntu-22.04\home\seuusuario
```

## 🎯 Próximos Passos

Após configurar o WSL 2, considere:

1. **Configurar um ambiente de desenvolvimento específico** (Docker, Docker Compose)
2. **Instalar ferramentas de produtividade** (tmux, fzf, bat)
3. **Configurar aliases e funções personalizadas**
4. **Implementar backup automático** das configurações

## 📖 Referências

- [Documentação Oficial do WSL](https://docs.microsoft.com/pt-br/windows/wsl/)
- [Guia Completo de Instalação](https://marcelo-albuquerque.medium.com/como-instalar-o-wsl-2-no-windows-10-3e26d99d7161)
- [WSL2 Performance Tips](https://docs.microsoft.com/en-us/windows/wsl/compare-versions)

---

**💡 Dica**: Mantenha o Windows sempre atualizado para obter as melhores performances e recursos do WSL 2!

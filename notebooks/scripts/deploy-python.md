# Notebook: Script de Deploy Python

**Tipo de Script:** Python  
**Data:** 2025-01-16  
**Propósito:** Deploy automático de aplicações web Python

## 📋 Objetivo
Automatizar o processo de deploy de aplicações Python, incluindo instalação de dependências, migração de banco e reinicialização de serviços.

## 🛠️ Ambiente e Dependências
- **Sistema Operacional:** Linux (Ubuntu/CentOS)
- **Versão da linguagem:** Python 3.8+
- **Dependências:** git, systemctl, pip, virtualenv
- **Permissões necessárias:** Acesso aos diretórios da aplicação e controle de serviços

## 📖 Código Principal

### Script Base
```python
#!/usr/bin/env python3

import os
import sys
import subprocess
import argparse
from pathlib import Path
import logging

# Configuração de logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger(__name__)

class DeployManager:
    def __init__(self, app_name, app_path, git_repo, branch='main'):
        self.app_name = app_name
        self.app_path = Path(app_path)
        self.git_repo = git_repo
        self.branch = branch
        self.venv_path = self.app_path / 'venv'
```

### Funções Auxiliares
```python
def run_command(self, command, cwd=None):
    """Executa comando e retorna resultado"""
    try:
        result = subprocess.run(
            command,
            shell=True,
            cwd=cwd or self.app_path,
            check=True,
            capture_output=True,
            text=True
        )
        logger.info(f"Comando executado: {command}")
        return result.stdout
    except subprocess.CalledProcessError as e:
        logger.error(f"Erro ao executar: {command}")
        logger.error(f"Saída do erro: {e.stderr}")
        raise

def backup_current_version(self):
    """Cria backup da versão atual"""
    backup_path = self.app_path.parent / f"{self.app_name}_backup"
    if self.app_path.exists():
        self.run_command(f"cp -r {self.app_path} {backup_path}")
        logger.info(f"Backup criado em: {backup_path}")

def update_code(self):
    """Atualiza código do repositório Git"""
    if not self.app_path.exists():
        # Clone inicial
        self.run_command(f"git clone {self.git_repo} {self.app_path}")
    else:
        # Pull das alterações
        self.run_command("git fetch origin", self.app_path)
        self.run_command(f"git checkout {self.branch}", self.app_path)
        self.run_command("git pull origin " + self.branch, self.app_path)
```

### Configurações e Variáveis
```python
# Configurações padrão
DEFAULT_CONFIG = {
    'app_name': 'myapp',
    'app_path': '/var/www/myapp',
    'git_repo': 'https://github.com/user/repo.git',
    'branch': 'main',
    'service_name': 'myapp',
    'requirements_file': 'requirements.txt',
    'run_migrations': True,
    'restart_service': True
}

def load_config(config_file):
    """Carrega configuração de arquivo JSON"""
    import json
    try:
        with open(config_file, 'r') as f:
            config = json.load(f)
        return {**DEFAULT_CONFIG, **config}
    except FileNotFoundError:
        logger.warning(f"Arquivo de config não encontrado: {config_file}")
        return DEFAULT_CONFIG
```

## ⚙️ Parâmetros e Argumentos
| Parâmetro | Descrição | Obrigatório | Padrão |
|-----------|-----------|-------------|--------|
| --app-name | Nome da aplicação | Não | myapp |
| --app-path | Caminho da aplicação | Não | /var/www/myapp |
| --git-repo | URL do repositório Git | Sim | - |
| --branch | Branch para deploy | Não | main |
| --config | Arquivo de configuração | Não | deploy.json |
| --dry-run | Simular sem executar | Não | false |
| -v, --verbose | Modo verboso | Não | false |

## 🚀 Como Executar
```bash
# Tornar executável
chmod +x deploy.py

# Deploy básico
./deploy.py --git-repo https://github.com/user/myapp.git

# Deploy com configurações personalizadas
./deploy.py --config production.json --branch release

# Simulação (dry-run)
./deploy.py --git-repo https://github.com/user/myapp.git --dry-run

# Deploy via systemd timer (opcional)
sudo systemctl enable deploy-myapp.timer
```

## 🧪 Testes e Validação
- [x] Teste com repositório válido
- [x] Teste com branch inexistente
- [x] Teste de permissões de arquivo
- [x] Teste de falha na instalação de dependências
- [ ] Teste de rollback automático

## 📝 Anotações e Melhorias
- Script funciona bem para aplicações Flask/Django simples
- Considerar adicionar suporte para Docker
- Implementar rollback automático em caso de falha
- Adicionar verificação de health check após deploy
- Integrar com ferramentas de monitoramento (Sentry, New Relic)

## ⚠️ Problemas Conhecidos
- **Dependências:** Falha se dependências não puderem ser instaladas
  - Solução: Validar requirements.txt antes do deploy
- **Serviço não reinicia:** Algumas vezes o systemctl falha
  - Solução: Adicionar retry logic para restart de serviços

## 🔗 Referências
- [Python subprocess docs](https://docs.python.org/3/library/subprocess.html)
- [Git Documentation](https://git-scm.com/docs)
- [Systemd Service Management](https://www.freedesktop.org/software/systemd/man/)
- [Flask Deployment](https://flask.palletsprojects.com/en/2.3.x/deploying/)

---
*Template criado em: 2025-01-16*
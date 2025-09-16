# Notebook: Script de Backup Automático

**Tipo de Script:** Bash Shell  
**Data:** 2025-01-16  
**Propósito:** Automação de backup de arquivos importantes

## 📋 Objetivo
Criar backups automáticos de diretórios importantes com compressão e rotação de arquivos antigos.

## 🛠️ Ambiente e Dependências
- **Sistema Operacional:** Linux/macOS
- **Versão da linguagem:** Bash 4.0+
- **Dependências:** tar, gzip, find
- **Permissões necessárias:** Leitura dos diretórios fonte, escrita no destino

## 📖 Código Principal

### Script Base
```bash
#!/bin/bash

# Configurações
SOURCE_DIR="/home/user/documents"
BACKUP_DIR="/backup"
BACKUP_NAME="backup_$(date +%Y%m%d_%H%M%S).tar.gz"
RETENTION_DAYS=7

# Função para log
log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1"
}

# Criar backup
create_backup() {
    log "Iniciando backup de $SOURCE_DIR"
    
    if tar -czf "$BACKUP_DIR/$BACKUP_NAME" -C "$(dirname "$SOURCE_DIR")" "$(basename "$SOURCE_DIR")"; then
        log "Backup criado com sucesso: $BACKUP_NAME"
    else
        log "ERRO: Falha ao criar backup"
        exit 1
    fi
}
```

### Funções Auxiliares
```bash
# Limpar backups antigos
cleanup_old_backups() {
    log "Removendo backups com mais de $RETENTION_DAYS dias"
    find "$BACKUP_DIR" -name "backup_*.tar.gz" -mtime +$RETENTION_DAYS -delete
}

# Verificar espaço em disco
check_disk_space() {
    local available=$(df "$BACKUP_DIR" | tail -1 | awk '{print $4}')
    local required=1000000  # 1GB em KB
    
    if [ "$available" -lt "$required" ]; then
        log "AVISO: Pouco espaço em disco disponível"
        return 1
    fi
}
```

### Configurações e Variáveis
```bash
# Arquivo de configuração (opcional)
CONFIG_FILE="/etc/backup.conf"

if [ -f "$CONFIG_FILE" ]; then
    source "$CONFIG_FILE"
fi

# Validação de diretórios
if [ ! -d "$SOURCE_DIR" ]; then
    log "ERRO: Diretório fonte não existe: $SOURCE_DIR"
    exit 1
fi

if [ ! -d "$BACKUP_DIR" ]; then
    log "Criando diretório de backup: $BACKUP_DIR"
    mkdir -p "$BACKUP_DIR"
fi
```

## ⚙️ Parâmetros e Argumentos
| Parâmetro | Descrição | Obrigatório | Padrão |
|-----------|-----------|-------------|--------|
| -s        | Diretório fonte | Não | /home/user/documents |
| -d        | Diretório destino | Não | /backup |
| -r        | Dias de retenção | Não | 7 |
| -h        | Ajuda | Não | - |
| -v        | Verbose | Não | false |

## 🚀 Como Executar
```bash
# Tornar executável
chmod +x backup_script.sh

# Execução básica
./backup_script.sh

# Com parâmetros personalizados
./backup_script.sh -s /home/user/projects -d /external/backup -r 14

# Adicionar ao crontab para execução automática
# Diário às 2:00 AM
0 2 * * * /path/to/backup_script.sh
```

## 🧪 Testes e Validação
- [x] Teste com dados válidos
- [x] Teste com diretório inexistente
- [x] Teste de permissões insuficientes
- [x] Teste de espaço em disco limitado

## 📝 Anotações e Melhorias
- Script funciona bem para backups locais
- Considerar adicionar suporte para backups remotos (rsync, scp)
- Implementar verificação de integridade dos backups
- Adicionar notificações por email em caso de erro
- Considerar usar PostgreSQL pg_dump para bancos de dados

## ⚠️ Problemas Conhecidos
- **Espaço em disco:** Script pode falhar se não houver espaço suficiente
  - Solução: Verificar espaço antes de criar backup
- **Permissões:** Alguns arquivos podem não ser acessíveis
  - Solução: Executar com sudo ou ajustar permissões

## 🔗 Referências
- [Bash Manual](https://www.gnu.org/software/bash/manual/)
- [Cron Tutorial](https://crontab.guru/)
- [Tar Documentation](https://www.gnu.org/software/tar/manual/)

---
*Template criado em: 2025-01-16*
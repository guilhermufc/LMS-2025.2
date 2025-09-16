# 🎯 Guia de Contribuição - Notebooks LMS

Este documento explica como contribuir e manter a organização dos notebooks de estudo.

## 📝 Criando um Novo Notebook

### 1. Para Linguagem de Programação:
```bash
# Copie o template
cp notebooks/templates/template-linguagem.md notebooks/linguagens/nova-linguagem.md

# Edite o arquivo
vim notebooks/linguagens/nova-linguagem.md

# Atualize o índice
vim notebooks/README.md
```

### 2. Para Script/Automação:
```bash
# Copie o template
cp notebooks/templates/template-script.md notebooks/scripts/novo-script.md

# Edite o arquivo
vim notebooks/scripts/novo-script.md

# Atualize o índice
vim notebooks/README.md
```

## 📐 Padrões de Nomenclatura

### Arquivos:
- Use kebab-case: `backup-automatico.md`
- Seja descritivo: `deploy-python.md` em vez de `deploy.md`
- Evite espaços e caracteres especiais

### Títulos de Seções:
- Use emojis para identificação visual
- Seja consistente com os templates
- Mantenha hierarquia clara (H1, H2, H3)

### Tags de Status:
- ✅ Completo
- 🔄 Em progresso  
- 📋 Planejado
- ⚠️ Revisão necessária

## 🔧 Formatação de Código

### Blocos de Código:
```markdown
\`\`\`linguagem
// Código aqui com comentários explicativos
\`\`\`
```

### Inline Code:
Use \`código\` para comandos e variáveis no texto.

### Tabelas:
```markdown
| Coluna 1 | Coluna 2 | Coluna 3 |
|----------|----------|----------|
| Valor 1  | Valor 2  | Valor 3  |
```

## 📚 Organização do Conteúdo

### Estrutura Recomendada:
1. **Metadados:** Data, versão, propósito
2. **Resumo:** Visão geral em 2-3 frases
3. **Conteúdo Principal:** Dividido em seções lógicas
4. **Exemplos Práticos:** Sempre incluir código executável
5. **Anotações Pessoais:** Suas observações e dúvidas
6. **Referências:** Links e recursos úteis
7. **Status:** Checklist de progresso

### Seções Obrigatórias:
- **Resumo** - Para entender rapidamente o conteúdo
- **Exemplos** - Para aplicação prática
- **Referências** - Para estudos adicionais

### Seções Opcionais:
- **Problemas Conhecidos** - Para scripts
- **Comparações** - Entre linguagens similares
- **Performance** - Benchmarks e otimizações

## 🎨 Uso de Emojis

### Seções Principais:
- 📋 Resumo/Objetivo
- 🎯 Características/Recursos
- 📖 Conteúdo/Sintaxe
- 🔧 Ferramentas
- 📝 Anotações
- 🔗 Referências
- ✅ Status/Progresso

### Estados e Alertas:
- ⚠️ Problemas/Avisos
- 🚀 Como Executar
- 🧪 Testes
- 📈 Melhorias

## 🔄 Processo de Atualização

### Adicionando Conteúdo:
1. Edite o notebook específico
2. Atualize a data de modificação
3. Atualize o índice principal (notebooks/README.md)
4. Commit com mensagem descritiva

### Revisando Conteúdo:
- Revisar notebooks mensalmente
- Atualizar links quebrados
- Adicionar novos exemplos conforme aprende
- Marcar seções que precisam de revisão com ⚠️

## 💡 Dicas para Bons Notebooks

### Conteúdo:
- **Seja prático:** Inclua sempre exemplos executáveis
- **Seja pessoal:** Adicione suas observações e dúvidas
- **Seja consistente:** Use os templates e padrões
- **Seja atual:** Mantenha informações atualizadas

### Organização:
- **Uma linguagem por arquivo:** Não misture Python e Java no mesmo notebook
- **Um propósito por script:** Cada script deve ter um objetivo claro
- **Links internos:** Referencie outros notebooks quando relevante
- **Índice atualizado:** Sempre mantenha o README.md principal atualizado

## 📊 Métricas de Qualidade

Um bom notebook deve ter:
- [ ] Metadados completos (data, versão, etc.)
- [ ] Resumo claro e conciso
- [ ] Pelo menos 3 exemplos de código
- [ ] Seção de anotações pessoais preenchida
- [ ] Pelo menos 2 referências externas
- [ ] Status de progresso atualizado
- [ ] Formatação consistente com templates

---
*Guia criado em: 2025-01-16*
*Última atualização: 2025-01-16*
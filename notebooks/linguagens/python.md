# Notebook: Python

**Linguagem:** Python  
**Data:** 2025-01-16  
**Versão/Especificação:** Python 3.11+

## 📋 Resumo
Python é uma linguagem de programação de alto nível, interpretada e de uso geral. Conhecida por sua sintaxe limpa e legível.

## 🎯 Características Principais
- Sintaxe clara e legível
- Tipagem dinâmica
- Interpretada
- Grande ecosistema de bibliotecas
- Multiplataforma
- Orientada a objetos e funcional

## 📖 Sintaxe Básica

### Variáveis
```python
# Declaração de variáveis (tipagem dinâmica)
nome = "João"
idade = 25
altura = 1.75
ativo = True
```

### Estruturas de Controle
```python
# Condicional
if idade >= 18:
    print("Maior de idade")
elif idade >= 16:
    print("Pode votar")
else:
    print("Menor de idade")

# Loop
for i in range(5):
    print(f"Número: {i}")

# While
contador = 0
while contador < 3:
    print(f"Contador: {contador}")
    contador += 1
```

### Funções
```python
def calcular_area(largura, altura):
    """Calcula a área de um retângulo"""
    return largura * altura

# Função com argumentos padrão
def saudar(nome, saudacao="Olá"):
    return f"{saudacao}, {nome}!"
```

## 🔧 Ferramentas e Ambiente
- **Interpretador:** CPython, PyPy
- **IDE/Editor recomendado:** PyCharm, VS Code, Jupyter Notebook
- **Gerenciador de pacotes:** pip, conda
- **Framework principal:** Django (web), Flask (web), FastAPI (API)

## 📝 Anotações Pessoais
- Python é excelente para iniciantes
- List comprehensions são muito úteis: `[x**2 for x in range(10)]`
- `f-strings` são a melhor forma de formatar strings: `f"Olá {nome}"`
- Usar `with` para gerenciamento de recursos: `with open('arquivo.txt') as f:`

## 🔗 Referências e Links Úteis
- [Documentação Oficial](https://docs.python.org/3/)
- [Python.org](https://www.python.org/)
- [Real Python - Tutoriais](https://realpython.com/)
- [PEP 8 - Guia de Estilo](https://pep8.org/)

## ✅ Status do Estudo
- [x] Conceitos básicos
- [x] Sintaxe
- [x] Estruturas de dados (list, dict, tuple, set)
- [x] POO (classes, herança, polimorfismo)
- [ ] Bibliotecas/Frameworks (Django, NumPy, Pandas)
- [ ] Projeto prático

---
*Template criado em: 2025-01-16*
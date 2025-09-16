# Notebook: JavaScript

**Linguagem:** JavaScript  
**Data:** 2025-01-16  
**Versão/Especificação:** ES2023

## 📋 Resumo
JavaScript é uma linguagem de programação interpretada, principalmente usada para desenvolvimento web frontend e backend (Node.js).

## 🎯 Características Principais
- Tipagem dinâmica e fraca
- Interpretada
- Suporte a programação funcional e orientada a objetos
- Event-driven programming
- Assíncrona (Promises, async/await)
- Executada no navegador e servidor

## 📖 Sintaxe Básica

### Variáveis
```javascript
// Diferentes formas de declarar variáveis
const nome = "Maria";        // Constante (não pode ser reatribuída)
let idade = 30;              // Variável com escopo de bloco
var altura = 1.65;           // Variável com escopo de função (evitar)
```

### Estruturas de Controle
```javascript
// Condicional
if (idade >= 18) {
    console.log("Maior de idade");
} else if (idade >= 16) {
    console.log("Pode votar");
} else {
    console.log("Menor de idade");
}

// Loop
for (let i = 0; i < 5; i++) {
    console.log(`Número: ${i}`);
}

// For...of para arrays
const frutas = ["maçã", "banana", "laranja"];
for (const fruta of frutas) {
    console.log(fruta);
}
```

### Funções
```javascript
// Função tradicional
function calcularArea(largura, altura) {
    return largura * altura;
}

// Arrow function
const saudar = (nome, saudacao = "Olá") => {
    return `${saudacao}, ${nome}!`;
};

// Arrow function simplificada
const quadrado = x => x * x;
```

## 🔧 Ferramentas e Ambiente
- **Runtime:** Navegadores, Node.js, Deno, Bun
- **IDE/Editor recomendado:** VS Code, WebStorm
- **Gerenciador de pacotes:** npm, yarn, pnpm
- **Framework principal:** React, Vue.js, Angular (frontend), Express.js (backend)

## 📝 Anotações Pessoais
- Sempre usar `const` por padrão, `let` quando precisar reatribuir
- Template literals são muito úteis: `Olá ${nome}`
- Destructuring assignment: `const {nome, idade} = pessoa`
- Spread operator: `const novoArray = [...arrayAntigo]`
- async/await é melhor que Promises encadeadas

## 🔗 Referências e Links Úteis
- [MDN Web Docs](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)
- [JavaScript.info](https://javascript.info/)
- [ECMAScript Specifications](https://www.ecma-international.org/ecma-262/)
- [Node.js Documentation](https://nodejs.org/docs/)

## ✅ Status do Estudo
- [x] Conceitos básicos
- [x] Sintaxe
- [x] DOM manipulation
- [x] Programação assíncrona
- [ ] Frameworks modernos (React/Vue)
- [ ] Node.js backend
- [ ] Projeto full-stack

---
*Template criado em: 2025-01-16*
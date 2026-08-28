# 🧮 React.js — Fundamentos

> Projeto de estudo desenvolvido durante o aprendizado dos fundamentos do **React.js**, utilizando uma calculadora como exemplo prático.

O projeto foi construído para praticar conceitos essenciais do React, como **componentização, props, state, hooks, Context API, custom hooks e integração com `localStorage`**.

---

## 📚 Conceitos estudados

### 1. Componentização

A interface foi dividida em componentes menores e reutilizáveis:

```text
App
├── CalculatorProvider
│   ├── Calculator
│   │   ├── CalculatorDisplay
│   │   └── Button
│   └── OperationHistory
├── Card
└── Text
```

Essa abordagem facilita a organização, reutilização e manutenção do código.

---

### 2. JSX

O projeto utiliza **JSX** para definir a estrutura dos componentes diretamente no JavaScript:

```jsx
function CalculatorDisplay({ operation, result }) {
  return (
    <div>
      <span>{result || operation}</span>
    </div>
  )
}
```

JSX permite combinar lógica JavaScript com uma sintaxe semelhante ao HTML.

---

### 3. Props

Os componentes recebem informações através de **props**.

Exemplo:

```jsx
<CalculatorDisplay
  operation={operation}
  result={result}
/>
```

E o componente recebe essas propriedades:

```jsx
function CalculatorDisplay({ operation, result }) {
  // ...
}
```

Também foram utilizadas props para permitir componentes mais reutilizáveis, como `Button`, `Card` e `Text`.

---

### 4. State com `useState`

O estado é utilizado para armazenar informações que podem mudar durante a execução da aplicação.

Exemplo:

```jsx
const [operation, setOperation] = React.useState('')
const [result, setResult] = React.useState('')
```

Quando o estado é atualizado através de sua função `set`, o React renderiza novamente o componente para refletir a mudança na interface.

---

### 5. `useEffect`

O `useEffect` foi utilizado para recuperar o histórico salvo no navegador quando o componente é inicializado:

```jsx
React.useEffect(() => {
  const savedHistory = localStorage.getItem(historyStorageKey)
  setHistory(JSON.parse(savedHistory || '[]'))
}, [])
```

O array vazio `[]` indica que esse efeito deve ser executado após a montagem inicial do componente.

---

### 6. Context API

A aplicação utiliza `createContext` para compartilhar o histórico de operações entre diferentes componentes sem precisar passar props manualmente por toda a árvore.

```jsx
const CalculatorContext = React.createContext()
```

O `Provider` disponibiliza os dados:

```jsx
<CalculatorContext.Provider
  value={{ history, updateHistory }}
>
  {children}
</CalculatorContext.Provider>
```

E os componentes acessam o contexto através de:

```jsx
React.useContext(CalculatorContext)
```

---

### 7. Custom Hook

Foi criado o hook:

```jsx
function useCalculator() {
  // ...
}
```

Ele centraliza a lógica da calculadora, mantendo a regra de negócio separada da interface.

O componente `Calculator` então pode trabalhar de forma mais simples:

```jsx
const {
  operation,
  result,
  doOperation
} = useCalculator()
```

---

### 8. Renderização de listas

Os botões da calculadora são armazenados em uma estrutura de dados e renderizados utilizando `.map()`:

```jsx
buttons.map((row, index) => (
  // ...
))
```

Cada item recebe uma `key` para ajudar o React a identificar os elementos:

```jsx
key={button.input}
```

---

### 9. Eventos

Os botões utilizam eventos do React, como `onClick`:

```jsx
<Button
  onClick={() => handleInputClick(button.input)}
>
  {button.input}
</Button>
```

O evento dispara a lógica responsável por atualizar a operação ou o resultado.

---

### 10. `localStorage`

O histórico das operações é persistido no navegador:

```jsx
localStorage.setItem(
  historyStorageKey,
  JSON.stringify(updatedHistory)
)
```

Na inicialização da aplicação, os dados são recuperados:

```jsx
localStorage.getItem(historyStorageKey)
```

Assim, o histórico continua disponível mesmo após recarregar a página.

---

## 🧠 Arquitetura do projeto

O fluxo principal da aplicação pode ser resumido assim:

```text
Usuário
   ↓
Clica em um botão
   ↓
onClick
   ↓
doOperation()
   ↓
Atualização do State
   ↓
React renderiza novamente
   ↓
Interface atualizada
   ↓
Histórico → Context API → localStorage
```

---

## 🛠️ Tecnologias utilizadas

- **React 18**
- **React DOM**
- **JavaScript**
- **JSX**
- **Tailwind CSS**
- **Babel**
- **HTML5**
- **LocalStorage**

---

## ✨ Funcionalidades

- Operações matemáticas básicas
- Adição, subtração, multiplicação e divisão
- Uso de números decimais
- Botão `C` para limpar a operação
- Botão `CE` para apagar o último caractere
- Histórico de operações
- Persistência do histórico com `localStorage`
- Interface responsiva

---

## ▶️ Como executar

Como este projeto utiliza React diretamente via CDN, não é necessário instalar dependências para executá-lo.

Basta abrir o arquivo HTML em um navegador.

```text
index.html
```

O projeto carrega automaticamente React, React DOM, Babel e Tailwind CSS através de CDN.

---

## 🎯 Objetivo

Este projeto tem como objetivo servir como material prático de estudo dos fundamentos do **React.js**, aplicando os conceitos em uma aplicação pequena e funcional.

O foco principal não está apenas no funcionamento da calculadora, mas na compreensão de como o React organiza componentes, estados, eventos, contexto e lógica reutilizável.

---

## 👨‍💻 Projeto de estudo

Projeto criado como parte dos estudos de **React.js — Fundamentos**.

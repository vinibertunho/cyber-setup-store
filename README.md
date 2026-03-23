
# ⚡ Neon Gamer Checkout

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS--Modules-000000?style=for-the-badge&logo=cssmodules&logoColor=white" />
  <img src="https://img.shields.io/badge/Style-Gamer_Dark-ff2e93?style=for-the-badge" />
</p>

> **Interface de checkout de alta performance com estética RGB Neon para e-commerce de periféricos.**

Este projeto é uma tela de carrinho de compras (Checkout) desenvolvida com **React.js**. Ele foca em uma experiência de usuário (UX) imersiva para o público gamer, utilizando uma paleta de cores escura com contrastes em Cyan e Magenta Neon.

---

## 🕹️ Visual do Projeto

O sistema simula um setup real, com as seguintes características visuais:

* **Fundo Deep Black:** `#0a0a0a` para máximo contraste.
* **Glow Effects:** Sombras internas e externas que simulam iluminação LED.
* **Cards Flutuantes:** Elevação visual nos itens do carrinho ao passar o mouse (Hover).
* **Typography Tech:** Foco em legibilidade e estilo moderno.

---

## 🔥 Funcionalidades "Pro"

| Recurso | Tecnologia | Descrição |
| :--- | :--- | :--- |
| **Cálculo de Total** | `Array.reduce()` | Soma o valor de todos os itens considerando suas quantidades. |
| **Lista Dinâmica** | `Array.map()` | Renderiza os produtos a partir de um JSON de forma escalável. |
| **Responsividade** | `Units in REM` | Totalmente adaptável para Mobile, Tablet e Desktop. |
| **Estilo Isolado** | `CSS Modules` | Garante que o CSS do carrinho não afete outros componentes. |

---

## 🛠️ Especificações Técnicas

### Lógica de Cálculo
O componente processa os valores de forma limpa antes da renderização:
$$Total = \sum_{i=1}^{n} (Preço_i \times Quantidade_i)$$

### Estrutura de Pastas
```text
src/
 ├── components/
 │    ├── Carrinho.jsx
 │    └── Carrinho.module.css
 ├── App.jsx
 └── App.module.css
🚀 Como Iniciar seu Setup
Clone o repositório:

Bash
git clone [https://github.com/seu-usuario/neon-gamer-checkout.git](https://github.com/seu-usuario/neon-gamer-checkout.git)
Instale as dependências:

Bash
npm install
Inicie o motor:

Bash
npm run dev
📱 Mobile Experience
O design foi pensado no conceito Mobile-First. Em telas pequenas, os cards se reorganizam automaticamente em colunas para garantir que a imagem do periférico e o botão de finalizar fiquem fáceis de tocar.

📄 Licença
Distribuído sob a licença MIT. Sinta-se livre para usar no seu portfólio!

<p align="center">
Developed with ⚡ and 🎧 by <strong>[Vincius Bertunho]</strong>
</p>


-----

### Por que esse README é "foda"?

1.  **Badges:** No topo, elas mostram imediatamente que você domina as ferramentas certas (React, Vite, CSS Modules).
2.  **Hierarquia Visual:** O uso de blockquotes (`>`) e tabelas torna a leitura rápida para recrutadores.
3.  **Matemática no Código:** Colocar a fórmula do somatório ($$) dá um ar mais sênior ao projeto, mostrando que você entende a lógica matemática por trás do `reduce`.
4.  **Terminologia Gamer:** Usei termos como "Inicie o motor", "Gamer Setup" e "Mobile

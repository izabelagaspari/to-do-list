# 📝 To-Do List

Uma aplicação simples de **Lista de Tarefas (To-Do List)** construída com **Vite**, **JavaScript Vanilla** e **TailwindCSS**.  
O projeto permite adicionar, listar, concluir, excluir e filtrar tarefas com persistência no **LocalStorage**.

---

## 🚀 Funcionalidades

- ✅ **Adicionar Nova Tarefa**
  - Modal com campos de **Título** e **Descrição**.
  - Data de criação gerada automaticamente.
  - Status inicial como **Pendente**.
  - Salvamento no **LocalStorage**.

- 📋 **Listar Tarefas**
  - Tabela exibindo **Título**, **Descrição**, **Data de Criação**, **Situação** e **Ações**.
  - Botão **Concluir** (com confirmação).
  - Botão **Excluir** (com confirmação).
  - Atualização automática da lista.

- 🔍 **Filtro por Status**
  - Exibir **Todas**, apenas **Pendentes** ou apenas **Concluídas**.

- 💾 **Persistência**
  - Tarefas armazenadas em **LocalStorage** em formato JSON.
  - Mantém os dados mesmo após atualizar a página.

- ⏰ **Relógio Digital**
  - Mostrado no canto superior direito.
  - Atualizado automaticamente em tempo real.

---

## 🛠️ Tecnologias Utilizadas

- [Vite](https://vitejs.dev/) – Build rápido para frontend.
- [JavaScript Vanilla](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript).
- [Tailwind CSS](https://tailwindcss.com/) – Estilização moderna e responsiva.
- LocalStorage (persistência de dados no navegador).

---

## 📂 Estrutura do Projeto

```bash
📦 to-do-list
├── index.html       # Estrutura principal da aplicação
├── /public          # Imagens, ícones, favicon
├── /src             # Código JS e estilos
│   ├── main.js
│   └── style.css
└── README.md        # Documentação do projeto

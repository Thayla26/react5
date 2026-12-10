# Catálogo de Cursos

Aplicação web desenvolvida com React para apresentar um catálogo simples de cursos. A navegação entre as páginas é feita com React Router, sem recarregar o navegador.

## Funcionalidades

- Página inicial com acesso à listagem de cursos.
- Listagem de cursos com nome e carga horária.
- Página de detalhes de cada curso.
- Identificação do curso pela rota dinâmica `/item/:id`.
- Menu de navegação com indicação da página ativa.

## Tecnologias utilizadas

- React
- React Router DOM
- Vite
- Tailwind CSS
- JavaScript

## Como executar o projeto

É necessário ter o Node.js instalado.

1. Clone este repositório ou baixe os arquivos.
2. Abra a pasta do projeto no terminal.
3. Instale as dependências:

   ```bash
   npm install
   ```

4. Inicie o servidor de desenvolvimento:

   ```bash
   npm run dev
   ```

5. Acesse no navegador o endereço informado pelo Vite, geralmente `http://localhost:5173`.

## Rotas

| Rota | Página |
| --- | --- |
| `/` | Página inicial |
| `/listagem` | Lista de cursos |
| `/item/:id` | Detalhes do curso selecionado |

## Organização do projeto

```text
src/
├── assets/
├── components/
│   ├── Layout.jsx
│   └── NavBar.jsx
├── data/
│   └── cursos.js
├── pages/
│   ├── Detalhes.jsx
│   ├── Home.jsx
│   └── Listagem.jsx
├── App.jsx
├── index.css
└── main.jsx
```

## Sobre o roteamento

Em uma aplicação tradicional, cada página costuma carregar um novo arquivo HTML. Neste projeto, o React Router controla as rotas dentro de uma Single Page Application (SPA) e atualiza o conteúdo exibido sem recarregar o documento. A rota dinâmica também permite identificar qual curso deve aparecer na página de detalhes.

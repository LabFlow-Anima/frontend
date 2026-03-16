# LabFlow - Frontend 🧪

Este é o repositório oficial do projeto LabFlow, desenvolvido com foco em Component-Driven Development e nivelamento técnico da equipe.

## 💻 Stack Tecnológica

A aplicação utiliza as tecnologias mais modernas do ecossistema front-end:

- **Framework:** React.js com Next.js (App Router).
- **Linguagem:** TypeScript (Obrigatório para tipagem estrita de componentes).
- **Estilização:** Tailwind CSS (Uso exclusivo de classes utilitárias, sem arquivos .css externos).
- **Qualidade de Código:** ESLint, Prettier, Husky e Lint-Staged configurados para formatação e bloqueio de erros automáticos.
- **Versionamento:** Git e GitHub.

## 👥 Squad Frontend

A equipe atua sob um Sistema de Guilda com divisão de complexidade:

- **Jefferson Silva Caires (Tech Lead / Arquiteto):** Responsável pela arquitetura, setup (ESLint, Prettier, Tailwind) e Code Review.
- **João Luiz Vieira (Engenheiro de Software):** Foco em lógica pesada, rotas, estado global e conexão base.
- **Gustavo Lorenzi (Desenvolvedor):** Foco em componentes de média complexidade (Moléculas) como formulários e cards.
- **Pedro Kasczeszen (Trainee):** Foco em estruturação visual (Átomos) como botões, inputs e tipografia.

## 📁 Arquitetura de Pastas (Atomic Design)

O projeto espelha o conceito de Atomic Design definido na etapa de UX/UI. A estrutura base é:

- **/app:** Contém as rotas da aplicação (ex: `/app/login/page.tsx`, `/app/dashboard/page.tsx`).
- **/components/atoms:** Elementos indivisíveis como Botões, Inputs, Labels e Badges.
- **/components/molecules:** Junção de átomos, como Formulários, Cards de Insumos e Alertas.
- **/components/organisms:** Estruturas complexas como Cabeçalhos, Menus laterais e Tabelas completas.
- **/lib:** Funções utilitárias e conexão com o backend (formatação de datas, mocks de chamadas de API).
- **/styles:** Arquivo global do Tailwind CSS e variáveis do Design System.

## 🌿 Fluxo de Trabalho (Git Flow)

Adotamos o Feature Branch Workflow. O padrão é inegociável:

- **main:** Espelho do servidor de produção. É intocável. Nenhum desenvolvedor tem permissão para enviar código diretamente para esta branch.
- **develop:** Ambiente de homologação.
- **Nova Tarefa:** Crie uma branch a partir da `develop` seguindo o formato: `feature/nome-da-tarefa` (ex: `feature/criar-botao-primario`).
- **Finalização:** Abra um Pull Request (PR) solicitando o merge da sua feature branch para a `develop`. O código só será integrado após aprovação no Code Review do Tech Lead.

## ✍️ Padrão de Commits (Conventional Commits)

Não utilize mensagens de commit genéricas. O Husky bloqueará commits fora do padrão ou com erros sintáticos. Utilize:

- **feat:** Para novas funcionalidades (ex: `feat: adiciona componente de input de texto`).
- **fix:** Para correção de bugs (ex: `fix: corrige alinhamento do botão no mobile`).
- **style:** Para mudanças puramente visuais e formatações.

## 🚀 Como Executar o Projeto Localmente

1.  **Clone o repositório:**

    ```bash
    git clone <url-do-repositorio>
    ```

    (Substitua pela URL real do projeto).

2.  **Acesse a pasta do projeto e instale as dependências:**

    ```bash
    npm install
    ```

3.  **Crie uma branch isolada para trabalhar:**

    ```bash
    git checkout -b feature/sua-tarefa
    ```

4.  **Inicie o servidor de desenvolvimento:**
    ```bash
    npm run dev
    ```

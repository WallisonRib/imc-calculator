# Calculadora de IMC

Este projeto é uma calculadora de Índice de Massa Corporal (IMC) desenvolvida como parte da atividade T3 da disciplina de Engenharia de Software 2.

## Visão Geral do Projeto

A aplicação permite ao usuário inserir seu peso e altura para calcular o IMC. O resultado é exibido juntamente com a categoria correspondente (Abaixo do peso, Peso normal, Sobrepeso, Obesidade). A interface também possui um seletor de tema para alternar entre os modos claro e escuro.

## Estrutura de Arquivos

Abaixo está a descrição dos principais arquivos e diretórios do projeto:

- **`index.html`**: O ponto de entrada da aplicação. É o arquivo HTML principal que carrega o aplicativo Vue.
- **`src/main.js`**: O arquivo principal do JavaScript que inicializa a instância do Vue e monta o componente principal `App.vue`.
- **`src/App.vue`**: O componente raiz da aplicação. Ele contém a estrutura principal da página, incluindo o título, o seletor de tema e o componente da calculadora de IMC.
- **`src/components/BmiCalculator.vue`**: O componente que contém a lógica e a interface da calculadora de IMC, incluindo os campos de entrada, o botão de cálculo e a exibição dos resultados.
- **`src/components/ThemeSwitcher.vue`**: O componente que fornece o botão para alternar entre os temas claro e escuro.
- **`src/assets/base.css`**: Arquivo CSS que define as variáveis de cor para os temas claro e escuro, além de estilos de base para a aplicação.
- **`src/assets/main.css`**: Arquivo CSS principal que importa o `base.css` e aplica estilos globais para a aplicação.
- **`package.json`**: Arquivo de configuração do Node.js que lista as dependências do projeto e os scripts para execução (ex: `npm run dev`).
- **`vite.config.js`**: Arquivo de configuração do Vite, o bundler utilizado no projeto.

## Configuração e Execução

### Pré-requisitos

- [Node.js](https://nodejs.org/)
- [VSCode](https://code.visualstudio.com/) + [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar)

### Instalação

```sh
npm install
```

### Execução em Modo de Desenvolvimento

```sh
npm run dev
```

### Compilação para Produção

```sh
npm run build
```
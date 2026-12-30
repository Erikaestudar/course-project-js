🌐 [English](README-en.md) | **Português**

# 💱 Convert

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## 📖 Sobre o Projeto

Convert é uma página web para converter valores de dólares americanos, euros e libras esterlinas para reais brasileiros.

A pessoa informa um valor, escolhe a moeda e envia o formulário para ver o resultado formatado em reais. As cotações usadas estão definidas diretamente no JavaScript e não são atualizadas por um serviço externo.

O projeto foi desenvolvido como parte da jornada full-stack da Rocketseat.

## 📑 Sumário

- [Sobre o Projeto](#-sobre-o-projeto)
- [Sumário](#-sumário)
- [Captura de Tela](#-captura-de-tela)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Destaques de Design](#-destaques-de-design)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Visualizar o Projeto](#-visualizar-o-projeto)
- [Pré-requisitos e Como Usar](#pre-requisitos-e-como-usar)
- [Moedas Apresentadas](#-moedas-apresentadas)
- [Sugestões de Melhorias](#-sugestões-de-melhorias)
- [Autoria e Créditos](#-autoria-e-créditos)

## 📸 Captura de Tela

![Tela do conversor Convert](img/screenshot.png)

## 🎯 Funcionalidades

- **Converter moedas para reais:** calcula o valor em reais para dólar americano, euro ou libra esterlina, usando taxas definidas no código.
- **Restringir a entrada a números:** remove caracteres que não sejam dígitos do campo de valor.
- **Formatar o resultado:** exibe os valores no formato monetário brasileiro.

## 🛠️ Tecnologias Utilizadas

- **HTML:** estrutura o formulário, as opções de moeda e a área de resultado.
- **CSS:** define a apresentação da página, incluindo formulário, cores, espaçamento e estados dos elementos.
- **JavaScript:** trata a entrada, seleciona a cotação e calcula e formata o resultado.

## 🎨 Destaques de Design

- **Cores:** fundo em tons escuros de azul e roxo, com botão azul e textos claros.
- **Tipografia:** o CSS define Inter como fonte geral e IBM Plex Mono para a cotação. O HTML importa Roboto e IBM Plex Mono do Google Fonts.
- **Layout:** formulário centralizado em um cartão, com o resultado exibido abaixo após a conversão.
- **Elementos visuais:** plano de fundo com imagem e ícone de seta no seletor de moedas.

## 📂 Estrutura do Projeto

```text
convert/
├── img/                 # Imagens e ícones usados na página
│   ├── bg.png
│   ├── check.svg
│   ├── chevron-down.svg
│   ├── logo.svg
│   └── screenshot.png
├── index.html           # Estrutura da página
├── scripts.js           # Lógica de conversão
├── styles.css           # Estilos da página
├── README.md            # Documentação em português
└── README-en.md         # Documentação em inglês
```

## 🌐 Visualizar o Projeto

[Abrir o Convert no navegador](https://erikaestudar.github.io/course-project-js/convert/index.html)

<a id="pre-requisitos-e-como-usar"></a>

## 📋 Pré-requisitos e 📝 Como Usar

**Pré-requisito:** navegador web.

1. Abra a pasta `convert` do projeto.
2. Abra o arquivo `index.html` no navegador. Se preferir, use uma extensão de servidor local no editor.

## 🗂️ Moedas Apresentadas

### 1. Dólar Americano

O conversor oferece a opção de converter dólares americanos para reais. O script usa a cotação fixa `USD = 5.63`.

### 2. Euro

Também é possível converter euros para reais, usando a cotação fixa `EUR = 6.44`.

### 3. Libra Esterlina

A opção de libra esterlina usa a cotação fixa `GBP = 7.64` para calcular o valor em reais.

## 🚀 Sugestões de Melhorias

- [ ] Buscar cotações atualizadas em um serviço externo.
- [ ] Permitir valores com centavos no campo de entrada.
- [ ] Adicionar testes para os cálculos e a formatação dos valores.

## 👩‍💻 Autoria e Créditos

Desenvolvido por Erika Sugawara como projeto da jornada full-stack da Rocketseat.

- **GitHub:** [@Erikaestudar](https://github.com/Erikaestudar)
- **LinkedIn:** [Erika Sugawara](https://www.linkedin.com/in/erika-sugawara/)
- **Curso:** [Rocketseat, jornada full-stack](https://app.rocketseat.com.br/jornada/full-stack/conteudos)

**Desenvolvido com ❤️ como projeto educacional**

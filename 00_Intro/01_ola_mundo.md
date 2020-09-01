# 01 - Olá, mundo!

O [ReactJS](https://pt-br.reactjs.org/) é uma lib desenvolvida em JavaScript para a criação de interfaces de usuário, usando o padrão de componentes. Foi criado e é mantido pelo Facebook.

## Preparação do Ambiente

Será necessário ter o NodeJs e o NPM instalado no seu ambiente de desenvolvimento. Não tem o node instalado? Faça o [download aqui](https://nodejs.org/en/), o npm será instalado junto.


## 1. Criando o projeto

A branch que vamos usar como base é a branch [**t00/00**](https://github.com/douglasfernandesjr/papReact/tree/t00/00).

Para criar um projeto simples, basta usar o seguinte comando:

```
npx create-react-app olamundo
```

Para executar o projeto, abra a pasta _olamundo_, e execute o comando _npm start_:
```
cd olamundo
npm start
```

## 2. Componente Simples

Vamos criar nosso primeiro componente, a estenção do arquivo deve ser _.jsx_.

**Nota:** JSX é uma sintaxe que permite misturar HTML e JavaScript em um arquivo, tipo assim: 
```
const element = <h1>Hello, world!</h1>;
```

_O S do SOLID não aprovou isso...._

Para mais informações, veja a [Introdução ao JSX](https://pt-br.reactjs.org/docs/introducing-jsx.html) na documentação oficial.

**Importante:** 
- No JSX _class_ é um palavra reservada devido ao ES6, para usarmos o atributo _class_ do HTML, devemos usar _className_.
- Use sempre camelCase para atributos do html (tabIndex).


### Passo a Passo
1. Dentro da pasta _src_, crie uma pasta chamada _components_.
2. Crie um arquivo chamado _Title.jsx_. [Arquivo Final](https://github.com/douglasfernandesjr/papReact/blob/t00/01/olamundo/src/components/Title.jsx)
3. Altere o arquivo _App.js_:
    - Importe o componente que você acabou de criar: **import Title from './components/Title.jsx';** [Linha 4](https://github.com/douglasfernandesjr/papReact/compare/t00/00...t00/01#diff-c3591d08cd74f82db37f053b1fa9fe03)
    - Utilize o elemento dentro do arquivo **<Title\/>** [Linha 10](https://github.com/douglasfernandesjr/papReact/compare/t00/00...t00/01#diff-c3591d08cd74f82db37f053b1fa9fe03)


Branch Final: [**t00/01**](https://github.com/douglasfernandesjr/papReact/tree/t00/01) 
Para ver as alteraçoes veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papReact/compare/t00/00...t00/01)
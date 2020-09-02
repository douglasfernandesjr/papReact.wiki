# 01 - Olá, mundo!

O [ReactJS](https://pt-br.reactjs.org/) é uma lib desenvolvida em JavaScript para a criação de interfaces de usuário, usando o padrão de componentes. Foi criada e é mantida pelo Facebook.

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
- No JSX _class_ é um palavra reservada devido ao ES6, para usarmos o atributo _class_ do HTML, devemos usar _className_.
- Use sempre camelCase para atributos do html (tabIndex).


**Nota 2:** Cempre coloquem o `exports default <nome do componente>`, no final do arquivo para simplificar a importação. Também é possível fazer direto na declaração.


### Passo a Passo
1. Dentro da pasta _src_, crie uma pasta chamada _components_.
2. Crie um arquivo chamado _Title.jsx_. [Arquivo Final](https://github.com/douglasfernandesjr/papReact/blob/t00/01/olamundo/src/components/Title.jsx)
3. Altere o arquivo _App.js_:
    - Importe o componente que você acabou de criar: **import Title from './components/Title.jsx';** [Linha 4](https://github.com/douglasfernandesjr/papReact/compare/t00/00...t00/01#diff-c3591d08cd74f82db37f053b1fa9fe03)
    - Utilize o elemento dentro do arquivo **<Title\/>** [Linha 10](https://github.com/douglasfernandesjr/papReact/compare/t00/00...t00/01#diff-c3591d08cd74f82db37f053b1fa9fe03)


Branch Final: [**t00/01**](https://github.com/douglasfernandesjr/papReact/tree/t00/01) 
Para ver as alteraçoes veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papReact/compare/t00/00...t00/01)


## 03 - Class e Function

No ReactJS existem duas formas diferentes de criar um componente, através de Classes ou de Funções.

Através de uma Classe estendendo a Classe Component, usando as padrões para controlar o state, as props, e o ciclo de vida do componente. [Mais Informações](https://pt-br.reactjs.org/docs/react-component.html).

```
export class Title extends Component {
  render() {
    const titulo = "Olá, mundo!";
    return <h1>{titulo}</h1>;
  }
}
```

Ou através de funções, que retornam diretamenta o elemento. Neste caso as props são o primeiro parâmetro da função, e o state o e ciclo de vida do componente é controlado [através dos hooks](https://pt-br.reactjs.org/docs/hooks-intro.html).

```
function CoolTitle() {
  const titulo = "Olá, mundo!";
  return <h1>{titulo}</h1>;
}
```

Ainda sobre funções, é possível declarar um função através de_arrow functions_, assim temos formas diferentes que criar o mesmo componente:

_Hacker lvl 1_
```
function CoolTitle(props) {
  const titulo = props.info ?? "Olá, mundo!";
  return <h1>{titulo}</h1>;
}
```

_Hacker lvl 2_

```
const CoolTitle = (props) => {
  const titulo = props.info ?? "Olá, mundo!";
  return <h1>{props.info}</h1>;
};
```

_Hacker lvl 3_
```
const CoolTitle = props => <h1>{props.info ?? "Olá, mundo!"}</h1>;
```



### Passo a Passo

1. Dentro da pasta _src/components_, crie um arquivo chamado _CoolTitle.jsx_. [Arquivo Final](https://github.com/douglasfernandesjr/papReact/blob/t00/02/olamundo/src/components/CoolTitle.jsx)
2. Altere o arquivo  _Title.jsx_. [Diff](https://github.com/douglasfernandesjr/papReact/compare/t00/01...t00/02#diff-89565f1801b34b9b574b2c1035c7c6a1). [Arquivo Final](https://github.com/douglasfernandesjr/papReact/blob/t00/02/olamundo/src/components/Title.jsx).
3. Altere o arquivo _App.js_, para usar os 2 componentes. [Diff](https://github.com/douglasfernandesjr/papReact/compare/t00/01...t00/02#diff-c3591d08cd74f82db37f053b1fa9fe03). [Arquivo Final](https://github.com/douglasfernandesjr/papReact/blob/t00/02/olamundo/src/App.js).

Branch Final: [**t00/02**](https://github.com/douglasfernandesjr/papReact/tree/t00/02) 
Para ver as alteraçoes veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papReact/compare/t00/01...t00/02)


## Desafio

Crie um componente _Photo_, que recebe como parâmetro a url da imagem.


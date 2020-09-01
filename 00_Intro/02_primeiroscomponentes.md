# 02 - Primeiros Componentes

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


### Passo a Passo

1. Dentro da pasta _src/components_, crie um arquivo chamado _CoolTitle.jsx_. [Arquivo Final](https://github.com/douglasfernandesjr/papReact/blob/t00/02/olamundo/src/components/CoolTitle.jsx)
2. Altere o arquivo  _Title.jsx_. [Diff](https://github.com/douglasfernandesjr/papReact/compare/t00/01...t00/02#diff-89565f1801b34b9b574b2c1035c7c6a1). [Arquivo Final](https://github.com/douglasfernandesjr/papReact/blob/t00/02/olamundo/src/components/Title.jsx).
3. Altere o arquivo _App.js_, para usar os 2 componentes. [Diff](https://github.com/douglasfernandesjr/papReact/compare/t00/01...t00/02#diff-c3591d08cd74f82db37f053b1fa9fe03). [Arquivo Final](https://github.com/douglasfernandesjr/papReact/blob/t00/02/olamundo/src/App.js).

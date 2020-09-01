# 02 - Primeiros Componentes

No ReactJS existem duas formas diferentes de criar um componente, através de Classes ou de Funções.

Através de uma Classe extendendo a Classe Component, usando os metoso padrões para controlar o estado, as props, e o ciclo de vida do componente. [Mais Informações](https://pt-br.reactjs.org/docs/react-component.html).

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

# 04 - Roteamento

Como já foi falado, precisamos de outras libs, para conseguir criamos nossa aplicações em react.

Umas das principais funcionalidades que precisamos é para o roteamento de página, e para isso vamos usar o [React Router](https://reactrouter.com/), em específico vamos usar o [React Router DOM](https://reactrouter.com/web/guides/quick-start), que é a versão para a web.

Este passo começa [nesta branch](https://github.com/douglasfernandesjr/papReact/tree/t02/04)

## Começando

Faça a instalação:

```
npm install react-router-dom
```


## Passo a Passo 1

### Instalação da lib

```
npm install react-router-dom
```

### Criando os componentes de página

1. Crie a pasta  _src/pages_.
2. Dentro da pasta _src/pages_, crie o arquivo _HomePage.jsx_ [Arquivo](https://github.com/douglasfernandesjr/papReact/compare/t02/04...t03/01#diff-90f80c2994db92596a8de44273fd3210).
3. Dentro da pasta _src/pages_, crie o arquivo _PolaroidPage.jsx_ [Arquivo](https://github.com/douglasfernandesjr/papReact/compare/t02/04...t03/01#diff-cc5310ad23f175bf561d631f5ed0d9a9).
4. Dentro da pasta _src/pages_, crie o arquivo _TitlesPage.jsx_ [Arquivo](https://github.com/douglasfernandesjr/papReact/compare/t02/04...t03/01#diff-3f976b4749bd93c87ba472eb11275d16).

### Atualizando o App.js

1. Edite arquivo _App.css_ [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t02/04...t03/01#diff-d5ba4c5cac36e10861635f51492ffdc3).
1. Edite arquivo _App.js_ [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t02/04...t03/01#diff-c3591d08cd74f82db37f053b1fa9fe03).


Para todas as alterações [DIFF completo](https://github.com/douglasfernandesjr/papReact/compare/t02/04...t03/01)


## Desafio 1

Criar uma página para exibir os pokémons.

## Desafio 2

Criar uma página específica para cada pokemon:
- No path _/pokemon/:id_
- Use _let { id } = useParams();_ para obter o dentro do componente
- Na configuração da rota, tome cuidado para não usar _Router_ no lugar de _Route_
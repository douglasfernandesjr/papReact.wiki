# 03 - Consumindo e Compartilhando dados.

O React nos fornece outras formas de compartilhar os dados entre componentes, além das props podemos usar o _[context](https://pt-br.reactjs.org/docs/context.html)_, criamos uma "contexto" aonde todos os componentes que estão dentro do contexto te acesso ao dados compartilhados. 

O ReactJS, por ser um lib de UI, não tem uma solução propria para requisições AJAX. Desta forma podemos escolher o que vamos utilizar. Em muito projetos é o [Axios](https://github.com/axios/axios), mas aqui vamos utilizar o [Fetch API](https://developer.mozilla.org/pt-BR/docs/Web/API/Fetch_API/Using_Fetch).



## Passo a Passo 1
Vamos fazer uma chamada simples  HTTP usando o [Fetch API](https://developer.mozilla.org/pt-BR/docs/Web/API/Fetch_API/Using_Fetch), vamos usar a [PokeAPI](https://pokeapi.co/).

**nota**: <></>  é o _fragment_, usando quando você precisar ter um elemento pai devido ao jsx, mas você não quer um elemento renderizado.

1. Dentro da pasta _src/components_, crie a pasta _PokemonSearch_.
2. Dentro da pasta _src/components/PokemonSearch_.
    - Crie o arquivo _PokemonSearch.jsx_ [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t01/024...t02/01#diff-4fdbe1e6af208c572c5f25b4bc0822c8).
    - Crie o arquivo _index.js_ [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t01/024...t02/01#diff-9c690b3fe12a600ea4b5e5244a47a5c7).
3. Edite o arquivo _App.js_, para usar o novo componente [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t01/024...t02/01#diff-9c690b3fe12a600ea4b5e5244a47a5c7)


Para todas as alterações [DIFF completo](https://github.com/douglasfernandesjr/papReact/compare/t01/024...t02/01)


## Passo a Passo 2

Agora vamos mudar o pouco, para usarmos controlarmos melhor como filtramos os dados.

1. Dentro da pasta _src/components/PokemonSearch_.
    - Crie o arquivo _PokemonSearch.jsx_ [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t02/01...t02/02#diff-4fdbe1e6af208c572c5f25b4bc0822c8).


Para todas as alterações [DIFF completo](https://github.com/douglasfernandesjr/papReact/compare/t02/01...t02/02)

## Context

Vamos criar agora o _context_ para compartilhar a informações entre os componentes internos.
Para usar o _context_ 
- Criar o Contexto com _React.createContext_ (em um arquivo separado).
- Usar o _\<MeuContexto\>.Provider_, no elemento principal que irá definir os dados.
- Usar o hook _useContext_ em que for utilizar os dados.
    - Só funciona nos elementos filhos.
    - Existe uma forma sem usar hooks, [Veja na documentação](https://pt-br.reactjs.org/docs/context.html).


## Passo a Passo 3

1. Dentro da pasta _src/components/PokemonSearch_, crie o arquivo _PokemonSearchContext.js_ [Arquivo](https://github.com/douglasfernandesjr/papReact/compare/t02/02...t02/03#diff-1cca24a6614a22e616d453e0f1aab4ee).
2. Crie a pasta  _src/components/PokemonList_.
3. Dentro da pasta _src/components/PokemonList_, crie o arquivo _PokemonList.jsx_ [Arquivo](https://github.com/douglasfernandesjr/papReact/compare/t02/02...t02/03#diff-a6917ae84590f645dae4db223dc94255).
4. Dentro da pasta _src/components/PokemonList_, crie o arquivo _index.js_ [Arquivo](https://github.com/douglasfernandesjr/papReact/compare/t02/02...t02/03#diff-87ec93b9e0d0fbd8090a59a33f44749c).
5. Dentro da pasta _src/components/PokemonSearch_, crie o arquivo _PokemonBadge.css_ [Arquivo](https://github.com/douglasfernandesjr/papReact/compare/t02/02...t02/03#diff-0a59414bd9f6650b31da562e1ef768a2).
6. Dentro da pasta _src/components/PokemonSearch_, crie o arquivo _PokemonBadge.jsx_ [Arquivo](https://github.com/douglasfernandesjr/papReact/compare/t02/02...t02/03#diff-070bad132efee8b1eef92e5b22b6931b).
7. Dentro da pasta _src/components/PokemonSearch_, crie o arquivo _PokemonSearch.css_ [Arquivo](https://github.com/douglasfernandesjr/papReact/compare/t02/02...t02/03#diff-e4e73a52a84806e64c16b643ce5898e9).
8. Dentro da pasta _src/components/PokemonSearch_, crie o arquivo _PokemonSearch.jsx_ [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t02/02...t02/03#diff-4fdbe1e6af208c572c5f25b4bc0822c8) [Arquivo Final](https://github.com/douglasfernandesjr/papReact/blob/t02/03/olamundo/src/components/PokemonSearch/PokemonSearch.jsx).


Para todas as alterações [DIFF completo](https://github.com/douglasfernandesjr/papReact/compare/t02/02...t02/03)

## Parte 4 - Desafio

Até momento mostramos somente a lista de pokémons, e um link para os detalhes.

Altere a aplicação para mostrar mais detalhes de cada pokémon.

Para mais informações [pokeapi](https://pokeapi.co/).

Você deve:
- Realizar um get na api com detalhes de cada pokemon.
- Usar o componente _Polaroid_ para exibir o nome e a imagem de cada pokemon.
    - pokemonInfo.sprites.other["official-artwork"].front_default

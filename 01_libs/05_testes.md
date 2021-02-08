# 05 - Testes Automatizados

Aqui vamos fazer uma pequena introdução aos testes unitários em React!

O projeto padrão em React já vem configurado para a execução de testes unitário, para isso utiliza as seguintes libs:

- [https://jestjs.io/](Jest)
- [https://testing-library.com/docs/react-testing-library/intro/](Testing Library)
- [CheetSheet](https://testing-library.com/docs/react-testing-library/cheatsheet)

Para mais informações veja a página da [Documentação Oficial](https://pt-br.reactjs.org/docs/testing.html)

## Passo a Passo 1

### Primeiras modificações

- Vamos deletar o arquivo _App.Test.js_. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t03/03...t04/01#diff-4878e226554745277101c497932279081c24edfc3ef95dba845835ebc47dcc2b)
- Criar o arquivo _jsconfig.json_ na raiz na nossa App. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t03/03...t04/01#diff-52ecc4ed819a8dc9decaceb87245187bd374fef58fe3756f9698de47dedcaeb7).

### Criando um teste simples _CoolTitle_

- Dentro da pasta _Components_, crie o arquivo _CoolTitle.test.js_. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t03/03...t04/01#diff-49febb896415f2185ca6c93944307b593213cd25098d20f886b72278217de071)

### Adicionando mais Testes

Na pasta _Components_

- Altere o _Title.jsx_, para adicionar um id de teste. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t03/03...t04/01#diff-e57adfa0b33e5fc89f1522731c9951d173faa5488581369b798c929f6c7d238a)
- Crie o arquivo _Title.test.js_. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t03/03...t04/01#diff-4f04afa8380a5642f92baa606a41262616434817714d52a43fec7b848e849408)

Na pasta _Pages_

- Altere o _HomePage.jsx_, para adicionar um id de teste. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t03/03...t04/01#diff-d15705e701f5e935e451078c85dadaeb9abcb3c3c5660052ed78380beac396e5)
- Crie o arquivo _HomePage.test.js_. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t03/03...t04/01#diff-87548ea610bf0748e4545e90f02972cd405ed7284b7c1d692822a2591bf5539e)

Para todas as alterações [DIFF completo](https://github.com/douglasfernandesjr/papReact/compare/t03/04...t04/01)

## Passo a Passo 2 - Funções

Na pasta _Components/Polaroid_

- Altere o _Polaroid.jsx_, para adicionar um id de teste. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t04/01...t04/02#diff-00871639ed623062a2c436a68cf3bb648e814c56e0beaba2fad917248c50e216)
- Crie o arquivo _Polaroid.test.js_. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t04/01...t04/02#diff-8646026e62c103a87f2dd344faaf2ef06cb4fd7e9e8dfdf13ad0bbb9d8fb5736)

Na pasta _Components/PolaroidList_

- Crie o arquivo _PolaroidList.test.js_. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t04/01...t04/02#diff-165fc8a2709a0ee7700d20dd8dc434aa137a55732a96262cc2435a0074700b8b)

Para todas as alterações [DIFF completo](https://github.com/douglasfernandesjr/papReact/compare/t04/01...t04/02)

## Passo a Passo 3 - Context

Na pasta _Components/PokemonSearch_

- Crie o arquivo _PokemonBadge.test.js_. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t04/02...t04/03#diff-68260461a8e84a3fb5269c95094282959b44b6ae88a9e4172200dcf5f3d52f88)

Para todas as alterações [DIFF completo](https://github.com/douglasfernandesjr/papReact/compare/t04/02...t04/03)

## Passo a Passo 4 - API

### Configurando nova dependencia

Vamos adicionar o Mock Server Worker - [https://mswjs.io/](https://mswjs.io/), para conseguirmos mockar nossa API durante nossos testes.

Execute:


```
npm install msw --save-dev
```

### Configurando o msw no projeto

- Edite o arquivo _setupTests.js_. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t04/03...t04/04#diff-d6576573dc1850616808b520264f0513122d11870912c9cc11d7e2486bb42775)
- Dentro da pasta _src_, crie um nova pasta _mocks_.
- Dentro da pasta _src/mocks_, crie o arquivo _handlers.js_. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t04/03...t04/04#diff-07f4cdb4fe5bdb55dbc75c4d2f7e2f83440407f3b3438734dface6842160a540)
- Dentro da pasta _src/mocks_, crie o arquivo _renderers.js_. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t04/03...t04/04#diff-b7ef790e849e8fb2f8b8bb48b96846519f8160d06e660c0a7b80b4123fac2a94)
- Dentro da pasta _src/mocks_, crie o arquivo _server.js_. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t04/03...t04/04#diff-d6576573dc1850616808b520264f0513122d11870912c9cc11d7e2486bb42775)

### Atualizando PokemonBadge.test.js 

- Edite o arquivo _PokemonBadge.test.js_. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t04/03...t04/04#diff-68260461a8e84a3fb5269c95094282959b44b6ae88a9e4172200dcf5f3d52f88)

### Criando novos testes

Na pasta _Components/Pokemon_

- Altere o _PokemonCard.jsx_, para adicionar um tratamento adicional. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t04/03...t04/04#diff-77e4beffee8bf7374b42db035ab0f9c8b31a3ec31db1c55fa5fa26f3672460a8)
- Crie o arquivo _PokemonCard.test.js_. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t04/03...t04/04#diff-1fb5d872785ebccd3a404b5626b5c16f64a233fe51c54bd53c14d4ea6e9cc5b5)

- Altere o _PokemonList.jsx_,  para adicionar ids de teste. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t04/03...t04/04#diff-334733385cde0c95d2f785c76fcc717b48aa3b09f990ae72101b9fe944033416)
- Crie o arquivo _PokemonList.test.js_. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t04/03...t04/04#diff-fd1fb8dc2fc38141995416aa06c01e6ed2a525c528f4ef2c7ae177e22650f253)


Para todas as alterações [DIFF completo](https://github.com/douglasfernandesjr/papReact/compare/t04/03...t04/04)


<details><summary>Desafio! (Clique para abrir)</summary>

Crie o Teste unitário para o  PokemonSearch.jsx

</details>

# 02 - Primeiros Componentes

Este passo a passo será focado em demonstrar o uso do _hooks_ para a criação de componentes simples. 

A branch que vamos usar como base é a branch [**t00/02**](https://github.com/douglasfernandesjr/papReact/tree/t00/02).

## state & useState

_state_ é a forma de controlarmos variáveis locais em nossos componentes, podemos usar através da classe base _component_, ou através de _hooks_ com o _[useState](https://pt-br.reactjs.org/docs/hooks-state.html)_. Podemos fazer o bind destas variáveis, com os nossos elementos HTML. 

E também podemos usar os eventos do DOM, usando o seguinte formato: _onNomeDoEventoEmCamelCase_.
- _onClick_
- _onChange_
- _onMouseOver_

Para saber mais sobre DOM events [veja a documentação da Mozilla](https://developer.mozilla.org/pt-BR/docs/Web/Events)

### Passo a Passo

1. Altere o arquivo _CoolTitle.jsx_. [Diff](https://github.com/douglasfernandesjr/papReact/compare/t00/02...t01/01#diff-2786a2e81b408454747df9f5ccf496bc).
2. Altere o arquivo  _Title.jsx_. [Diff](https://github.com/douglasfernandesjr/papReact/compare/t00/02...t01/01#diff-89565f1801b34b9b574b2c1035c7c6a1). 


Branch Final: [**t01/01**](https://github.com/douglasfernandesjr/papReact/tree/t00/01) 
Para ver as alteraçoes veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papReact/compare/t00/02...t01/01)

## Polaroid

Agora a ideia é criar um componente Polaroid, mostrando algumas coisas possibilidades do React, como o uso de CSS, e apresentando uma sugestão de formato para organização dos arquivos de um componente, retirada da [FAQ do React](https://pt-br.reactjs.org/docs/faq-structure.html).

### Passo a Passo 1

1. Dentro da pasta _src/components_, crie a pasta _Polaroid_
2. Dentro da pasta _src/components/Polaroid_
    - Crie o arquivo _Polaroid.jsx_ [Arquivo Final](https://github.com/douglasfernandesjr/papReact/blob/t01/020/olamundo/src/components/Polaroid/Polaroid.jsx)
    - Crie o arquivo _index.js_ [Arquivo Final](https://github.com/douglasfernandesjr/papReact/blob/t01/020/olamundo/src/components/Polaroid/index.js)
3. Edite o arquivo _App.js_ [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t01/01...t01/020#diff-c3591d08cd74f82db37f053b1fa9fe03)

Branch Final: [**t01/01**](https://github.com/douglasfernandesjr/papReact/tree/t00/01) 
Para ver as alteraçoes veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papReact/compare/t00/02...t01/01)

### Passo a Passo 2

1. Dentro da pasta _src/components/Polaroid_
    - Crie o arquivo _Polaroid.css_ [Arquivo Final](https://github.com/douglasfernandesjr/papReact/blob/t01/021/olamundo/src/components/Polaroid/Polaroid.css)
    - Edite _Polaroid.jsx_, para adicionar o css e começar usar as props [Arquivo Final](https://github.com/douglasfernandesjr/papReact/compare/t01/020...t01/021#diff-b1fe9f5629997c9822ebc466c66c882a)
2. Edite o arquivo _App.js_ [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t01/020...t01/021#diff-c3591d08cd74f82db37f053b1fa9fe03)


### useEffect

_[useEffect](https://pt-br.reactjs.org/docs/hooks-effect.html)_ é o hook usando para executar ações quando acontece alguma alteração no componente, seja na sua criação, quando alguma state ou prop for alterada, ou quando o componente for destruído. 

Podemos também limitar quando o _effect_ vai executar, através de um conjunto de states, ou somente uma vez, passando um array vazio.

### Passo a Passo 3 com useEffect
1. Dentro da pasta _src/components/Polaroid_
    - Edite _Polaroid.css_. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t01/021...t01/022#diff-05c60b9e01ecd029fbe4f41de197676d)
    - Edite _Polaroid.jsx_, para adicionarmos um evento de click na imagem. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t01/021...t01/022#diff-b1fe9f5629997c9822ebc466c66c882a)

### Passo a Passo 4
Através das _props_ também é possível passar funções, permitindo assim criar "callbacks" dos seus componentes. Também é possível colocar componentes filhos, dentro do seu componente, através da props especial _children_.

1. Dentro da pasta _src/components/Polaroid_, edite _Polaroid.jsx_, para adicionarmos outras _props_. [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t01/022...t01/023#diff-b1fe9f5629997c9822ebc466c66c882a)
2. Edite o arquivo _App.js_ [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t01/022...t01/023#diff-c3591d08cd74f82db37f053b1fa9fe03)


Branch Final: [**t01/01**](https://github.com/douglasfernandesjr/papReact/tree/t00/01) 
Para ver as alteraçoes veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papReact/compare/t00/02...t01/01)


### Passo a Passo 5

Também podemos renderizar múltiplos componentes, com base em um array.

1. Dentro da pasta _src/components_, crie a pasta _PolaroidList_.
2. Dentro da pasta _src/components/PolaroidList_.
    - Crie o arquivo _PolaroidList.jsx_ [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t01/023...t01/024#diff-deab217ae36cb002cf020ec17220e7a5).
    - Crie o arquivo _index.js_ [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t01/023...t01/024#diff-9466301397a6cc3b60fb93eb6ec484e8).
3. Edite o arquivo _App.js_, para usar o novo componente [DIFF](https://github.com/douglasfernandesjr/papReact/compare/t01/023...t01/024#diff-c3591d08cd74f82db37f053b1fa9fe03)

## Desafio

Façam um jogo da velha em ReactJS.


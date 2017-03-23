# Navegando com History API

Nós já configuramos o Router para o momento em que acessamos o endereço padrão. Quando o endereço na barra de navegação finalizar com a barra, deverá acessar o componente padrão representado pela variável App, conforme definimos no index.js.

```js
ReactDOM.render(
  (<Router>
    <Route path="/" component={App}>
    <Route path="/autor"/>
    <Route path="/livro"/>
  </Router>),
  document.getElementById('root')
);
```

Atualmente, ao clicarmos no link de "Autor", configuramos para que a URL seja alterada e ganhe uma hashbang (#).

```html
<div i="menu">
    <div className="pure-menu">
        <a className="pure-menu-heading" href="#">Company</a>
        <ul className="pure-menu-list">
            <li className="pure-menu-item"><a href="#" className="pure-menu-link">Home</a></li>
            <li className="pure-menu-item"><a href="#" className="pure-menu-link">Autor</a></li>
            <li className="pure-menu-item"><a href="#" className="pure-menu-link">Livro</a></li>
        </ul>
```

O React Router atualmente lida desta maneira com os links e a URL no navegador. Por default, ele usará o hash history do navegador e modifica o que acontecerá na tela em função do que vem depois do #. Mas por enquanto, nada acontece na tela, porque não configuramos as rotas.

Primeiramente, modificaremos a forma como a URL aparece no navegador. Esta forma é feia e a partir do HTML 5, a forma ficou depreciada. Nosso objetivo é que ao clicarmos no link de "Autor", apareça autor na URL também. Para isto, queremos que o React Router exporte uma outra classe que se chama browserHistory.

```js
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
import './index.css';
import {Router,Route,browserHistory} from 'react-router';
```

Além do hash history, importamos o browserHistory. Também usaremos uma propriedade do Router chamada history na qual definiremos como queremos trabalhar com o histórico no React.

```js
ReactDOM.render(
  (<Router history={browserHistory}>
    <Route path="/" component={App}>
    <Route path="/autor"/>
    <Route path="/livro"/>
  </Router>),
  document.getElementById('root')
);
```

Esta alteração já funcionará no navegador. Para que a URL contenha a palavra autor, vamos adicionar o componente AutorBox no caminho referente.

```js
<Route path="/autor"/ component={AutorBox}/>
```

Representamos toda parte de admin do autor. Depois, iremos importar o AutorBox.

```js
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
import AutorBox from './Autor';
import './index.css';
import {Router,Route,browserHistory} from 'react-router';
```

Definimos que o arquivo é o Autor.js, que especifica o AutorBox:

```js
export default class AutorBox extends Component {

    constructor() {
      super();
      this.state = {lista : []};
    }
//...
```

Caso não tivéssemos utilizado apenas o AutorBox, não teríamos a opção de referenciar apenas um componente que mostraria a tela do autor. Podemos observar qual é a relevância do Box, a menos que você trabalhe apenas com um único elemento. Também não queremos que a página de cadastro de autores apareça por padrão. No arquivo App.js, vamos alterar a div main. Atualmente, ela está assim:

```html
<div id="main">
    <div className="header">
      <h1>Cadastro de Autores</h1>
    </div>
    <div className="content" id="content">
      <AutorBox/>
    </div>
</div>
```

Vamos retirar o AutorBox e alterar o cabeçalho:

```html
<div id="main">
    <div className="header">
      <h1>Bem-vindo ao sistema</h1>
    </div>
    <div className="content" id="content">
    </div>
</div>
```

![image](https://cloud.githubusercontent.com/assets/14116020/24229152/fe56ea9e-0f56-11e7-958a-cb4e7794c980.png)

Agora, queremos que o formulário de cadastro de autor apareça quando clicarmos em "Autor".

A primeira solução que podemos fazer é substituir # por /autor.

```html
<li className="pure-menu-item"><a href="/autor" className="pure-menu-link">Autor</a></li>
```

Ao clicarmos no link "autor", seremos levados para o formulário de cadastro.

![image](https://cloud.githubusercontent.com/assets/14116020/24229162/0e50f688-0f57-11e7-9452-99a746fb6208.png)

Porém, temos dois pontos negativos: o primeiro é que ele está fazendo uma requisição real.

![image](https://cloud.githubusercontent.com/assets/14116020/24229172/1782e1b2-0f57-11e7-95a2-2456b18bb64a.png)

O segundo aspecto é que o layout não foi mantido. Isto nós iremos resolver posteriormente. Vamos resolver o problema da requisição agora.

Para que tudo funcione bem, nossos links deveriam disparar um evento JavaScript, que estivesse linkado com React Router. Ao clicarmos em um link, queremos alterar somente a URL do navegador, sem fazer a requisição e queremos que o novo componente seja renderizado. Para não precisarmos programar o JavaScript, faremos da seguinte forma: no arquivo App.js, importaremos um componente do React Router que recebe o nome de Link.

```js
import React, { Component } from 'react';
import './css/pure-min.css';
import'./css/side-menu.css';
import {Link} from 'react-router';
import AutorBox from './Autor';
```

Esta importação já irá gerar o link, com o evento do JavaScript linkado com o React Router. E nos links, substituiremos a href pelos Link to

```html
<div i="menu">
    <div className="pure-menu">
        <a className="pure-menu-heading" href="#">Company</a>
        <ul className="pure-menu-list">
            <li className="pure-menu-item"><Link to="#" className="pure-menu-link">Home</Link></li>
            <li className="pure-menu-item"><Link to="#" className="pure-menu-link">Autor</Link></li>
            <li className="pure-menu-item"><Link to="#" className="pure-menu-link">Livro</Link></li>
        </ul>
```

Observe que também fechamos com o </Link>.

Veremos o que acontecerá na nossa tela. Não queremos que exista um requisição real.

![image](https://cloud.githubusercontent.com/assets/14116020/24229188/31118e8a-0f57-11e7-8224-e16e99881601.png)

Não teve uma requisição para /autor. É API que nos retorna o JSON de autores. Quando usamos o a href nos links, diversas requisições eram feitas, incluindo para autor e bundle.js, porque foi necessário carregar a página novamente. Por isso, usaremos o componente Link. Desta forma, só será feita uma requisição em "Autor", que irá consultar os dados.

Veja como usar o Link foi fundamental. Nós já fizemos a relação entre a URL e o AutorBox e usamos a browserHistory. Nós aprimoramos mais a navegação.

Mais adiante, resolveremos a parte de manter o layout.
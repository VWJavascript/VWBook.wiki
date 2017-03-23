# Rotas filhas e index route

Nós começamos a resolver o problema de rotas, já definimos os links que estão associados com os eventos do Router. Ao clicarmos em "Autor" no menu da lateral, não precisamos fazer uma requisição completa, ou seja, não precisamos buscar a tela inteira novamente. Era o que queríamos.
Porém, estamos tendo um comportamento diferente do que esperávamos referente ao layout. Nós queríamos que o componente do "Autor" fosse renderizado como um filho do "Home" e tivesse o layout principal da aplicação. A boa notícia que o Router oferecesse isso pronto.

Em vez de criarmos rotas independentes de "Autor" e "Livro". Agora, iremos associá-las com o componente principal: o App.

Atualmente, o render do index.js está assim:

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

Com a associação, o trecho ficará assim:

```js
ReactDOM.render(
  (<Router history={browserHistory}>
    <Route path="/" component={App}>
      <Route path="/autor"/ component={AutorBox}>
      <Route path="/livro"/>
    </Route>
  </Router>),
  document.getElementById('root')
);
```

Desta forma, as rotas de autor e livro se tornaram filhas do Route da aplicação, ou seja, /.

Vamos fazer um último ajuste nos links do App.js. Adicionaremos o /, /autor e /livro:

```html
<div i="menu">
    <div className="pure-menu">
        <a className="pure-menu-heading" href="/">Company</a>
        <ul className="pure-menu-list">
            <li className="pure-menu-item"><Link to="#" className="pure-menu-link">Home</Link></li>
            <li className="pure-menu-item"><Link to="/autor" className="pure-menu-link">Autor</Link></li>
            <li className="pure-menu-item"><Link to="/livro" className="pure-menu-link">Livro</Link></li>
        </ul>
```

No navegador, ao clicarmos em cada link, o endereço da URL será alterado corretamente, mas não surgirá o formulário.

Mas até aqui, não resolveremos o nosso problema. Quando usamos as rotas filhas, elas são passadas como argumentos de um componente, no nosso caso é o App. Nós especificamos que quando for /autor será usado o AutorBox - que será passado como argumento do componente App. Sempre falamos em argumentos, ele estará relacionado com a variável props que herdamos no componente do React.

Nós comumente usamos o props acompanhado do id e do label, por exemplo na seguinte linha do InputCustomizado.js:

```html
<label htmlFor={this.props.id}>{this.props.label}</label>
```

Os argumentos serão passados por quem estiver usando o nosso componente. Se o argumento for passado como atributo da tag, você usará com o nome. Mas no caso do index.js, nós temos uma rota que é filha de um outra rota. Isto é convertido para o component como um filho de um componente principal. E o React já é preparado para situações assim, permitindo o acesso dos filhos com o uso da propriedade children. Vamos adicioná-lo então:

```html
<div id="main">
    <div className="header">
      <h1>Bem-vindo ao sistema</h1>
    </div>
    <div className="content" id="content">
      {this.props.children}
    </div>
</div>
```

Agora, quando clicarmos em "Autor" já visualizaremos o formulário.

![image](https://cloud.githubusercontent.com/assets/14116020/24229630/538390ec-0f59-11e7-8d05-9cce6aeb12e8.png)

Não acontecerá o mesmo se clicarmos em "Livro", porque ainda não o associamos a nenhum componente. Mas a aplicação se aproxima do que esperamos.

Então, é para isto que servem as rotas filhas, nos oferecendo a opção de associarmos componentes como filhos de outros componentes, e assim, vamos montando o layout como quebra-cabeça. Esta é a ideia do React.

Ao receber um layout no Photoshop, sugiro que você escreva o HTML do layout para ter uma ideia completa e depois, minha sugestão é que ele seja quebrado em diferentes componentes para sua aplicação. Ou seja, pensar de fora para dentro e então, decida quem será filho de quem.

Vamos cuidar um detalhe. Enquanto visualizamos a nossa tela, vemos a mensagem "Bem-vindo ao sistema". No entanto, queremos que no link "Autor" apareça "Cadastro de Autores". Então, teremos que associar o header do miolo da página ao componente.

Logo, iremos mover a div onde foi incluída a mensagem Bem-vindo ao sistema para o AutorBox, no Autor.js.

```js
render(){
  return (
    <div>
      <div className="header">
        <h1>Cadastro de autores</h1>
      </div>
      <div className="content" id="content">
        <FormularioAutor/>
        <TabelaAutores lista={this.state.lista}/>
      </div>
    </div>
  );
}
```

No arquivo App.js, queremos que o Bem-vindo ao sistema se torne um novo componente que é a "Home". E a div onde a mensagem estava antes, basicamente, acessará o filho por meio do children.

```html
<div id="main">
  {this.props.children}
</div>
```

Em seguida, criaremos o Home.js.

```js
import React,{Component} from 'react';

export default class Home extends Component{
    render(){
      return (

        <div className="header">
          <h1>Bem-vindo ao sistema</h1>
        </div>
        <div className="content" id="content">
        </div>
      );
    }
```

Retornaremos o HTML relativo à Home. No caso, removemos o children porque ele não será necessário. Como o AutorBox não é mais referenciado no App.js, então não precisamos mais importá-lo.

```js
import React, { Component } from 'react';
import './css/pure-min.css';
import './css/side-menu.css';
import {Link} from 'react-router';
```

Para não cair no mesmo erro anterior, o JSX é uma extensão do JavaScript que suporta XML como parte da linguagem. O JML só tem um pai, no nosso caso teremos que ter uma div que envolva as outras duas.

```js
import React,{Component} from 'react';

export default class Home extends Component{
    render(){
      return (
        <div>
          <div className="header">
            <h1>Bem-vindo ao sistema</h1>
          </div>
          <div className="content" id="content">
          </div>
        </div>
      );
    }
}
```

No index.js, precisaremos importar o componente Home.

```js
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
import AutorBox from './Autor';
import Home from './Home';
import './index.css';
import {Router,Route,browserHistory} from 'react-router';
```

A Home seria uma nova rota filha de /.

```html
<Route path="/" component={Home}/>
```

O ReactDOM.render() ficou da seguinte forma:

```js
ReactDOM.render(
  (<Router history={browserHistory}>
    <Route path="/" component={App}>
      <Route path="/" component={Home}/>
      <Route path="/autor"/>
      <Route path="/livro"/>
    </Route>
  </Router>),
  document.getElementById('root')
);
```

Se estamos em /, ele já estará mapeado para App.

Agora, queremos que o default seja a "Home". Pensando nisso, o módulo do IndexRoute será exportado no React Router. Iremos usá-lo com a Home.

```html
<IndexRoute component={Home}/>
```

Com a alteração, o trecho ficará assim:

```js
ReactDOM.render(
  (<Router history={browserHistory}>
    <Route path="/" component={App}>
      <IndexRoute component={Home}/>
      <Route path="/autor"/>
      <Route path="/livro"/>
    </Route>
  </Router>),
  document.getElementById('root')
);
```

Ele não irá mapear para nenhum path. O filho que será passado como argumento, será o que está no IndexRoute. Quando clicarmos em "Home" é o IndexRoute que será acessado também.

Vamos aplicar este recursos diversas vezes quando estivermos desenvolvendo a aplicação com React.

Pensando nas Features principais do React, nós chegamos quase ao fim do nosso curso. Vimos a respeito sobre o state, props, Router, como os componentes se comunicam... Já conseguimos fazer um infinidade de coisas.

Aproveite para treinar sem que eu esteja executando o código ao mesmo tempo. Mais adiante, eu vou deixar o desafio de criar o cadastro do livro. Você fará esta parte contando apenas com a ajuda de um texto de apoio. Mas primeiro faça os exercícios do Router.
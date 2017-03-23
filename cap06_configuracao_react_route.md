# Configuração React Route

Na última aula, trabalhamos com a refatoração do nosso sistema. Nós isolamos o componente de autor. Criamos um arquivo com várias classes que são específicas na parte de administração do autor, incluindo uma classe que representa o formulário e outra que representa a tabela com os dados. Temos o AutorBox que é o nosso wrapper e une os dois componentes citados. Tentamos manter nele tudo o que se refere ao estado compartilhado. Se estes não estivessem no AutorBox, cada um dos componentes teriam que se inscrever no evento para então, reagir a mudança de estado.

Inclusive, a nossa última refatoração utilizou uma biblioteca que faz o "meio de campo" entre a mensageria, que publica a mensagem no tópico e que será recebida por componentes inscritos nos canais.

Espero que o seu código esteja funcionando até aqui.

Atualmente, acessamos o index do sistema no localhost:3000 e caímos no cadastro de autores. Esta deveria ser a nossa "Home" por enquanto.

![image](https://cloud.githubusercontent.com/assets/14116020/24228798/2f67cb3c-0f55-11e7-90b8-b9d6ffa3b42c.png)

Mas nós precisamos incluir um cadastro de livros também, que será acessada ao clicarmos no link "Livros" no menu da lateral. Para isto, uma opção seria criar um novo arquivo na pasta raiz chamado livros.html. Poderíamos mover uma cópia do código do index.html para ele. O novo arquivo ficaria assim:

```html
<doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale-1">
    <link rel="shortcut icon" href="./src/favicon.ico">
    <title>React App</title>
  </head>
  <body>
    <div id="root"></div>
  </body>
</html>
```

Após aproveitarmos o código, teríamos que encontrar uma forma de que ele chamasse um JavaScript relativo ao carregamento da tela de cadastro de livros. Nós vimos que não será possível fazer isso com o react-creact-app. Ele não nos permite ficar customizando, dando vários arquivos de entrada de navegação.

Mas, se escrevermos na barra de endereço localhost:3000/livro.html, ele encontrará o nosso arquivo.

![image](https://cloud.githubusercontent.com/assets/14116020/24228818/41883e28-0f55-11e7-874e-0274efb3e0e5.png)

Veremos, no entanto, que não haverá nenhuma alteração no código, incluindo o trecho referente ao bundle.js com todo o código que escrevemos junto em um único arquivo JavaScript, que será rodado no navegador.

Mesmo que esta fosse uma solução possível, nós queremos uma Single-page app. Não queremos ficar recarregando a tela continuamente.

Vamos analisar outro assunto. Trabalharemos com o index.js, que leva o nosso App.js. Atualmente, o index também leva o AutorBox. Adicionaremos por enquanto, o pseudocódigo LibroBox.

```html
<div id="main">
    <div className="header">
      <h1>Cadastro de Autores</h1>
    </div>
    <div className="content" id="content">
      <AutorBox/>
      <LivroBox/>
    </div>
</div>
```

Mas se deixássemos o código da forma como está, ficaria confuso. Ora queremos que o AutorBox seja mostrado, ora queremos que o LivroBox seja exibido. Mesmo em um Single-page App precisaríamos ficar manipulando a URL, por exemplo, alterando o endereço depois da /:

* localhost:3000/autor
* localhost:3000/livro

Buscaríamos uma forma de manipular o endereço da barra, sem necessariamente recarregar a página. Uma maneira é com a history api utilizada desde o HTML 5. A questão é: como o App.js saberia que ao trocarmos a URL, ora seria preciso mostrar o AutorBox, ora seria preciso mostrar o LivroBox? Ficaríamos em problemas.

Os links do menu lateral teriam que disparar um JavaScript que mudasse a URL e carregasse na tela, o componente solicitado por nós. Ao clicarmos em "Livro", por exemplo, ele carregaria componente aos livros. Seria necessário escrever um código trabalhoso. O que estamos falando aqui é, em função da URL, mudar o componente. E nos casos em que a URL estivesse vazia, teríamos que definir o componente igualmente.

Removeremos o LivroBox.

O que de fato estamos falando é sobre Roteamento, queremos que o React tenha suporte para rotas. Esperamos que ao clicar no link, mude a URL do navegador e a tela seja alterada. O Angulo tem um framework bastante completo e já oferece isso, enquanto o React não tem o roteamento pronto por padrão - ele lidará apenas com a View. Mas como é esperado que quem trabalhe com React, também entrará numa Single-page App, criaram um projeto que se integra perfeitamente chamado React Router. Nós iremos utilizá-lo agora.

![image](https://cloud.githubusercontent.com/assets/14116020/24228832/58e14efc-0f55-11e7-8e3d-9d5bc2396ab6.png)

Atualmente, o [react-router](https://github.com/ReactTraining/react-router) possui mais de 17 mil estrelas (até novembro de 2016) e está na versão 3.0.0.

No GitHub do React Router encontraremos um tutorial de como instalar. Nós já começaremos a trabalhar com ele.

Para instalá-lo, usaremos o comando npm install --save react-router. Nós sempre passamos o argumento --save, para que ele altere o package.json e no fim do build do projeto, ele gere o pacote de instalação. O React Router está instalado. Se você quiser se certificar, poderá verificar se existe o arquivo react-router dentro da pasta node_modules. Agora, o que precisamos é começar a configurar as nossas rotas.

Primeiramente, vamos configurar o arquivo App.js que exporta a classe App. No entanto, não queremos mais renderizar diretamente o componente <App />. Preferimos que seja renderizado um componente do roteador, no nosso caso, será o React Router - que é um componente do React. Logo, nós iremos importar dois componentes:

```js
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
import './index.css';
import {Router,Route} from 'react-router';

ReactDOM.render(
  <Router>
  </Router>,
  document.getElementById('root')
);
```

Precisamos especificar quem queremos importar e por isso, adicionamos o {Router,Route}. Em seguida definiremos as rotas do projeto.

```js
ReactDOM.render(
  (<Router>
    <Route path="/" component={App}/>
    <Route path="/autor"/>
    <Route path="/livro"/>
  </Router>),
  document.getElementById('root')
);
```

Quando o endereço for padrão, ele terá uma outra propriedade chamada component, e queremos que seja renderizado o HTML que está linkado com o objeto exportado App. Se ele for uma classe do React, haverá uma classe dentro. Incluímos já o path para quando clicarmos em "autor" ou em "livro". Os caminhos ficarão vazios, porque não programamos ainda o "Livro".

Em geral, é de boa prática adicionar parênteses () em casos que quebramos a linha. Desta forma, ficará visualmente mais simples compreender que se trata de uma única expressão.

Por enquanto, nossa aplicação funciona normalmente no navegador, mas já veremos uma diferença na URL do campo de endereço.

![image](https://cloud.githubusercontent.com/assets/14116020/24228859/7e7b1d6e-0f55-11e7-9e7c-64d455a99947.png)

Essa alteração foi feita, porque não autorizamos que ele mexa no history api. Ele está utilizando um estratégia mais antiga de adicionar hashbang (#), que é específica do Router.

Até aqui nós já instalamos o Router e começamos a ver o que teremos que fazer.

Mais adiante continuaremos com as configurações. Ainda precisaremos associar o Router para no encaminhar para a tela dos autores.

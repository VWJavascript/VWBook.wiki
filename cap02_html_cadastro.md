# HTML Cadastrado

Agora que já conseguimos importar o pure-css, aplicamos o CSS do projeto e já adicionamos o componente do React funcionando, vamos deixar a tela central com o conteúdo do cadastro.

![image](https://cloud.githubusercontent.com/assets/14116020/24083536/5d72a718-0cb7-11e7-842a-22901dcc4969.png)

Nós criamos um único componente, chamado App que está sendo utilizado pelo arquivo index.js. Trata-se de uma classe que herda de Component. Também implementamos o método render().

Em seguida, queremos adicionar o nosso cadastro e não o conteúdo que visualizamos na parte central.

Vamos começar fazendo algumas alterações no header. Depois, retiraremos a classe content, que contem o conteúdo atual da parte central da página.

```html
< div id="main">
    <div className="header">
        <h1>Home</h1>
    </div>
</div>
```

Vamos alterar o número de itens do menu da lateral. Dentro da <ul>, deixaremos um <li> apenas para "Autores" e "Livros".

```html
<ul className="pure-menu-list">
    <li className="pure-menu-item"><a href="#" className="pure-menu-link">Home</a></li>
    <li className="pure-menu-item"><a href="#" className="pure-menu-link">Autor</a></li>
    <li className="pure-menu-item"><a href="#" className="pure-menu-link">Livro</a></li>
</ul>
```

Agora, o nosso menu ficará assim:

![image](https://cloud.githubusercontent.com/assets/14116020/24083541/7ee128c0-0cb7-11e7-98b6-e21e068e14ef.png)

Temos um Websocket rodando que o servidor do create-react-app fornece.

![image](https://cloud.githubusercontent.com/assets/14116020/24083544/87f970ac-0cb7-11e7-90b4-17cf03739e90.png)

Tudo o que é alterado no editor, ele já publicará as mudanças.

Para nossa primeira página de cadastro, vamos mudar o texto do <h1> para "Cadastro de autores".

```js
< div id="main">
    <div className="header">
        <h1>Cadastro de autores</h1>
    </div>
</div>
```

Temos agora que adicionar o HTML do cadastro. Como suponho que este código não será uma novidade para você, foi disponibilizado nos exercícios (ou aqui o trecho referente ao código.

Iremos copiar o código que começa a partir da linha <div id="main">, depois adicionaremos no arquivo App.js.

Se rodarmos no navegador, veremos os campos para o cadastro de autores.

![image](https://cloud.githubusercontent.com/assets/14116020/24083549/9f93afe8-0cb7-11e7-9cee-259d4c61c7d2.png)

Ao clicarmos dentro dos campos e digitarmos os dados, eles serão enviados para a aplicação. Se tivermos problema de autenticação, o usuário precisa ver uma mensagem. E quando o dado for salvo, queremos que apareça na tabela abaixo com a listagem - que deverá ser dinâmica. No código atual, a listagem ainda é dinâmica.

Sem o JSX, teríamos que ser verdadeiros "guerreiros" para conseguir criar tudo o que planejamos fazer. O JSX é extremamente importante para os nosso projetos com o React.

Mais adiante, o nosso cadastro já ganhará vida.

# Listagem de livro

Desafiamos você a implementar o cadastro de livros sozinho. Se você não tentou fazer, eu recomendo que você faça agora. Se você se estressar e a aplicação não funcionar, será um experiência positiva. Aprender errando é parte do processo. Tentar fazer para o livro o mesmo que fizemos no cadastro de autores, e ir encaixando as coisas. Caso você tenha tentado fazer e agora, está aqui para conferir se o que fez está correto, é positivo também. Veremos agora como implementar o cadastro de livros.

O menu está funcionando, ao clicarmos em Home aparecerá a mensagem "Bem-vindo ao sistema" e quando clicarmos em "Autor", teremos o cadastro de autores. No entanto, quando clicamos em "Livro" ainda não aparecerá nada.

Em vez de começarmos a criar o arquivo do livro, e depois, escrever o formulário e a tabela do livro, começaremos pelo ponto em que queremos usar o componente. Como não temos ele pronto, será gerado o erro. Nós implementaremos o código com base no erro gerado. Acho que é uma maneira de criarmos o mínimo de código que seja o suficiente para termos a funcionalidade implementada.

Temos a rota para o livro. Queremos que ao clicarem no link correspondente, que seja invocado o render do componente LivroBox que iremos criar. Nós não inventaremos o Box do nada. Usaremos o mesmo conceito de formulário e tabela para os autores. Também usaremos um Higher-Order component para manter o estado e usar os componentes para a View.

Vamos importar o LivroBox do módulo Livro que escreveremos.

```js
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
import AutorBox from './Autor';
import LivroBox from './Livro';
import Home from './Home';
import './index.css';
import {Router,Route,browserHistory} from 'react-router';
```

Teremos um problema na hora de compilar, porque tentamos rodar um módulo que não existe ainda.

Em seguida, criaremos o arquivo Livro.js dentro do src. Com o novo arquivo, já não teremos problema com a compilação.

Nós vamos programar o Livro.js com base no que foi feito no Autor.js. Os imports copiaremos todos. Vamos gerar o arquivo baseado em copy and paste propositalmente. Trata-se de uma maneira padrão de aprendizado. Você começa copiando o código, até ir se familiarizando com o que é feito e o trabalho ficando mais fluido. Chegará o momento que você estará proficiente na tecnologia.

Nós exportaremos como default a chalsse LivroBox, usando o mesmo nome citado em index.js. Iremos herdar de Component, porque ele precisa ser um componente do React. Depois, incluiremos o render() e o return().

```js
export default class LivroBox extends Component {
  render(){
    return (
      <div>
        <div className="header">
          <h1>Cadastro de livros</h1>
        </div>
        <div className="content" id="content">
        </div>
      </div>
    );
  }   
}
```

Inserimos a div com o header que levará o cabeçalho Cadastro de livros. Como não temos o formulário nem a tabela, deixamos o espaço vazio.

Agora, quando clicarmos no link de "Livro", já veremos o cabeçalho "Cadastro de Autor".

![image](https://cloud.githubusercontent.com/assets/14116020/24230894/49aad614-0f60-11e7-8f4f-7cc3d727bcbd.png)

Vamos então, implementar a nossa tabela de livro.

```html
<div>
  <div className="header">
    <h1>Cadastro de livros</h1>
  </div>
  <div className="content" id="content">
    <TabelaLivros lista={this.state.lista}/>
  </div>
</div>
```

Nós não vamos inventar e copiaremos a classe TabelaAutores do arquivo Autor.js.

```js
class TabelaAutores extends Component {

  render() {
    return(
                  <div>
                    <table className="pure-table">
                      <thead>
                        <tr>
                          <th>Nome</th>
                          <th>email</th>
                        </th>
                      </thead>
                      <tbody>
                        {
                          this.props.lista.map(function(autor){
                            return (
                              <tr key={autor.id}>
                                <td>{autor.nome}</td>
                                <td>{autor.email}</th>
                              </tr>
                            );
                          })
                        }
                      </tbody>
                    </table>
                  </div>
          );
        }
```

O seguinte trecho será adicionado abaixo do return() no Livro.js, com pequenos ajustes. Onde estava escrito TabelaAutores será TabelaLivros. E na tag <tr>, teremos o Título, o Preço e o Autor. Copiaremos a tabela, porque faremos para o "Livro" algo bem semelhante do que fizemos para o "Autor".

```js
import InputCustomizado from './componentes/InputCustomizado';
import PubSub from 'pubsub-js';
import TratadorErros from './TratadoErros';

class TabelaLivros extends Component {

  render() {
    return(
                  <div>
                    <table className="pure-table">
                      <thead>
                        <tr>
                          <th>Título</th>
                          <th>Preço</th>
                          <th>Autor</th>
                        </th>
                      </thead>
                      <tbody>
                        {
                          this.props.lista.map(function(livro){
                            return (
                              <tr key={livro.id}>
                                <td>{livro.titulo}</td>
                                <td>{livro.preco}</th>
                                <td>{livro.autor.nome}</th>
                              </tr>
                            );
                          })
                        }
                      </tbody>
                    </table>
                  </div>
          );
        }
```

Na lista de livros, iremos adicionar o id, titulo e o preco e o autor.nome. A aplicação está rodando no localhost:8080/api/livros

![image](https://cloud.githubusercontent.com/assets/14116020/24230916/6c605f80-0f60-11e7-9551-4d38ba72ba61.png)

A propriedade autor possui outro objeto, que representam as informações dos autores.

O código compilou tranquilamente, mas não está aparecendo nada no navegador. No console, veremos a seguinte mensagem:

```
Uncaught TypeError: Cannot read property 'lista' of null
```

Ele não conseguiu ler a propriedade lista. De fato, ainda não a passamos para o componente de livros.

Nós passamos um argumento para a tabela de livros, mas não incializamos a variável listado estado. Então, estamos passando nulo e quando compilamos não é possível ler a lista.

Precisaremos guardar a lista dentro da variável state do LivroBox. No Box do Autor.js, já temos o componentDidMount()

```js
constructor() {
  super();
  this.state = {lista : []};
}
componentDidMount(){
  $.ajax({
      url:"http//localhost:8080/api/autores",
      dataType: 'json',
      sucess:function(resposta){
        this.setState = ({lista:resposta});
      }.bind(this)
    }
  );

  PubSub.subscribe('atualiza-lista-autores', function(topico,novaLista){
    this.setState({lista:novaLista});
  }.bind(this));
}
```

Vamos copiar este trecho do constructor() até o PubSubpara o Livro.js. Faremos algumas adaptações. A URL que iremos buscar será de livros, também iremos nos inscrever no evento atualiza-lista-livros

```js
export default class LivroBox extends Component {
constructor() {
  super();
  this.state = {lista : []};
}
componentDidMount(){
  $.ajax({
      url:"http//localhost:8080/api/livros",
      dataType: 'json',
      sucess:function(resposta){
        this.setState = ({lista:resposta});
      }.bind(this)
    }
  );

  PubSub.subscribe('atualiza-lista-livros', function(topico,novaLista){
    this.setState({lista:novaLista});
  }.bind(this));
}

//...
```

Com isso, já conseguiremos visualizar a lista na página da aplicação.

![image](https://cloud.githubusercontent.com/assets/14116020/24230948/942df392-0f60-11e7-81eb-56a3ccc76904.png)

Nós aqui, não fizemos nada de novo. Nossa tabela está funcionando e mais adiante implementaremos a parte de cadastro do livro.
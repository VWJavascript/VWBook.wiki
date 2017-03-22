# Higher order components

Eu deixei um desafio para você: entender o que estava acontecendo no código para que ao clicarmos no botão "Gravar", as informações inseridas no formulário não fossem adicionadas na tabela. Os dados foram gravados, mas lista não foi atualizada. Vamos entender o motivo.

Quando estamos no componente de formulário no arquivo App.js,

```html
<div id="main">
    <div className="header">
      <h1>Cadastro de Autores</h1>
    </div>
    <div className="content" id="content">
      <FormularioAutor/>
      <TabelaAutores/>
    </div>
</div>
```

Observe que o FormularioAutor e TabelaAutores não possuem vínculos. Quando gravamos um autor, vamos até o callback de success, em Autor.js e chamamos o setState que irá alterar o estado do componente FormularioAutor.

```js
enviaForm(evento){
  evento.preventDefault();
  $.ajax({
     url:'http://localhost:8080/api/autores',
     contentType:'application/json',
     dataType:'json',
     type:'post',
     data: JSON.stringify({nome:this.state.nome,email:this.state.email,senha:this.state.senha}),
     success: function(resposta){
       this.setState({lista:resposta});        
     }.bind(this),
     error: function(resposta){
       console.log("erro");
     }      
   });
 }
```

Dentro do setState temos um JSON com a variável lista e a resposta que é a nova listagem. Porém, anteriormente, tudo estava no App.js, a tabela tinha acesso à listagem, da mesma forma que o formulário de autores. Agora, quem tem a acesso à tabela é apenas o componente TabelaAutores. Este é um problema comum em aplicações que usam o React. Não será anormal ter um estado que seja necessário acessado de alguma forma pela tabela. E o mesmo estado deverá ser acessado por outro componente. Precisamos encontrar a maneira de que esse acesso seja possível!

Primeiramente, precisaremos conectar os componentes FormularioAutor e TabelaAutores, faremos isso criando um novo componente chamado AutorBox. O nome Box é comumente usado em casos como este, em que um componente será responsável por unir outros mais.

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

Também vamos alterar as importações que são feitas.

```js
import React, { Component } from 'react';
import './css/pure-min.css';
import'./css/side-menu.css';
import AutorBox from './Autor';
```

Nós teremos que trabalhar mais no isolamento. Como o arquivo App.js só precisará do acesso ao AutorBox, não iremos exportar nada. Vamos retirar o export da classe TabelaAutores no Autor.js.

```js
class TabeleAutores extends Component{

}
```

Em seguida, adicionaremos no fim do arquivo a nova classe que exportaremos por default. Ela receberá o nome de AutorBox e será um componente, logo, recebrá o método render().

```js
export default class AutorBox extends Component{
  render() {
    return(
      <FormularioAutor/>
      <TabelaAutores/>
    );
  }
}
```

Agora, o AutorBox conectará os dois. Mas teremos problemas na compilação.

![image](https://cloud.githubusercontent.com/assets/14116020/24212491/4e9384a2-0f0e-11e7-8cd4-b4ee71064710.png)

Isso aconteceu porque o nosso JSX não considerado válido. E ele deveria ter apenas um pai, nós agora temos dois. Teremos que envolver os dois componentes. Uma solução é mover a div de content. Outra solução possível, é colocar o FormularioAutor e o TabelaAutores dentro de uma div.

```js
export default class AutorBox extends Component{
  render() {
    return(
      <div>
        <FormularioAutor/>
        <TabelaAutores/>
      </div>
    );
  }
}
```

A compilação será bem-sucedida. Os dois estão no mesmo lugar e a aplicação rodará no navegador. Agora, precisamos que a listagem seja acessível para as duas pontas. Por isso, a listagem não poderá pertencer apenas à tabela de autores, para que ela seja atualizada com o cadastro de um novo autor.

Então, moveremos o constructor() e o componentDidMount() para o AutorBox.

```js
export default class AutorBox extends Component {

  constructor() {
    super();
    this.state = {lista : []};
  }

  componentDidMount(){  
      $.ajax({
          url:"http://localhost:8080/api/autores",
          dataType: 'json',
          success:function(resposta){    
            this.setState({lista:resposta});
          }.bind(this)
        }
      );
  }

  render() {
    return(
      <div>
        <FormularioAutor/>
        <TabelaAutores/>
      </div>
    );
  }
}
```

Como não temos mais a variável que representa a lista, teremos algum problema.

![image](https://cloud.githubusercontent.com/assets/14116020/24212529/69a5f108-0f0e-11e7-99b9-19489150bba6.png)

Apareceu uma mensagem de erro no console.

O estado da lista saiu da tabela. No entanto, precisamos que a tabela receba a lista como argumento. Nós já fizemos isto no InputCustomizado.js. Por isso, resolveremos o problema adicionando o this.state.lista.

```html
<div>
  <FormularioAutor/>
  <TabelaAutores lista={this.state.lista}/>
</div>
```

Estamos declarando que a tabela de autores depende da variável lista que está no state do AutorBox.

Precisaremos corrigir um detalhe na tabela de autores. Os argumentos que passamos para dentro de um componente ficam disponíveis na variável props, que possui um JSON criado dinamicamente. Vamos adicioná-la no tbody um pouco acima do AutorBox.

```js
<tbody>
  {
    this.props.lista.map(functtion(auto){
      return (
        <tr key={autor.id}>
          <td>{autor.nome}</td>
          <td>{autor.email}</td>
        </tr>
        );
    })
  }
</tbody>
```

Agora, no navegador, a listagem já voltará a aparecer, porque já estamos passando os argumentos para a tabela de autores.

Mas continuamos sem ter acesso a lista do formulário, apagamos a linha abaixo do succes, porque nao temos acesso à lista do formulário.

```js
enviaForm(evento){
  evento.preventDefault();
  console.log(this);
  $.ajax({
     url:'http://localhost:8080/api/autores',
     contentType:'application/json',
     dataType:'json',
     type:'post',
     data: JSON.stringify({nome:this.state.nome,email:this.state.email,senha:this.state.senha}),
     success: function(resposta){
     }.bind(this),
     error: function(resposta){
       console.log("erro");
     }      
   });
 }
```

Como podemos resolver isso? A ideia é trabalharmos com desacoplamento no código. Apenas queremos que o formulário diga "eu preciso que você atualize a lista", sem precisar saber como será feito. Porque o nome da variável pode mudar. Por isso, passaremos o argumento para o FormularioAutor que chamaremos de callbackAtualizaListagem. O AutorBox passará como argumento a função atualizaListagem.

```js
render() {
  return(
    <div>
      <FormularioAutor callbackAtualizaListagem={this.atualizaListagem}/>
      <TabelaAutores lista={this.state.lista}/>
    </div>
  );
}
```

Em seguida, criaremos a função atualizaListagem, que receberá como argumento a novaLista. Dentro adicionaremos o setState() e passaremos o lista que deverá ser a novaLista.

```js
atualizaListagem(novaLista) {
  this.setState({lista:novaLista});
}

render() {
  return(
    <div>
      <FormularioAutor callbackAtualizaListagem={this.atualizaListagem}/>
      <TabelaAutores lista={this.state.lista}/>
    </div>
  );
}
```

Por enquanto, a compilação será feito corretamente.

![image](https://cloud.githubusercontent.com/assets/14116020/24212594/9d9584c4-0f0e-11e7-88bc-4245d2d43715.png)

O this ainda não está definido no atualizaListagem. Faremos isto agora, no constructor().

```js
constructor() {
  super();
  this.state = {lista : []};
  this.atualizaListagem = this.atualizaListagem.bind(this);
}
```

Informamos que o atualizaListagem usará o this do React.

Até aqui, o trecho do nosso código está assim:

```js
export default class AutorBox extends Component {

  constructor() {
    super();
    this.state = {lista : []};
    this.atualizaListagem = this.atualizaListagem.bind(this);
  }

  componentDidMount(){  
      $.ajax({
          url:"http://localhost:8080/api/autores",
          dataType: 'json',
          success:function(resposta){    
            this.setState({lista:resposta});
          }.bind(this)
        }
      );
  }

  atualizaListagem(novaLista) {
    this.setState({lista:novaLista});
  }

  render() {
    return(
      <div>
        <FormularioAutor callbackAtualizaListagem={this.atualizaListagem}/>
        <TabelaAutores lista={this.state.lista}/>
      </div>
    );
  }
//...
```

Agora, voltaremos ao enviaForm do FormularioAutor e vamos incluir a seguinte linha dentro do sucess:

```js
this.props.callbackAtualizaListagem(resposta);
```

O sucess ficará assim:

```js
sucess: function(resposta){
  this.props.callbackAtualizaListagem(resposta);
}.bind(this),
erro:function(resposta){
  console.log("erro";)
}
```

Em seguida, faremos um novo teste e cadastraremos os dados do "alemão". Após inserirmos as informações nos campos e clicarmos em "Gravar", o novo cadastro será adicionado na tabela.

![image](https://cloud.githubusercontent.com/assets/14116020/24212641/c6fe087c-0f0e-11e7-98a6-dcc2532ff978.png)

Vamos analisar o que foi feito a partir do FormularioAutor. Ele recebeu como argumento o callbackAtualizaListagem responsável por atualizar a listagem - e que não sabe o nome da função. Mas ele tem a assinatura da função, a resposta.

Se trocarmos o nome da função de atualizaListagem, o formulário não sofrerá nenhuma alteração.

Para continuar com o tema de boa práticas do React, vimos os casos que chamamos de Higher-order Components. São os componentes responsáveis por encapsular um estado que será trabalhado por vários outros componentes e que comumente nomeamos utilizando o sufixo Box. Depois, de criá-lo, podemos passá-lo como argumento. Pode passar como argumento a função que atualizará o estado.

Vamos deixar para você um outro desafio: para resolver o problema de acoplamento, geramos o FormularioAutor que recebeu como argumento o callbackAtualizaListagem. Desta forma diminuímos o acoplamento, mas ainda realizamos um menor que é passado para o formulario do autor. Se por causa dele, tivessemos que atualizar outros itens, poderíamos usar um callback que faria várias coisas ou passaríamos vários callbacks que seriam chamados pelo formulário. Com a tela mais complexa, o gerenciamento de comunicação entre os componentes começará a ficar mais difícil.

Mais adiante, trabalharemos mais o desacoplamento do código. Imagine que em função do FormularioAutor, teríamos que alterar outros componentes. Resolveremos a questão a seguir.
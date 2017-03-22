# Refatorando o cadastro do autor

Na última aula, nós "componentizamos" um pouco mais o nosso sistema. Nós isolamos o controle de Input do formulário, que poderá ser reaproveitado com outros semelhantes. Continuaremos trabalhando no código.

Se analisarmos a classe App, veremos que ela faz diversas coisas. Ela é responsável por renderizar o layout completo do sistema. Nossa aplicação tem o cadastro dos autores, a tabela com as informações gravadas. E como acrescentaremos mais códigos para criar outras telas? Quando trabalhamos com o constructor vimos que muitas informações são mantidas nesta classe.

```js
constructor() {
  super();
  this.state = {lista : [],nome:'',email:'', senha:''};
  this.enviaForm = this.enviaForm.bind(this);
  this.setNome = this.setNome.bind(this);
  this.setEmail = this.setEmail.bind(this);
  this.setSenha = this.setSenha.bind(this);
}
```

O componentDidMount não tem nada a ver com o formulário, mas se refere a tabela. Ou seja, são trabalhadas muitas informações que saem de diferentes lugares. Isto seria uma má prática de código.

Em seguida, nós iremos refatorar o código, reorganizá-lo, e assim, dividir melhor as responsabilidades.

Começaremos com a div de classContent precisamos de um componente que represente o FormularioAutor e TabelaAutores.

```html
<form className="pure-form pure-form-aligned" onSubmit={this.enviaForm} method="post">
  <InputCustomizado id="nome" type="text" name="nome" value={this.state.nome} onChange={this.setNome}/>                                              
  <InputCustomizado id="email" type="email" name="email" value={this.state.email} onChange={this.setEmail}/>                                              
  <InputCustomizado id="senha" type="password" name="senha" value={this.state.senha} onChange={this.setSenha}/>                                                   <div className="pure-control-group">                                  
    <label></label>
    <button type="submit" className="pure-button pure-button-primary">Gravar</button>                                    
  </div>
</form>
```

Temos uma div para o formulário e outra para a tabela.

No arquivo App.js, vamos adicionar um novo import.

```js
import React, { Component } from 'react';
import './css/pure-min.css';
import'./css/side-menu.css';
import $ from 'jquery';
import InputCustomizado from './componentes/InputCustomizado';
import {FormularioAutor,TabelaAutores} from './Autor';
```

Nós iremos importar duas novas classe adiante FormularioAutor e TabelaAutores do módulo Autor.

Em seguida, iremos criar o módulo Autor.js que ficará dentro da pasta src.

No ECMAScript 6, nós podemos importar e exportar classes ou funções. O nosso arquivo JS, começaremos com a exportação da classe FormularioAutor, lembrando que ela será um componente do React.

```js
import React, { Component } from 'react';
import $ from 'jquery';
import InputCustomizado from './componentes/InputCustomizado';

export class FormularioAutor extends Component{
}
export class TabelaAutores extends Component {
}
```

Adicionamos o Component também. Já deixaremos importado o módulo principal React, porque vamos utilizar a marcação HTML na função render() e o JSX exige que ele receba este nome. Trouxemos para este arquivo também o jquery e o InputCustomizado.

Você deve lembrar de que se temos um componente e queremos que ele retorne um HTML que será colocado na View, precisaremos utilizar a função render().

```js
export class FormularioAutor extends Component{
    render() {
        return(
        );
   }
}
```

E traremos para este arquivo a div e o construtor que se referem ao formulário. Nosso código ficará assim:

```js
export class FormularioAutor extends Component{

  constructor() {
    super();
    this.state = {lista : [],nome:'',email:'', senha:''};
    this.enviaForm = this.enviaForm.bind(this);
    this.setNome = this.setNome.bind(this);
    this.setEmail = this.setEmail.bind(this);
    this.setSenha = this.setSenha.bind(this);
  }
    render() {
      return (
        <div className="pure-form pure-form-aligner">
          <form className="pure-form pure-form-aligned" onSubmit={this.enviaForm} method="post">
            <InputCustomizado id="nome" type="text" name="nome" value={this.state.nome} onChange={this.setNome} label="Nome"/>                                              
            <InputCustomizado id="email" type="email" name="email" value={this.state.email} onChange={this.setEmail} label="Email"/>                                              
            <InputCustomizado id="senha" type="password" name="senha" value={this.state.senha} onChange={this.setSenha} label="Senha"/>                                                   
        <div className="pure-control-group">                                  
              <label></label>
              <button type="submit" className="pure-button pure-button-primary">Gravar</button>                                
            </div>
          </form>
          </div>
    //...
```

E tudo que pertence ao componente do formulário no arquivo App.js será apagado. O constructorficará assim:

```js
constructor() {
    super();
    this.state = {lista : []};
  }
```

O componentDidMount() continuará aqui, mas do enviaForm() até o setSenha() será movido para o arquivo Autor.js, na classe FormularioAutor logo abaixo do constructor().

Agora, temos uma classe específica para o formulário.

![image](https://cloud.githubusercontent.com/assets/14116020/24210516/25e0bd3c-0f08-11e7-9472-ab5b31d654ad.png)

Na compilação, não teremos nenhum problema grave. Ele só nos avisa que não temos o cifrão ($) definido no App.js.

Agora, vamos trabalhar com a TabelaAutores.

```js
export class TabelaAutores extends Component{
    render()
        return(
        );
}
```

Depois, vamos pegar a div referente à tabela de autores no App.js, que está na div de content.

```js
export class TabelaAutores extends Component{
    render() {
        return(
                <div>            
                      <table className="pure-table">
                        <thead>
                          <tr>
                            <th>Nome</th>
                            <th>email</th>
                          </tr>
                        </thead>
                        <tbody>
                          {
                            this.props.lista.map(function(autor){
                              return (
                                <tr key={autor.id}>
                                  <td>{autor.nome}</td>
                                  <td>{autor.email}</td>
                                </tr>
                              );
                            })
                          }
                        </tbody>
                      </table>
                    </div>
      );
    }
}
```

Lembre-se que a tabela de autores precisa da variável lista guardada no estado.

Agora, traremos do arquivo App.js, o constructor() e o componentDidMount(), que são relativos a TabelaAutores. Com as alterações, o trecho do arquivo Autor.js ficará assim:

```js
export class TabelaAutores extends Component{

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
```

Agora, já não teremos nenhum problema de compilação.

Se testarmos a aplicação no navegador, veremos que a tela está igual.

![image](https://cloud.githubusercontent.com/assets/14116020/24210568/4da14f80-0f08-11e7-8c26-ab74f92ca4e8.png)

Em uma refatoração, não queremos adicionar novas funcionaldades no sistema. Nós apenas reorganizamos o código e ele deve continuar funcionando da mesma forma. Agora, o App.js só irá definir o layout padrão.

```html
<div id="layout">

          <a href="#menu" id="menuLink" className="menu-link">

              <span></span>
          </a>

          <div id="menu">
              <div className="pure-menu">
                  <a className="pure-menu-heading" href="#">Company</a>

                  <ul className="pure-menu-list">
                      <li className="pure-menu-item"><a href="#" className="pure-menu-link">Home</a></li>
                      <li className="pure-menu-item"><a href="#" className="pure-menu-link">Autor</a></li>
                      <li className="pure-menu-item"><a href="#" className="pure-menu-link">Livro</a></li>


                  </ul>
              </div>
```

A compreensão ficou mais simples.

Antes de seguirmos, tentaremos cadastrar alguém no formulário.

![image](https://cloud.githubusercontent.com/assets/14116020/24210603/629be1d4-0f08-11e7-9670-94d9f7638483.png)

Após clicarmos no botão "Gravar", as informações inseridas do "nico" deveriam aparecer no fim da nossa tabela, mas isso não aconteceu. No entanto, não foi apontado nenhum erro no console. Tente solucionar a questão: por que não deu erro?

Mais adiante, iremos discutir o assunto.
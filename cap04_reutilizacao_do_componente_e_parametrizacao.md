# Reutilização do componente e parametrização

Nós vimos anteriormente que o temos alguma repetições no nosso código. Todo input possui uma label e uma div.

```html
<div id="main">
  <div className="header">
    <h1>Cadastro de Autores</h1>
  </div>
  <div className="content" id="content">
    <div className="pure-form pure-form-aligned">
      <form className="pure-form pure-form-aligned" onSubmit={this.enviaForm.bind(this)} method="post">
      <label htmlFor="nome">Nome</label>
        <input id="nome" type="text" name="nome" value={this.state.nome} onChange={this.setNome}/>  
    </div>
    <div className="pure-control-group">
      <label htmlFor="email">Email</label>
      <input id="email" type="email" value={this.state.email} onChange={this.setEmail} />           
    </div>
    <div className="pure-control-group">
      <label htmlFor="senha">Senha</label>
      <input id="email" type="password" name="senha" value=this.state.senha} onChange={this.setSenha} />           
    </div>                           

//...
```

Nós gostaríamos de mudar um pouco a estrutura. Mas o irá acontecer quando tivermos vários formulários? Teremos que ir em cada um deles e modificá-los. Uma das vantagens de estarmos usando o React é que podemos criar componentes com responsabilidades mais específicas, para termos a chance de reaproveitá-los. No caso do form, poderíamos criar um componente que chamaremos de InputCustomizado

```html
<form className="pure-form pure-form-aligned" onSubmit={this.enviaForm.bind(this)} method="post">
    <InputCustomizado id="nome" type="text" name="nome" value={this.state.nome} onChange={this.setNome}/>
//...
```

Nós adicionamos o id, o type e o value. Com o InputCustomizado poderíamos fazer tudo o que era feito pelo input anterior. Com o React podemos criar componentes que ainda não existem.

Em seguida, criaremos uma nova pasta no src que chamaremos de componentes, dentro vamos gerar um arquivo chamado inputCustomizado.js. Nele, criaremos uma classe que terá o componente do React.

```js
import React, { Component } from `react`;
class InputCustomizado extends Component{

}

<div className="pure-control-group">
  <label htmlFor="nome">Nome</label>
  <input id="nome" type="text" name="nome" value={this.state.nome} onChange={this.setNome}/>

</div>
```

Teremos que importar do módulo do React, ele recebeu este nome, mas poderia ter sido nomeado de outra forma. Porém, o JSX exige que você chame o módulo de React, caso contrário teríamos problema na compilação. Por exemplo, se tivéssemos alterado o nome para MeuAlias e mudássemos o módulo importado também no arquivo App.js, quando tentássemos compilar a aplicação, receberíamos a seguinte mensagem:

![image](https://cloud.githubusercontent.com/assets/14116020/24084542/d5ba24d6-0cca-11e7-9187-86295ca4fa4e.png)

Ou seja, o JSX exige que você nomeie de React o objeto exportado pelo módulo do react.

Esclarecido isso, vamos adicionar a função render().

```js
import React, { Component } from `react`;
class InputCustomizado extends Component{

    render() {
        return(
          <div className="pure-control-group">
            <label htmlFor="nome">Nome</label>
            <input id="nome" type="text" name="nome" value={this.state.nome} onChange={this.setNome}/>
          </div>
      );
    }
}
```

Mas ainda não estamos usando o InputCustomizado e por isso vamos importá-lo no arquivo App.js.

```js
import React, { Component } from 'react';
import './css/pure-min.css';
import'./css/side-menu.css';
import $ from 'jquery';
import InputCustomizado from './componentes/InputCustomizado';
```

Ainda teremos problema na compilação.

![image](https://cloud.githubusercontent.com/assets/14116020/24084549/f1af1e76-0cca-11e7-94c2-dfdb7ea2dd17.png)

Logo, iremos exportar o componente no InputCustomizado.js.

```js
import React, { Component } from `react`;
export default class InputCustomizado extends Component{
}
```

Agora, não teremos mais problemas. Como não tínhamos feito a exportação, o componente não estava sendo encontrado.

O erro não era intuitivo, mas conseguimos resolvê-lo. Mas a aplicação não estará funcionando no navegador. Receberemos a mensagem de erro: Cannoit read property 'nome' of null.

De volta ao InputCustomizado.js, onde nós definimos o estado com a propriedade nome (this.state.nome) e a função chamada setNome? Da maneira como construímos o código, precisaríamos ter um InputCustomizado para cada Input.

No entanto, o nosso objetivo é reutilizar o InputCustomizado no App.js. Tanto para Nome, como para Email e Senha.

```html
<form className="pure-form pure-form-aligned" onSubmit={this.enviaForm} method="post">
  <InputCustomizado id="nome" type="text" name="nome" value={this.state.nome} onChange={this.setNome}/>                                              
  <InputCustomizado id="email" type="email" name="email" value={this.state.email} onChange={this.setEmail}/>                                              
  <InputCustomizado id="senha" type="password" name="senha" value={this.state.senha} onChange={this.setSenha}/>                                                  
<div className="pure-control-group">                                  
    <label></label>
    <button type="submit" className="pure-button pure-button-primary">Gravar</button>                                    
  </div>
</form>
```

Quando criamos o componente no qual passaremos parâmetros, eles serão recebidos no componente por meio de um atributo que já vem herdado da classe componentes chamado props. O atributo guardará todos os parâmetros que foram enviados para este componente.

```js
import React, { Component } from `react`;
class InputCustomizado extends Component{

    render() {
        return(
          <div className="pure-control-group">
            <label htmlFor={this.props.id}>{this.props.label}</label>
            <input id="nome" type="text" name="nome" value={this.props.id} onChange={this.setNome}/>
          </div>
      );
    }
}
```

O id usado se refere ao Id do componente. O htmlFor também será para o id que foi passado. Adicionamos a propriedade label que queremos disponibilizar. Todos os parâmetros passado para o seu componentes. A variável props guardará um JSON e as propriedades deste são definidas em função dos parâmetros passados para o componente. Por isso, faremos outras alterações no código.

```js
import React, { Component } from `react`;
class InputCustomizado extends Component{

    render() {
        return(
          <div className="pure-control-group">
            <label htmlFor={this.props.id}>{this.props.label}</label>
            <input id={this.props.id} type={this.props.type} name={this.props.nome} value={this.props.value} onChange={this.props.onChange}/>
          </div>
      );
    }
}
```

Agora, estamos buscando todas as informações que são passadas dinamicamente. Faltou apenas especificar a label de cada campo. Trata-se de um atributo do seu componente. Vamos adicionar o parâmetro label em cada InputCustomizado do App.js:

```html
<form className="pure-form pure-form-aligned" onSubmit={this.enviaForm} method="post">
  <InputCustomizado id="nome" type="text" name="nome" value={this.state.nome} onChange={this.setNome} label="Nome"/>                                              
  <InputCustomizado id="email" type="email" name="email" value={this.state.email} onChange={this.setEmail} label="Email"/>                                              
  <InputCustomizado id="senha" type="password" name="senha" value={this.state.senha} onChange={this.setSenha} label="Senha"/>                                                   <div className="pure-control-group">                                  
    <label></label>
    <button type="submit" className="pure-button pure-button-primary">Gravar</button>                                    
  </div>
</form>
```

Observe que label não é um atributo do HTML padrão, mas ele é um parâmetro do seu componente. Já veremos escrito "Nome" ao lado do campo específico.

![image](https://cloud.githubusercontent.com/assets/14116020/24084563/25c855ce-0ccb-11e7-9652-58788b1cbf17.png)

O Novo cadastro aparecerá na tabela dinâmica também.

Nós reutilizamos componentes. Fica o desafio de também reutilizar o Submit, ficará como uma atividade nos exercícios.

Agora, você pode colocar a mão na massa. Siga para os exercícios e faça o cadastro funcionar!


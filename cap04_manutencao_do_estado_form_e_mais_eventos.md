# Manutenção do estado form e mais eventos

Deixei você pensando como poderia pegar a informação do "nome", "email" e "senha" que queremos enviar no formulário.

```js
enviaForm(evento){
   evento.preventDefault();    
   $.ajax({
     url:'http://localhost:8080/api/autores',
     contentType:'application/json',
     dataType:'json',
     type:'post',
     data: JSON.stringify({nome:'',email:'',senha:''}),
     success: function(resposta){
       console.log("enviado com sucesso");
     }.bind(this),
     error: function(resposta){
       console.log("erro");
     }      
   });
 }
```

Quando montamos a nosso listagem dinâmica, quando falamos ou pensamos em manter uma informação, manter um estado, usamos a variável state. Faremos o mesmo com o formulário, precisaremos manter o "nome", o "email" e a "senha". Se você estivesse no modelo normal de JavaScript acessando informações do formulário, nós faríamos referências. Mas no nosso caso, não manipulamos elementos diretamente, por isso usaremos o **state**. O responsável por manipular o elemento é o React.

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
       console.log("enviado com sucesso");
      }.bind(this),
     error: function(resposta){
       console.log("erro");
     }      
   });
 }
```

Também vamos declarar que existem tais propriedades no state.

```js
constructor() {
    super();
    this.state = {lista : [],nome:'',email:'',senha:''};
 }
```

Agora, está claro quais são as informações mantidas dentro do nosso componente. No entanto, se testarmos no nosso navegador, veremos que aparecerá uma mensagem de erro no Console.

![image](https://cloud.githubusercontent.com/assets/14116020/24084308/70f10bae-0cc6-11e7-8173-21342f17f36e.png)

O que está acontecendo é que o valor do **this** é nulo. Vamos imprimir no console para compreender o que está acontecendo.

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
       console.log("enviado com sucesso");
    },
     error: function(resposta){
       console.log("erro");
     }      
   });
 }
```

![image](https://cloud.githubusercontent.com/assets/14116020/24084309/808956e8-0cc6-11e7-85d8-c5cecc0353e4.png)

Por Default, as funções que você declara dentro da sua classe, não usaram o **bound()** e não estão associadas com o **this** do objeto. Infelizmente, isto não acontece automaticamente. Nós precisaremos informar qual **this** será utilizado dentro do **enviaForm**.

Uma forma de fazer isso, seria ir até o **main** e no **onSubmit** invocaríamos a função **bind**.

```html
<div id="main">
  <div className="header">
    <h1>Cadastro de Autores</h1>
  </div>
  <div className="content" id="content">
    <div className="pure-form pure-form-aligned">
      <form className="pure-form pure-form-aligned" onSubmit={this.enviaForm.bind(this)} method="post">
        <Input id="nome" type="text" name="nome" value={} />                                              

//...
```

Ele voltaria ao erro anterior de **Bad Request**.

Desta forma, sempre que for feito o **onSubmit**, o **bind** será chamado. Vamos desfazer o que fizemos agora, e mostrar outra maneira de definir o **this**, mas desta vez será no constructor().

```js
constructor() {
  super();
  this.state = {lista : [],nome:'',email:'',senha:''};
  this.enviaForm = this.enviaForm.bind(this);
}
```

Esta é um outro forma, se você não precisar que o **this** seja aplicado dinamicamente. Se testarmos, veremos que no console, veremos o mesmo erro esperado de Bad Request, porque não estamos enviando informações ainda.

Como não precisamos de nada dinâmico em relação ao **this**, vamos utilizar esta maneira de indicá-lo e que foi recomendada na documentação.

Agora, queremos começar a gravar as informações inseridas nos campos do formulário. Por enquanto, os dados escritos lá não aparecem no código. O value do input está vazio, também não estamos mantendo o estado do input em nenhum lugar.

```html
<div id="main">
  <div className="header">
    <h1>Cadastro de Autores</h1>
  </div>
  <div className="content" id="content">
    <div className="pure-form pure-form-aligned">
      <form className="pure-form pure-form-aligned" onSubmit={this.enviaForm.bind(this)} method="post">
      <label htmlFor="nome">Nome</label>
        <input id="nome" type="text" name="nome" value={this.state.nome} />  
    </div>
    <div className="pure-control-group">
      <label htmlFor="email">Email</label>
      <input id="email" type="email" value={this.state.email} />           
    </div>
    <div className="pure-control-group">
      <label htmlFor="senha">Senha</label>
      <input id="email" type="password" name="senha" value="this.state.senha} />           
    </div>                           

//...
```

Observe que adicionamos o **this.state.nome**.

Mas se tentarmos digitar algo nos campos do formulário, não aparecerá nada digitado ainda. Precisamos que ao digitarmos algo, seja alterado o estado do nome para o último valor inserido. Para isto, adicionaremos o evento **onChange()**. Lembrando que este se trata de um **SyntheticEvent** que será mapeado para o evento real. A linha do input ficará assim:

```html
<input id="nome" type="text" name="nome" value={this.state.nome} onChange={this.setNome}/>
```

Queremos que o **onChange()** chame o **setNome** sempre que alguém digitar algo nos campos do formulário. Vamos adicionar também o **setEmail** e o **setSenha**. Com as alterações, o trecho do código ficará assim:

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

Vamos adicionar as funções, abaixo do **enviaForm**. Quando o evento for recebido, queremos que o estado seja atualizado.

```js
setNome(evento){
  this.setState({nome:evento.target.value});
}

setEmail(evento){
  this.setState({email:evento.target.value});
}

setSenha(evento){
  this.setState({senha:evento.target.value});
}
```

Se testarmos digitar algo novamente no formulário, receberemos a mensagem de **Cannot read property 'setState' of undefined**. Isto acontece, porque novamente o **this** não foi definido. Teremos que adicioná-lo no constructor().

```js
constructor() {
  super();
  this.state = {lista : [],nome:'',email:'',senha:''};
  this.enviaForm = this.enviaForm.bind(this);
  this.setNome = this.setNome.bind(this);
  this.setEmail = this.setEmail.bind(this);
  this.setSenha = this.setSenha.bind(this);
}
```

![image](https://cloud.githubusercontent.com/assets/14116020/24084318/ccad0aec-0cc6-11e7-95f6-9bdf0b016ba1.png)

O campo de "Email" está sinalizado com a cor vermelha, porque o que digitamos é inválido. Vamos testar com dados corretos para ver se o formulário funciona.

![image](https://cloud.githubusercontent.com/assets/14116020/24084322/d5df86b2-0cc6-11e7-9f6b-d714f428f995.png)

Após clicarmos em "Gravar" veremos a seguinte mensagem:

![image](https://cloud.githubusercontent.com/assets/14116020/24084323/df821982-0cc6-11e7-9860-76e60a3ffc68.png)

No entanto, a nossa tabela não foi atualizada. Faremos isso mais adiante.

Até aqui, nós trabalhamos com os eventos novos e com a manipulação de estado. Tivemos que lidar com o **bind**, porque as funções da classe não tinham o **this** definido. Mas tivemos a chance de compreender melhor os detalhes do React, ao adicionarmos os eventos do nosso formulário. Vimos como pegar informações dos **inputs** do React e a cada dado inserido, nós atualizaremos o estado do componente, e então, ele irá renderizar novamente o estado elemento.

Mais adiante, veremos como atualizar a tabela quando os dados forem inseridos.
# Spread Operator, Form mais fácil e build final

Na aula passada, você foi desafiado a criar o cadastro de livro sozinho. Espero que tenha tentado e dado certo. É muito importante que você se aventure, fazendo o código do zero, para que você sinta que está dominando a tecnologia do React.

Deixei para esta esta última aula, alguns pontos menores, para fazermos umas últimas refatorações e gerarmos a versão final do nosso projeto que você poderá publicar em qualquer servidor.

Até aqui, os links do menu estão funcionando corretamente. Vamos analisar o InputCustomizado do formulário.

```js
render() {
  return (
          <div className="pure-form pure-form-aligned">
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
  );
}
```

O nome dos argumentos (id, type, name, value e onChange), são todas propriedades que o JSX converte para o React. Não temos nenhuma propriedade no projeto que o React não suporta. Nós simplesmente repassamos as propriedades id, type, name. Quando o JSX pega a tag className e converte para a chamada do React, ele dará um createElement passando o id - que é um atributo da tag HTML. Nós já conversamos sobre as conversões feitas pelo React.

Se todos os argumentos passados fossem repassados para outro componente, poderíamos descobrir que existe uma forma mais simples de realizar a ação. Então, no ECMAScript 6, entrou um novo operador chamado Spread operator. Você pode consultar mais a respeito na documentação. Nela encontraremos a explicação a aplicação do Spread Operator, quando usar arrays.

![image](https://cloud.githubusercontent.com/assets/14116020/24231998/9e313a10-0f66-11e7-982e-7154f051cf50.png)

No nosso contexto do React, o JSX teve a liberdade de implementar o Spread Operator. Veremos agora como utilizá-lo. Nós queremos repassar todas as informações para o próximo componente. No caso do JavaScript puro, estaríamos falando de repassar para uma função.

Em seguida, vamos trabalhar com o InputCustomizado.js.

```js
render() {
    return (
      <div className="pure-control-group">
        <label htmlFor={this.props.id}>{this.props.label}</label>
        <input id={this.props.id} type={this.props.type} name={this.props.name} value/>
        <span className="error">{this.state.msgErro}</span>
      </div>
      )
};
```

Nós vamos apagar o código dentro do input e informaremos que vamos trabalhar com um código dinâmico usando o ..., que é o Spread que comentamos.

```html
<input {...this.props}/>
```

Nós repassamos tudo o que está no JSON props.

Quando usamos o Spread, significa que queremos "espalhar", no caso, espalhar as informações do this.propspara a forma antiga que seria id={this.props.id}. Nós poderíamos incluir novas propriedades se elas existissem. A linha ficaria assim:

```html
<input {...this.props} novaPropriedade/>
```

Mas por enquanto, o trecho do nosso código ficou assim:

```js
render() {
    return (
      <div className="pure-control-group">
        <label htmlFor={this.props.id}>{this.props.label}</label>
        <input {...this.props}/>
        <span className="error">{this.state.msgErro}</span>
      </div>
      )
};
```

Nosso código será compilado corretamente e o cadastro funcionará perfeitamente.

![image](https://cloud.githubusercontent.com/assets/14116020/24232019/cc8f78fe-0f66-11e7-98f2-639b1e6a47ef.png)

A vantagem de termos modularizado o input é que com a alteração, ele será válido tanto para o cadastro de autor como o de livros.

Agora veremos um segundo ponto. No cadastro do autor, temos um formulário com três campos.

```js
constructor() {
  super();
  this.state = {nome:'',email:'',senha:''};
  this.enviaForm = this.enviaForm.bind(this);
  this.setNome = this.setNome.bind(this);
  this.setEmail = this.setEmail.bind(this);
  this.setSenha = this.setSenha.bind(this);
}
```

Para cada campo, criamos uma função na classe, que receberá as informações preenchidas no formulário. Isto funcionou na nossa aplicação, mas e se ela tivesse 10 campos. E se tivermos diversos formulários - o que de fato, pode acontecer. Para cada campo será necessário criar uma função dentro da classe.

Então, vamos fazer uma melhoria. Independente do campo, criaremos a função salvaAlteracao(), onde teremos o nomeInput que será alterado e o evento. E substituiremos as três funções, por um único setState com o nome do input. O salvaAlteracao será adicionado antes do salvaAlteracao.

```js
salvaAlteracao(nomeInput,evento){
  this.setState({nome:evento.target.value});
}
```

No caso, estamos alterando o nome da propriedade que estava no nosso estado.

```js
enviaForm(evento){
    evento.preventDefault();    
    $.ajax({
      url:'http://localhost:8080/api/autores',
      contentType:'application/json',
      dataType:'json',
      type:'post',
      data: JSON.stringify({nome:this.state.nome,email:this.state.email,senha:this.state.senha}),
      success: function(novaListagem){
        PubSub.publish('atualiza-lista-autores',novaListagem);        
        this.setState({nome:'',email:'',senha:''});
      }.bind(this),
      error: function(resposta){
        if(resposta.status === 400) {
          new TratadorErros().publicaErros(resposta.responseJSON);
        }
      },
      beforeSend: function(){
        PubSub.publish("limpa-erros",{});
      }      
    });
  }
```

Usamos o mesmo name no input para não resultar em confusão.

Em seguida, vamos fazer um pequena alteração no setState do salvaAlteracao:

```js
salvaAlteracao(nomeInput,evento){
  this.setState({nomeInput:evento.target.value});
}
```

Usaremos agora, o nomeInput.

Vamos criar um novo campo.

```js
salvaAlteracao(nomeInput,evento){
  var campo = {};
  campo['qqpropriedade'] = evento.target.value;
  this.setState({nomeInput:evento.target.value});
}
```

Uma outra forma de definir propriedade no JSO, é usar os colchetes ([]) e dentro passar um string. Usamos o qqpropriedade. A vantagem de usar a sintaxe do colchetes é que podemos incluir dentro deles uma propriedade dinâmica. Por exemplo, poderíamos usar a propriedade nomeInput.

```js
salvaAlteracao(nomeInput,evento){
  var campo = [];
  campo[nomeInput] = evento.target.value;
  this.setState(campo);
}
```

Ou ainda:

```js
salvaAlteracao(nomeInput,evento){
  var campo = [];
  campo[nomeInput] = evento.target.value;
  this.setState({[nomeInput]:evento.target.value});
}
```

No fim, usaremos outro nome para a variável: campoSendoAlterado.

```js
salvaAlteracao(nomeInput,evento){
  var campoSendoAlterado = [];
  campoSendoAlterado[nomeInput] = evento.target.value;
  this.setState(campoSendoAlterado);
}
```

Como apagamos as outras funções, também não fará mais sentido ficarmos com o setNome, setEmail e setSenha no constructor(). Mas adicionaremos o salvaAlteracao.

```js
class FormularioAutor extends Component {

  constructor() {
    super();    
    this.state = {nome:'',email:'',senha:''};
    this.enviaForm = this.enviaForm.bind(this);
    this.salvaAlteracao = this.salvaAlteracao.bind(this);
  }
```

Fizemos o bind apenas com o this, no entanto, no salvaAlteracao queremos receber o evento e p nomeInput. Teremos que pensar em algo bem avançado no JavaScript. Queremos dizer que quando rodarmos o salvaAlteracao queremos informar que o this usado no bind() será do React e que a função receberá um outro argumento, por exemplo, a propriedade nome:

```js
this.salvaAlteracao = this.salvaAlteracao.bind(this,nome);
```

Porém, não poderíamos criar uma outra linha semelhante que usasse como argumento do bind() o email.

```js
this.salvaAlteracao = this.salvaAlteracao.bind(this,nome);
this.salvaAlteracao = this.salvaAlteracao.bind(this,email);
```

Então, precisamos que o bind() seja realizado no exato momento em que os dados são adicionados nos campos do formulário. Faremos isto no InputCustomizado, ainda no arquivo Autor.js:

```js
render() {
      return (
          <div className="pure-form pure-form-aligned">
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

      );
```

Agora, em vez de chamarmos o setNome iremos associar o onChange do input com a função salvaAlteracao. Faremos o bind() com o this do React e passaremos o argumento do nome.

```html
<InputCustomizado id="nome" type="text" name="nome" value={this.state.nome} onChange={this.salvaAlteracao.bind(this,'nome')} label="Nome"/>
```

Quando o onChange for chamado no campo "Nome", será chamado o salvaAlteracao.

![image](https://cloud.githubusercontent.com/assets/14116020/24232102/67e70e34-0f67-11e7-8194-37b36cb66e01.png)

O campo nome está se comportando como era esperado, ao digitarmos os dados, os caracteres estão sendo mantidos.

Faremos o mesmo com demais campos.

```js
render() {
      return (
          <div className="pure-form pure-form-aligned">
            <form className="pure-form pure-form-aligned" onSubmit={this.enviaForm} method="post">
              <InputCustomizado id="nome" type="text" name="nome" value={this.state.nome} onChange={this.setNome} label="Nome"/>                                              
              <InputCustomizado id="nome" type="text" name="nome" value={this.state.nome} onChange={this.salvaAlteracao.bind(this,'email')} label="Email"/>                                 
              <InputCustomizado id="nome" type="text" name="nome" value={this.state.nome} onChange={this.salvaAlteracao.bind(this,'senha')} label="Senha"/>                                                                    
              <div className="pure-control-group">                                  
                <label></label>
                <button type="submit" className="pure-button pure-button-primary">Gravar</button>                                    
              </div>
            </form>             

          </div>  

      );
```

![image](https://cloud.githubusercontent.com/assets/14116020/24232114/773bc988-0f67-11e7-906b-e7dbd61bf353.png)

Agora, todos os campos se comportam da mesma forma e os dados são gravados corretamente.

O código do nosso formulário está mais simples. Esta parte ficou para o final, para ficar mais claro quando abordássemos temas específicos do JavaScript ou do React. Mas o nosso sistema já está funcionando.

Nós já usamos o Spreed Operator para facilitar a ação de pegar os argumentos, criamos uma função que lida com qualquer quantidade de inputs do seu formulário, ao montarmos o JSON dinamicamente.

Para finalizarmos, veremos como rodar o seu projeto. Da forma como foi feita, o projeto rodou localmente, mas e quando for para a produção? Para isto, o create-react-app possui uma tarefa pronta de build para gerarmos o pacote final.

![image](https://cloud.githubusercontent.com/assets/14116020/24232122/8153388e-0f67-11e7-926c-203895c815a2.png)

No Terminal, dentro da pasta raiz do projeto, usaremos o seguinte comando:

```
Alura-Azul:cdc-admin alura$ npm run build
```

Com isso, o creact react app ira gerar o pacote final.

![image](https://cloud.githubusercontent.com/assets/14116020/24232130/8ee0f0d6-0f67-11e7-9a51-3ebe42eda1c4.png)

Ele nos informa que está gerando um built otimizado para a produção. Ele gerou uma nova pasta chamada build que contem o projeto.

![image](https://cloud.githubusercontent.com/assets/14116020/24232138/9b93ef86-0f67-11e7-945b-b6fc15a6655f.png)

Ele criou o index.html que deixou apenas o código, sem os espaços.

```html
<!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><link rel="shortcut icon" href="/favicon.icon?fd73a6eb"><title>React App</title><link href="/static/css/main.2a1ac942.css" rel="stylesheet"></head><body><div id="root"></div><script type="text/javascript" src="/static/js/main.6ba6c4e9.js"></script></body></html>
```

Observe que ele importou um arquivo JS da pasta static, que possui o nosso projeto.

![image](https://cloud.githubusercontent.com/assets/14116020/24232156/b9a4e368-0f67-11e7-898f-20519ad6f496.png)

Ele gera também um arquivo sourcemap para o caso da sua aplicação deixar de funcionar, ele nos permite identificar o erro no console do navegador.

![image](https://cloud.githubusercontent.com/assets/14116020/24232160/c44d74c4-0f67-11e7-8302-2fe9223ebacf.png)

Ele também gerou o CSS do projeto:

![image](https://cloud.githubusercontent.com/assets/14116020/24232170/cee0e54c-0f67-11e7-8e17-35d8f48f7f6c.png)

Este é o build do nosso projeto.

Ele nos sugere que se formos rodar o projeto direto de um servidor que já vem pronto no Node.js, podemos instalar o pushstate-server.

![image](https://cloud.githubusercontent.com/assets/14116020/24232176/d818b0e0-0f67-11e7-9f38-8d7a18fc998e.png)

Após o servidor estar instalado, basta rodar apontando para a pasta que tem o pacote final. Nós estamos usando um servidor escrito em JS que roda no Node.js, mas você tem a liberdade de rodar onde quiser.

Como eu instalei global, ele estará dentro do node_modules.

```
Alura-Azul:cdc-admin alura$ ./node_modules/.bin/pushstate-server
```

Vamos indicar para ele subir na porta 9000.

![image](https://cloud.githubusercontent.com/assets/14116020/24232183/e8bba18c-0f67-11e7-9962-406187269cd0.png)

Usamos a versão final do projeto, que poderíamos empacotar e enviar para a produção utilizando o React.

Chegamos a final da nossa jornada, ficou para o fim a parte de empacotarmos o proejeto, espero que você tenha gostado do curso.

Mostramos o suficiente para você já começar a fazer as suas aplicações com o React. Ainda existe muito mais para aprender sobre o que pode ser feito com o React. Mas você já possui ferramentas para seguir desbravando este mundo.

Uma última dica: existe um projeto chamado [React Toobox](http://react-toolbox.com/#/).

Como o React possui diversos componentes, o React TollBox que possui diversos componentes que levam o estilo de design proposto pelo Google, o Material Design.

Você encontrará diversos componente que seguem este design.

Outro site que disponibiliza componentes é o [JS Coach](https://js.coach/react).

Pesquise, experimente com um próximo projeto, use o React se for necessário.
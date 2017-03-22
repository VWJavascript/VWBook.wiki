# Validação parte 02

Eu deixei você pensando na razão de termos problemas com a validação ao preenchermos os campos de dados e clicarmos em "Gravar". Após salvarmos as dados, surgia a mensagem "may not be empty" ao lado de todos os campos.

![image](https://cloud.githubusercontent.com/assets/14116020/24214847/890bf07c-0f15-11e7-8cb2-6ffac3591f08.png)

Vamos resolver a questão, agora. No arquivo Autor.js, o método render() utiliza três vezes o InputCustomizado.

```js
render() {
  return (
    <div className="pure-form pure-form-aligner">
      <form className="pure-form pure-form-aligned" onSubmit={this.enviaForm} method="post">
        <InputCustomizado id="nome" type="text" name="nome" value={this.state.nome} onChange={this.setNome} label="Nome"/>                                              
        <InputCustomizado id="email" type="email" name="email" value={this.state.email} onChange={this.setEmail} label="Email"/>                                              
        <InputCustomizado id="senha" type="password" name="senha" value={this.state.senha} onChange={this.setSenha} label="Senha"/>         
        <div className="pure-control-group">                                 <label></label>
          <button type="submit" className="pure-button pure-button-primary">Gravar</button>                        
        </div>
      </form>
    </div>
```

Por debaixo do pano, o React achará a classe do componente que foi importado, instanciará o objeto da classe e chamará o componentDidMount() três vezes. Depois, cada um dos objetos irá se inscrever no canal erro-validacao e foi neste momento em que ocorreu o problema. Quando o TratadorErros publica os erros no erro-validacao. Eles ficaram registrados no canal, os três recebem a mensagem e redefinem o estado que dispara uma atualização do componente. Vamos alterar o componenteDidMount().

```js
componentDidMount() {
  PubSub.subscribe("erro-validacao",function(topico,erro)){
      if(erro.field === this.props.nome){
          this.setState({msgErro:erro.defaultMessage});
      }
  }.bind(this));    
}
```

Nosso Back-End tem uma propriedade que chama field que contém o nome do campo da validação, que se for o mesmo do nome do input em questão (acessado por meio do props), então, queremos atualizar o estado do objeto.

![image](https://cloud.githubusercontent.com/assets/14116020/24214880/a36e6ac6-0f15-11e7-9fb8-1781b7811560.png)

Agora, quando tentarmos gravar as informações e um campo ficar vazio, será visualizada apenas um mensagem de erro.

Se preenchermos todos os campos, a tabela com as informações serão atualizadas. Mas as informações continuarão preenchidas no formulário e nós queremos que elas desapareçam. Isto está acontecendo porque o formulário está mantendo o estado.

No arquivo Autor.js, vamos adicionar o setState() no enviaForm. Desta forma, quando for realizado o novo cadastro, será alterado o estado do formulário.

```js
enviaForm(evento){
  evento.preventDefault();
  $.ajax({
    url:'http://localhost:8080/api/autores',
    contentType:'application/json',
    dataType:'json',
    type:'post',
     data: JSON.stringify({nome:this.state.nome,email:this.state.email,senha:this.state.senha:''});
     success: function(novaListagem){
           PubSub.publish('atualiza-lista-autores',novaListagem);        
           this.setState({nome:'',email:'',senha:''});
         }.bind(this),
         error: function(resposta){
           if(resposta.status === 400) {
             new TratadorErros().publicaErros(resposta.responseJSON);
           }
         },
  //...
```

Dentro do setState() passamos as propriedades que queremos que recebam as alterações. E o this está linkado com o this do React.

Agora, ao realizarmos um novo cadastrado, após as informações serem gravadas e os campos dos dados ficarão vazios.

Mas precisaremos resolver uma última questão.

![image](https://cloud.githubusercontent.com/assets/14116020/24214897/b530731c-0f15-11e7-881c-04085c728333.png)

Ao tentarmos gravar o formulário e um dos campos estiver vazio, a mensagem de erro não desaparecerá quando preenchermos o espaço vazio. O ideal é que quando todos os campos estejam preenchidos, a mensagem não seja mais visualizada. Precisamos encontrar uma forma de limpar as mensagens sempre que clicarmos em "Gravar".

No jQuery, quando formos fazer o Ajax, podemos usar uma propriedade no JSON da função que se chama beforeSend. Antes de enviar, queremos limpar as mensagens dos componentes. Por padrão, precisaremos adicionar o PubSub e queremos publicar no canal limpa-erros.

```js
beforeSend: function(){
      PubSub.publish("limpa-erros",{});
    }
```

Em seguida, iremos para aba do InputCustomizado, e além do erro-validacao, vamos nos inscrever no limpa-erros.

```js
PubSub.subscribe("limpa-erros",function(topico){
    this.setState({msgErro:''});
}.bind(this));
```

A mensagem de erro ficará vazia. O componentDidMount ficará assim:

```js
componentDidMount() {
     PubSub.subscribe("erro-validacao",function(topico,erro){            
         if(erro.field === this.props.name){
             this.setState({msgErro:erro.defaultMessage});            
         }
     }.bind(this));

     PubSub.subscribe("limpa-erros",function(topico){                        
         this.setState({msgErro:''});                        
     }.bind(this));        
 }
}
```

Não adicionaremos um if, porque não nos interessa de qual componente específico estamos limpando a mensagem de erro. Nós enviamos o limpa-erros e quem estiver registrado com ele, ficará limpo das mensagens.

Agora, quando fizermos um novo cadastro no formulário, após os dados serem gravados, os campos ficarão vazios e não visualizaremos mais as mensagens de erro.

Nós podemos brincar de alterar o estado dos componentes com o React. Não é mais necessário concatenar informações, buscar o span e depois, definir a mensagem que aparecerá com os campos vazios. Quem terá o trabalho será o React. Nós só trabalharemos em cima do estado.
# Cadastro de livros

Com a listagem funcionando, nós temos que colocar o formulário de cadastro de livros.

No return() acima da tabela, adicionaremos o FormularioLivro.

```js
render() {
  return (
    <div>
      <div className="header">
        <h1>Cadastro de livros</h1>
      </div>
      <div className="content" id="content">
        <FormularioLivro/>
        <TabelaLivros lista={this.state.lista}/>
      </div>
    </div>
  );
}
```

E copiaremos a classe do formulário criada para o autor, no Autor.js. Nós vamos usar quase as mesmas coisas, só mudaremos o necessário.

Copiar o código não é a situação ideal. Se os formulários e listas estão muito parecidos, o ideal seria isolar o que é parecido e deixar parametrizado o que muda entre uma tela e outra. Nós já mostramos como isolar um componente de Input.

Nosso objetivo é criar um novo cadastro, com base no que fizemos anteriormente. Dessa vez, você deve aproveitar para treinar e copiar o que aprendemos.

```js
class FormularioLivro extends Component {

  constructor() {
    super();
    this.state = {titulo:'',preco:'',autorID:''};
    this.enviaForm = this.enviaForm.bind(this);
    this.setTitulo = this.setTitulo.bind(this);
    this.setPreco = this.setPreco.bind(this);
    this.setAutorId = this.setAutorId.bind(this);
  }
//...
```

Teremos que encontrar uma forma de encontrar os IDs dos autores.

Lembre-se de que as funções declaradas na classe, vem com um this não definido por default. Por isso, adicionaremos o bind que irá definir que o this executado será o do React. Vamos ajustar o trecho do enviaForm.

```js
enviaForma(evento){
    evento.preventDefault();
    $.ajax({
      url:'http://localhost:8080/api/livros',
      contentType:'application/json',
      dataType:'json',
      type:'post',
      data: JSON.stringify({titulo:this.state.titulo,preco:this.state.preco,autorId:this.state.autorId}),
      success: function(novaListagem){
        PubSub.publish('atualiza-lista-livros',novaListagem);
        this.setState({titulo:'',preco:'',autorId:''});
      }.bind(this),
      error: function(resposta){
        if(resposta.status === 400) {
          new TratadorErros().publicaErros(resposta.responseJSON);
        }
  },
  beforeSende:function(){
      PubSub.publish("limpa-erros",{});
  }
});

}

//...
```

Em todos os pontos que havia nome, substituímos por Titulo. Onde havia email substituímos por preco e onde havia senha substituímos por autorId. Vamos testar o código e se der erro, nós iremos fazer os ajustes necessários.

```js
setTitulo(evento){
  this.setState({Titulo:evento.target.value});
}

setPreco(evento){
  this.setState({preco:evento.target.value});
}

setAutorId(evento){
  this.setState({autorId:evento.target.value});
}
```

Faremos alterações no render() também:

```js
render() {
    return (
        <div className="pure-form pure-form-aligned">
        <form className="pure-form pure-form-aligned" onSubmit={this.enviaForm} method="post">
          <InputCustomizado id="titulo" type="text" name="titulo" value={this.state.titulo} onChange={this.setTitulo} label="Título"/>                                              
          <InputCustomizado id="Preco" type="text" name="preco" value={this.state.preco} onChange={this.setPreco} label="Preço"/>                                              
          <InputCustomizado id="autorId" type="text" name="autorId" value={this.state.autorId} onChange={this.setAutorId} label="AutorId"/>         
          <div className="pure-control-group">                                 <label></label>
            <button type="submit" className="pure-button pure-button-primary">Gravar</button>                        
          </div>
      )
}
```

Vamos testar o nosso formulário:

![image](https://cloud.githubusercontent.com/assets/14116020/24231375/078cbc40-0f63-11e7-9010-5de03e6b973a.png)

Quando clicamos em "Gravar", precisamos que todos os campos estejam preenchidos. Mas um dos campos que colocamos é o "AutorId". E não faz sentido que o nosso usuário saiba o Id do autor. Geralmente, a terceira informação é relativa a outro cadastro do sistema. A maioria dos sistemas coloca um select com um combo box para que o usuário possa escolhar o nome do autor que estará associado ao ID. É o que faremos agora.

Em vez de termos o InputCustomizado, iremos substitui-lo por im select do autorId. Quando algo for selecionado pelo usuário, queremos que seja chamado o evento setAutorId. Também usaremos um option, com o valor em branco por enquanto, pedindo que a pessoa Selecione autor. Para que o combo box esteja alinhado, precisamos da mesma marcação no InputCustomizado usado Livro.js, por isso, adicionaremos uma div e uma label.

```html
<div className="pure-control-group">
<label htmlFor={this.props.id}>{this.props.label}</label>
  <select name="autorId" onChange={this.setAutorId}>
      <option value="">Selecione autor</option>
  </select>
</div>
```

Com as alterações, o trecho ficará assim:

```js
render() {
    return (
        <div className="pure-form pure-form-aligned">
        <form className="pure-form pure-form-aligned" onSubmit={this.enviaForm} method="post">
          <InputCustomizado id="titulo" type="text" name="titulo" value={this.state.titulo} onChange={this.setTitulo} label="Título"/>                                              
          <InputCustomizado id="Preco" type="text" name="preco" value={this.state.preco} onChange={this.setPreco} label="Preço"/>                                              
          <div className="pure-control-group">
          <label htmlFor={this.props.id}>{this.props.label}</label>
            <select name="autorId" id="autorID" onChange={this.setAutorId}>
                <option value="">Selecione autor</option>
            </select>
          </div>  
          <div className="pure-control-group">                                 
           <label></label>
            <button type="submit" className="pure-button pure-button-primary">Gravar</button>                        
          </div>
      )
}
```

Mas faremos novas alterações na label. Ela foi escrita diretamente, mas o nosso componente não está acessando argumentos de outros. No caso, a nossa label será para um elemento que tem como ID o AutorId. O nome da label será Autor e adicionaremos o id antes do onChange.

```js
<label thmlFor="autorId">Autor</label>
<select name="autorId" id="autorID" onChange={this.setAutorId}>
```

![image](https://cloud.githubusercontent.com/assets/14116020/24231394/29f2ed36-0f63-11e7-84fb-53508873edf9.png)

Agora, o cadastro de livros terá os campos e o campo box alinhados.

Em seguida, precisaremos recuperar os autores que saem da nossa API. Isso, temos duas formas de fazer: dentro do componente se podemos fazer o AJAX, que recupera a lista de autores. Mas nós já dissemos anteriormente que é interessante manter o estado no Higher-Order Component e que criemos componentes que sejam mais especializados em pegar informações e gerar um elemento para a View. Em vez de termos uma variável state que vamos colocar a lista de autores, é mais interessante receber isto como argumento.

```js
<label htmlFor="autorId">Autor</label>
<select name="autorId" id="autorID" onChange={this.setAutorId}>
    <option value="">Selecione autor</option>
    {
        this.props.autores.map(function(autor){
            return <option value={autor.id}>{autor.nome}</option>
        })
    }
```

Nós iremos gerar uma option em função do autor. As chaves nos indicam que estamos concatenando do código estático e o código dinâmico. Usamos outro option e que será justamente o ID do autor e queremos que seja exibido o autor.nome.

Este componente é fácil de ser reaproveitado em outras situações, basta que seja passada a lista de autores. Se você quiser mudar a forma de recuperar a lista de autores, é fácil mudá-la sem resultar em perdas para o componente, porque ele se tornou mais isolado. É estratégico utilizar componentes especializados apenas em gerar um elemento para a View e usar menos componente que façam AJAX, cálculos e outros.

Agora, precisamos da nossa lista de autores. Iremos passá-la como um argumento no FormularioLivro do return()

```js
render() {
    return (
      <div>
        <div className="header">
          <h1>Cadastro de livros</h1>
        </div>
        <div className="content" id="content">
          <FormularioLivro autores={this.state.autores}
      )
}
```

A lista de autores está armazenada no state. Adicionaremos no JSON, variável autores, que está dentro do constructor().

```js
constructor() {
  super();
  this.state = {lista : [],autores:[]};
}
```

Além do AJAX que recupera a lista de livros, também vamos ter um AJAX que recupera a lista de autores:

```js
componentDidMount(){
  $.ajax({
      url:"http//localhost:8080/api/livros",
      dataType: 'json',
      sucess:function(resposta){
        this.setState = ({lista:resposta});
      }.bind(this)
    }
  );
  $.ajax({
      url:"http//localhost:8080/api/autores",
      dataType: 'json',
      sucess:function(resposta){
        this.setState = ({autores:resposta});
      }.bind(this)
    }
  );
```

Quando chegar a resposta, queremos que o estado seja setado dizendo que a propriedade autores terá o valor da resposta.


![image](https://cloud.githubusercontent.com/assets/14116020/24231413/5182a882-0f63-11e7-949c-dfff9f434304.png)

Vamos fazer um novo cadastro, em que teremos que selecionar um autor.

Precisamos também limpar o campo do autor quando clicarmos em "Gravar". Até aqui, setamos o estado do autor como vazio, porém não programamos para que o select seja marcado em função do state. Faremos isto adicionando value no select.

```html
<select value={this.state.autorId} name="autorId" id="autorID" onChange={this.setAutorId}
```

Após clicarmos em "Gravar", o campo de Autor voltará a exibir "Selecione autor".

![image](https://cloud.githubusercontent.com/assets/14116020/24231422/6283c0da-0f63-11e7-84a9-1f32da1a5906.png)

Para quem vem de outras linguagens, quando usamos o select e queremos sinalizar que uma opção foi marcada, em option teríamos que criar ifselected para indicar qual option deveria ficar marcada.

Quando geramos um React element como o select, ele já será suportado pelo React para o Check box ou radio button, ao passarmos a propriedade value - no HTML normal, não poderíamos passar o value para o select, ele seria apenas para as options.

No nosso caso, nós utilizamos o value no selection e ele automaticamente, escolheu a option correta. Esta é uma facilidade que o React nos oferece.
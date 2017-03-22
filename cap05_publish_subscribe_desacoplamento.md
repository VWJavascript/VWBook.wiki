# Publish e Subscribe, desacoplamento

Nós conseguimos resolver a parte de comunicação entre os componentes de uma maneira padrão no mercado que o React usa, ao criarmos o Higher-order component (também conhecido como wrapper, ou o "envelopador" traduzido para o português). Foi o que fizemos ao criar o FormularioAutor. Nós adicionamos um parâmetro que indica quem ele deve chamar em função de novos autores.

Então, ele deveria passar quem ele quer passar com parâmetro para novos autores. Mas vamos pensar um pouco além... Nos casos em que trabalhamos com um componente que não tem a ver com o AutorBor, por exemplo, no menu temos a opção "Autor".

![image](https://cloud.githubusercontent.com/assets/14116020/24213247/8f6af396-0f10-11e7-9e90-5bbc6fa5ff25.png)

E se tivéssemos que saber quantos autores estão cadastrados? Como poderíamos fazer para em função do cadastro, atualizar o número? Pode ser que a nossa tela fique cada vez mais complexa. Em situações assim, apenas o wrapper não será o suficiente. Como comentamos anteriormente, precisaremos encontrar uma forma de deixar mais desacoplada a comunicação entre os componentes.

Começaremos fazendo alterações no FormularioAutor saiba quem ele precisa chamar quando for cadastrado um novo autor. Nosso código atualmente está assim no Autor.js:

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

Com as alterações, a div ficará assim:

```js
<div>
  <FormularioAutor/>
</div>
```

Vamos alterar também o sucess do enviaForm. Atualmente ele está assim:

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
       this.props.callbackAtualizaListagem(resposta):
     }.bind(this),
     error: function(resposta){
       console.log("erro");
     }      
   });
 }
```

Em vez de referenciarmos apenas um callback, o que queremos fazer é "disparar um aviso geral de novaListagem disponivel".

Após as alterações, o sucess ficará assim:

```js
sucess: function(resposta){
  //disparar um aviso geral de novaListagem disponivel
}.bind(this),
erro:function(resposta){
  console.log("erro");
}
```

Como foi dito no comentário adicionado, queremos que ele avise que aconteceu alguma coisa para os componentes que forem "interessados". Na programação, chamamos de publisher, quem publica o aviso, e de subscriber quem se inscreve para recebe-lo. Para fazer isto, usaremos uma biblioteca que funciona tanto para JavaScript Client-side quanto para Server-side: o [PubSubJS](https://github.com/mroderick/PubSubJS).

![image](https://cloud.githubusercontent.com/assets/14116020/24213310/cc15b114-0f10-11e7-92c9-c4fc8c9b8653.png)

Já instalei na máquina para não perdermos muito tempo. A instalação será feita via NPM, o gerenciador de pacote do NodeJS.

```js
Alura-Azul:cdc-admin alura$ npm install pubsub-js
```

Nós usaremos uma dependência que rodará no Cliente-Side e nós instalaremos como se fosse uma dependência do Node, e o ferramental resolverá o tema. Instalei o PubSubJS, ele já está disponível.

Em seguida, vamos importá-lo no Autor.js.

```js
import React, { Component } from 'react';
import $ from 'jquery';
import InputCustomizado from './componentes/InputCustomizado';
import PubSub from 'pubsub-js';
```

Agora, ele colocará o objeto exportado no PubSub.

Vamos substituir o comentário anterior do success. No momento em que cadastrarmos um novo autor, o PubSub terá um método que se chama publish().

```js
sucess: function(resposta){
  PubSub.publish(novaListagem);
}bind(this),
erro:function(resposta){
  console.log("erro");
}
```

Queremos avisar que existe uma nova listagem disponível.

Mas vamos imaginar a seguinte situação, imagine que temos vários componentes na nossa aplicação que estão interessados em ouvir diversas mensagens, sobre diferentes assuntos. Pode ser sobre a nova listagem ou que um item foi removido. Além de publicarmos o objeto novo que está disponível para as pessoas manipularem, precisamos indicar qual é o canal, que costumamos chamar de tópico. Trata-se de um lugar que iremos disponibilizar a informação. O nosso, chamaremos de atualiza-lista-autores.

```js
sucess: function(resposta){
  PubSub.publish('atualiza-lista-autores',novaListagem);
}bind(this),
erro:function(resposta){
  console.log("erro");
}
```

Ao cadastrarmos um novo autor, publicaremos no tópico que será ouvido por componentes interessados. Se alguém ficará interessado em ouvir, é um outro assunto... Logo após montarmos o componente do AutorBox, vamos adicionar o PubSub e vamos nos inscrever ao tópico atualiza-lista-autores. Quando chegar um objeto novo, precisaremos associar a uma função que será executada. Receberemos como argumento o canal que estamos escutando. Necessariamente, o primeiro argumento será o topico e o segundo, será o objeto que foi passado.

```js
PubSub.subscribe('atualiza-lista-autores', function(topico,novaLista){
});
```

Após a função ser chamada com a nova listagem, iremos adicionar o this.setState():

```js
PubSub.subscribe('atualiza-lista-autores', function(topico,novaLista){
  this.setState({lista:novaLista});
});
```

A lista já terá a novaLista. Por isso, não precisaremos mais da função atualizaListagem. O trecho a partir do componentDidMount ficou assim:

```js
componentDidMount(){  
    $.ajax({
        url:"http://localhost:8080/api/autores",
        dataType: 'json',
        success:function(resposta){    
          this.setState({lista:resposta});
        }.bind(this)
      }
    );

    PubSub.subscribe('atualiza-lista-autores', function(topico,novaLista){
      this.setState({lista:novaLista});
    });


render() {
  return(
    <div>
      <FormularioAutor/>
      <TabelaAutores lista={this.state.lista}/>
    </div>
  );
}
}
```

No momento de tentarmos compilar, receberemos a mensagem de que o arquivo Autor.js tem um bind desnecessário. Vamos conferir o enviaForm e ver o que aconteceu:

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
     }.bind(this),
     error: function(resposta){
       console.log("erro");
     }      
   });
 }
```

Como não queremos mais acessar nada do React, o bind() de fato não precisará mais ser chamado. Ao removermos a linha, nosso código ficará mais simples:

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
     },
     error: function(resposta){
       console.log("erro");
     }      
   });
 }
```

Em seguida, faremos um novo teste para ver se nossa aplicação rodará no navegador.

![image](https://cloud.githubusercontent.com/assets/14116020/24213424/25851604-0f11-11e7-8850-d298402cdac6.png)

Preenchemos os campos com os dados do Guilherme, mas ao clicarmos no botão gravar, a tabela não foi atualizada com as novas informações. Eu confesso, que dessa vez, eu não sei o que aconteceu...

Analisaremos novamente o Autor.js. No PubSub.subscribe(), nós estamos utilizando o this, porém, ele não foi definido. O this foi utilizado na função de callback do PubSub. Precisamos especificar que a função será executada com o this do React.

![image](https://cloud.githubusercontent.com/assets/14116020/24213444/3093e156-0f11-11e7-8f4d-9978be9fa582.png)

Com a alteração do bind(), resolvemos o problema.

Eu gosto dessa forma de fazer o vínculo entre os componentes, que ficaram mais desacoplados. Podemos adicionar outro componente na tela, que não tenha nada a ver com o AutorBox e ele também será notificado. No mercado, será comum encontrarmos a primeira maneira como foi mostrada, mas a segunda forma apresentada é a que eu recomendo. Você tem dois caminhos para seguir.

Agora, que temos os componentes desacoplados, vamos lidar com a validação.

Até mais!
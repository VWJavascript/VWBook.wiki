# Validação parte 01

Nós trabalhamos ainda mais na parte de desacoplar os componentes e agora, o FormularioAutor simplesmente pública que tem um formulário cadastrado e quem estiver interessado em receber o aviso, irá ser inscrever neste canal. No nosso caso, o AutorBox se inscreveu para ser notificado quando novos autores forem cadastrados.

**Atenção**: Nós criamos o AutorBox para fazer com que a listagem e formulário compartilhassem informações, por meio das funções e dos estado mantidos no AutorBox. Quando partimos para a comunicação PubSub, não precisamos necessariamente ter o Box, considerando que o trecho referente ao mesmo poderia voltar para a listagem e esta poderia se inscrever para receber novas atualizações.

Entretanto, a comunidade de desenvolvedores que utiliza o React, gostam do uso do Higher-order Component porque o estado ficará separado no box, e você terá componentes que trabalharam mais com a visualização. O FormularioAutor que está lidando com o estado internamente, poderíamos passá-lo para o FormularioAutor, tornando-o uma propridade do mesmo. E o estado ficaria no Box. Esta seria uma possibilidade.

Você tem disponível disversas soluções e deve fazer as escolhas de acordo com o seu projeto. Minha sugestões é que você mantenha as propriedade que serão compartilhadas se tornarão estados do Box, informações que são específicas que não serão compartilhadas, serão mantidas no seu componente. Você tem está opção também.

Mas faltou algo no nosso projeto... Quando formos tentar cadastrar uma informação inválida, o Back-end retornará um status 400, de Bad Request.

![image](https://cloud.githubusercontent.com/assets/14116020/24214285/c4d35f8e-0f13-11e7-9809-47053c7d1ec7.png)

A mensagem nos dará mais detalhes sobre o problema, com um JSON que nos informará a quantidade de erros. No caso, ele irá nos informar problemas como o campo de senha estar vazio. Todas as informações que apareceram, precisam que sejam visualizadas no formulário, ao lado de cada campo correspondente. Faremos isto agora.

Até aqui, estamos lidando com o erro de uma forma genérica.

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

Em casos de erro, receberemos um aviso no console. É claro que isto não é o suficiente. Começaremos investigando se o erro foi de validação. Adicionaremos um if para isso. Caso seja um problema de validação, usaremos a variável resposta que o jQuery nos envia. Ela também possui uma propriedade que se chama status.

```js
error: function(resposta){
  if(resposta.status === 400)
}
```

Se o status for igual a 400, significa que deu erro na validação e queremos que sejam realizadas duas ações: recuperar quais foram os erros e exibir a mensagem de erro no campo. Nós poderíamos adicionar isto no if, mas estaríamos misturando as responsabilidades. Nós teremos que lidar com erro em diversos formulários. Uma melhor solução é criar uma classe chamada TratadorErros().

```js
error: function(resposta){
  if(resposta.status === 400){
    new TratadorErros().publicaErros(resposta.responseJSON);
  }
}
```

O publicaErrosserá responsável por pegar o JSON e por devolvê-lo como objeto JSON. Em seguida, teremos que importar a classe TratadorErros().

```js
import React, { Component } from 'react';
import $ from 'jquery';
import InputCustomizado from './componentes/InputCustomizado';
import PubSub from 'pubsub-js';
import TratadorErros from './TratadorErros';
```

Depois, criaremos o módulo TratadorErros.js na pasta src.

Nós vamos exportá-la como default:

```js
export default class TratadorErros {
  publicaErros(erros){
    console.log(erros);
  }
}
```

Nós já adicionamos o método publicaErros(). Vamos dar um console.log() para acompanhar o passo a passo.

Se fizermos um novo cadastro com dados inválidos, ele irá retornar um objeto literal.

![image](https://cloud.githubusercontent.com/assets/14116020/24214365/02bf95e2-0f14-11e7-9b74-433372f168b8.png)

Mas ainda não será o suficiente. Precisaremos pegar o objeto literal e tratá-lo. Dentro do JSON no console, existe uma propriedade chamada errors. Logo, nós iremos navegar por cada um dos erros para poder posicioná-lo ao lado de cada um dos campos.

Agora, vamos adicionar um for que começa do índice (i) de valor 0 e vai até o erros.erros. Observe que estamos utilizando a propriedade errors que é retornada pelo Back-End.

```js
export default class TratadorErros {
  publicaErros(erros){
      for(var i=0;i<erros.errors.length;i++){
          var erro = erros.errors[i];
          console.log(erro);
      }
  }
}
```

Queremos que cada erro que seja detectado, seja mostrado no console:

![image](https://cloud.githubusercontent.com/assets/14116020/24214390/15a2eba0-0f14-11e7-9ea2-12582c7ab358.png)

Podemos ver cada um dos erros especificados. Temos a mensagem e o nome do campo.

Agora, no arquivo InputCustomizado.js, temos um input e adicionaremos um span. Também queremos que seja exibida uma informação. Se vamos falar de uma informação sobre o componente que varia de um momento para outro, falaremos sobre estado do componente. Ela irá ter uma msgErro.

```js
render() {
    return(
      <div className="pure-control-group">
        <label htmlFor={this.props.id}>{this.props.label}</label>
        <input id={this.props.id} type={this.props.type} name={this.props.nome} value={this.props.value} onChange={this.props.onChange}/>
        <span className="erro">{this.state.msgErro}</span>
      </div>
  );
}
```

E acima do render() adicionaremos um constructor().

```js
constructor(){
    super(),
      this.state = {msgErro:''};
}
```

Chamamos o this.state, com a msgErro que começará vazia.

Nós acabamos de declarar como queremos que o componente se comporte, sem ter que declarar o span manualmente.

Após o render, podemos testar a aplicação no navegador. Se fizermos um Inspect, já veremos o span do campo "Nome".

Nós precisamos que em caso de erro, o componente seja notificado a respeito. Anteriormente, fizemos componentes se comunicarem com o PubSub.

De volta ao TratadorErros.js, queremos que ao encontrarmos um erro, ele seja publicado. Queremos que ele seja publicado no canal de erro-validação do formulário. Apesar do TratadorErrosnão ser um componente, ele poderá fazer uso do PubSub.

```js
import PubSub from 'pubsub-js';

export default class TratadorErros {
  publicaErros(erros){
      for(var i=0;i<erros.errors.length;i++){
          var erro = erros.errors[i];
          PubSub.publish("erro-validacao",erro);
      }
  }
}
```

Publicamos! Agora, alguém precisará ouvir. Vamos incluir o componentDidMountno InputCustomizado. Esta será a função chamada pelo React, assim que o componente for ser exibido na tela. Nesta caso especifico, poderíamos utilizar também o ComponentWillMount(), porque não queremos manipular o estado do componente com algo que seja via Ajax. Fica a seu critério, qual utilizar. No nosso caso, nós usaremos o componentDidMount().

Vamos importar o PubSub.

```js
import React, { Component } from React;
import PubSub from 'pubsub-js';
```

Em seguida, iremos nos inscrever no evento de publicação de erro.

```js
componentDidMount() {
    PubSub.subscribe("erro-validacao",function(topico,erro)){

    });
}
```

Adicionamos a função que receberá o nome do topico e o objeto erro.

Quem já cursou o curso Avançado de JavaScript sabe que poderíamos utilizar as zero functions, chamadas de lambdas. Porém, neste caso, não existe muita vantagem em usá-las. Optaremos por usar a sintaxe que já é suportada em todas as versões do JavaScript.

Então, quando chegar o erro, iremos chamar o bind() para linkarmos o this do React.

```js
componentDidMount() {
  PubSub.subscribe("erro-validacao",function(topico,erro)){
      this.setState({msgErro:erro.defaultMessage});
  }.bind(this));    
  };
}
```

Definimos a propriedade de JSON, msgErro.

No navegador, ele veremos que alguma não está funcionando tão bem.

![image](https://cloud.githubusercontent.com/assets/14116020/24214467/5bb5c7a2-0f14-11e7-972e-baa382cb812e.png)

Apareceram três mensagens, mas apenas um campo está inválido. Tente responder por que a mensagem está sendo exibida nos três campos.
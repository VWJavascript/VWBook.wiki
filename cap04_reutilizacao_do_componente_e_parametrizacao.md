# Reutilização do componente e parametrização

Nós já estamos gravando novos autores no cadastro. No entanto, quando inserimos os dados no formulário, a tabela não é renderizada. É necessário dar um refresh na página, para que a tabela seja atualizada. Não é o que nós queremos.

Então, vai pensando numa solução. Para dispararmos o update de um componente, o que é necessário alterar para o React compreender o que precisa ser feito? Vamos entender qual é a resposta da API.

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
       console.log(resposta);
       console.log("enviado com sucesso");
       this.setState({lista:resposta});        
     },
     error: function(resposta){
       console.log("erro");
     }      
   });
 }
```

Vamos ver o que será retornado:

![image](https://cloud.githubusercontent.com/assets/14116020/24084392/393a4070-0cc8-11e7-8a52-fd94c42c0a2a.png)

Talvez, você já tenha chegado a conclusão de que se queremos que um componente seja renderizado novamente, basta que o state do componente seja modificado. É desta forma que disparamos a trigger de atualização de componente.

```js
//...
success: function(resposta){
  console.log(resposta);
  console.log("enviado com sucesso");
  this.setState({lista:resposta});        
}
```

Dentro do success, nós informamos que a lista deve ser atualizada com a resposta. Vamos fazer um novo teste, gravando os dados do "Guilherme".

![image](https://cloud.githubusercontent.com/assets/14116020/24084396/4b2f4e1a-0cc8-11e7-907c-600c67fc057e.png)

Mas recebemos uma mensagem de erro. Por quê? Porque esquecemos de chamar o bind e especificar que queremos trabalhar com o this do React.

```js
//...
success: function(resposta){
  console.log(resposta);
  console.log("enviado com sucesso");
  this.setState({lista:resposta});
}.bind(this).
error: function(resposta){
  console.log("erro")
}
```

![image](https://cloud.githubusercontent.com/assets/14116020/24084399/5d501c50-0cc8-11e7-98a4-1abcea51dd51.png)

Nós conseguimos atualizar o estado.

No nosso caso, simplesmente trocamos a propriedade da lista. Mas teríamos outra opção. Poderíamos acessar a lista e guardá-la em uma variável listaAtual.

```js
//...
success: function(resposta){
  var listaAtual = this.state.lista;
  listaAtual.push();
  this.setState({lista:resposta});
}.bind(this).
error: function(resposta){
  console.log("erro")
}
```

Nós poderíamos tentar pegar o último elemento da resposta. Ou poderíamos substituir a resposta com a lista atual.

```js
success: function(resposta){
  var listaAtual = this.state.lista;
  listaAtual.push();
  this.setState({lista:listaAtual});
}.bind(this).
error: function(resposta){
  console.log("erro")
}
```

No entanto, com esta abordagem o código ficaria mais complexo. Nós não teríamos a opção de modificar o Back-End, porque ele retorna a nova listagem. Mesmo se ele retornasse apenas uma listagem, se três clientes estivessem acessando o cadastro, não conseguiremos ver os cadastros de todos ao mesmo tempo. Então, será mais simples recebermos a resposta completa e colocar a nova listagem na tabela.

```js
success: function(resposta){
   this.setState({lista:resposta});
 }.bind(this).
 error: function(resposta){
   console.log("erro")
 }
```

Nós conseguimos realizar o primeiro cadastro, inserimos e listamos dados. Mais adiante iremos tratar o problema da validação.

Você pode estar se perguntando "mas todos os componentes estão no mesmo arquivo JavaScript?". Os inputs ficaram repetitivos também. Nós deixaremos a View grande e o código ficou um pouco difícil de entender.

Será que nós precisamos de tanta repetição? Por que precisamos criar componentes? Responderemos estas perguntas mais adiante.
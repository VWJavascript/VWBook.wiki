# Atualização de estado no componente

Temos a lista e estamos mantendo o estado dentro do componente. Além de estarmos usando a variável **state**, porém ela está sendo inicializada com o valor estático. No entanto, queremos que JSON seja retornado por meio da API.

Vamos apagar o JSON do state.

```js
constructor() {
  super();
  this.state = {lista : []};
}
```

Se a nossa tela for recarregada, não terá mais mais as informações anteriores.

Precisamos que os dados venham de algum lugar para popular a tabela, sem fazer uma nova requisição, considerando que estamos falando de uma **single page aplication**. Queremos entrar uma vez na página e não dar reload novamente. Logo, estamos falando de **requisições assíncronas**, **AJAX**. Nós vamos usar o **jQuery** para executar os AJAX, porque será a forma mais fácil. Vale ressaltar que poderemos instalar o jQuery como dependência do **Node.Js** já que estamos usando o **create-react-app**. Com isso, poderemos importar o módulo como se fosse o **ECMAScript 6** e o **Webpack** transformará isso para versão final do JavaScript que rodará no navegador.

No **App.js**, vamos importar o jquery.

```js
import React, { Component } from 'react';
import './css/pure-min.css';
import './css/side-menu.css';
import $ from 'jquery';
```

Observe que demos um apelido (antecedido pelo cifrão $) para o módulo jquery. Veja que também já podemos vê-lo no menu da lateral.

![image](https://cloud.githubusercontent.com/assets/14116020/24083884/86943b28-0cbe-11e7-8cc6-c933a184cb66.png)

Nós temos um construtor que é chamado quando o componente é instanciado. Teríamos a opção de já enviar o ajax da jQuery a partir do construtor.

```js
constructor() {
  super();
  this.state = {lista : []};
  $.ajax({
      url:"http://localhost:8080/api/autores"
      dataType: 'json',
      success:function(resposta){
        this.state = {lista:resposta};
      })
    }
  );
}
```

Nós poderíamos escrever o código do Ajax, incluindo o tipo de dados que espera os que seja retornado, e ele funcionaria perfeitamente. Faltaria ainda um detalhe, mas funcionaria. No construtor, devemos inicializar valores, qualquer coisa simples do seu componente, como inicializar o estado, por exemplo.

Nós queremos que estes dados sejam carregados e atualizados na tela.

Porém, existe uma questão de boa prática do React para considerarmos. O React fornece funções que serão chamadas em determinados ciclos de vida do componente. Uma delas é **componentDidMount()** usada quando o componente acabou de ser montado. Ela será chamada logo após o método **render()** ser invocado pela primeira vez.

Uma outra função é o **componentWillMount()**, que será chamada antes da invocação do **render()**.

```js
constructor() {
  super();
  this.state = {lista : []};

componentWillMount()
  $.ajax({
      url:"http://localhost:8080/api/autores",
      dataType: 'json',
      success:function(resposta){
        this.state = {lista:resposta};
      }
    }
  );
}
```

Eu sugiro que você siga as boas práticas do React. Os projetos Reacts do mercado costumam seguir estas práticas. É incomum encontrar projetos que façam Ajax direto do construtor.

Já colocamos o Ajax, agora, se mexernos no estado, precisamos que a tela seja novamente renderizada.

Porém, se testarmos nosso código no navegador, não veremos nada. Se pesquisarmos no Console, ele indicará que ocorreram vários erros.

![image](https://cloud.githubusercontent.com/assets/14116020/24083888/a529db88-0cbe-11e7-9f52-0f9a8920bcac.png)

O primeiro erro indicado é o de sintaxe. Isso ocorreu, porque adicionamos um **;** a mais na chave abaixo do **this.state**. Com a correção, nosso código ficará assim:

```js
constructor() {
  super();
  this.state = {lista : []};

componentWillMount(){
  $.ajax({
      url:"http://localhost:8080/api/autores",
      dataType: 'json',
      success:function(resposta){
        this.state = {lista:resposta};
      }
    }
  );
}
```

![image](https://cloud.githubusercontent.com/assets/14116020/24083890/b5747e76-0cbe-11e7-9944-fcad22a63a63.png)

Mas veja que não aparece a tabela. No console, veremos que ele tento fazer GET para o endereço da API de autores, mas o nosso sistema está fora do ar.

Vamos até o diretório onde colocamos o arquivo **jar-cdc-react.jar**.

![image](https://cloud.githubusercontent.com/assets/14116020/24083893/c143a614-0cbe-11e7-80c5-983fc7248fe3.png)

Nós disponibilizamos o endereço do Heroku, no entanto, ele destrói os servidores quando eles ficam muito tempo sem serem acessados.

![image](https://cloud.githubusercontent.com/assets/14116020/24083899/e3b4a298-0cbe-11e7-945a-73f675229c27.png)

Está funcionando, mas eu não recomendo que você dependa do HeroKuapp. Nós poderíamos aproveitar o endereço que vemos na tela, no código. Mas o arquivo JAR já tem um servidor embutido. A aplicação já está rodando, e com o Java instalado, você usará o seguinte comando no Terminal.

```sh
Alura-Azul:alberto alura$ java -jar jar-cdc-react.jar
```

Quando ele começar a rodar a sua aplicação, vão aparecer alguns logs no seu Console. Depois, no navegador mudaremos o endereço para **localhost:8080/api/autores**. Com isso, não dependeremos do servidor estar no ar, porque a aplicação está na sua máquina.

Se tentarmos subir a aplicação no navegador, ele funcionará corretamente, mas também não atualizou a tabela. Este é um ponto importante.

Nós definimos o estado com a variável state, que foi associado ao JSON. Depois, redefinimos a variável state, associando um JSON, mas com a variável lista juntamente com o resposta. A resposta está sendo retornada. Podemos ver isso, adicionando o console.log no código abaixo:

```js
constructor() {
  super();
  this.state = {lista : []};

componentWillMount(){
  $.ajax({
      url:"http://localhost:8080/api/autores"
      dataType: 'json',
      success:function(resposta){
        console.log(resposta);
        this.state = {lista:resposta};
      }
    }
  );
}
//...
```

![image](https://cloud.githubusercontent.com/assets/14116020/24083908/1488d22c-0cbf-11e7-9216-34824534b612.png)

Vemos três objetos sendo visualizados.

A questão é que sempre que mudemos de estado, o React deve invocar a função **render()**. Mais adiante, teremos uma explicação profunda sobre o assunto.

Nós queremos modificar o estado e que ele renderize novamente o componente. Poder delegar esta função para o React é uma das grandes vantagens.

Mas seria esperar demais se nós mudássemos uma variável e o React ficasse observando o que está acontecendo. Ele precisaria ter um looping infinito. Iria consumir demais a sua CPU. O melhor é invocarmos uma função do React chamada **setState** e passe para ele o state com a propriedade que nós queremos que seja atualizada.

```js
constructor() {
  super();
  this.state = {lista : []};

componentWillMount(){
  $.ajax({
      url:"http://localhost:8080/api/autores"
      dataType: 'json',
      success:function(resposta){
        console.log(resposta);
        this.setState({lista:resposta});
      }
    }
  );
}
//...
```

Desta forma, nós informamos para o React que estamos alterando o estado e que ele precisa renderizar novamente o componente.

No entanto, se testarmos novamente, vamos nos decepcionar. A aplicação ainda não vai funcionar.

![image](https://cloud.githubusercontent.com/assets/14116020/24083912/29d1b568-0cbf-11e7-9c5c-6dee9fb09657.png)

Por isso, você recebeu a recomendação de não criar o código durante a explicação.

A mensagem de erro diz:

```js
Uncaught TypeError: this.setState is not a function
```

Vamos ver novamente no Console.

![image](https://cloud.githubusercontent.com/assets/14116020/24083915/3dc2ce9a-0cbf-11e7-9a91-75c15317b37f.png)

O **this** que aparece no Console está a ver com a **jQuery** e não com o **React**. No entanto, o jQuery não tem a função setState.

Vamos ter que fazer uma alteração muito importante para que o nosso código funcione. Toda função do JavaScript tem um método chamado **bind()**. Nós iremos usá-lo e informar que o **this** da função é do **React**.

```js
componentWillMount(){
  $.ajax({
      url:"http://localhost:8080/api/autores"
      dataType: 'json',
      success:function(resposta){
        console.log(this);
        this.setState({lista:resposta});
      }.bind(this)
  }
);
```

Agora, conseguiremos ver a tabela.

![image](https://cloud.githubusercontent.com/assets/14116020/24083926/50af73c8-0cbf-11e7-8da4-789bada27e34.png)

Após usarmos **setState()**, ele chamou o **render()**.

A seguir, veremos um detalhe interessante. Se o **WillMount** será chamado antes do **render()**. Vamos ver no Console.

```js
componentWillMount(){
  $.ajax({
      url:"http://localhost:8080/api/autores"
      dataType: 'json',
      success:function(resposta){
        this.setState({lista:resposta});
        }.bind(this)
  }
);

render() {
  console.log("render");
  return (
    <div id="layout">
//...
```

![image](https://cloud.githubusercontent.com/assets/14116020/24083931/63690a92-0cbf-11e7-9e68-9a6bf0f52934.png)

A mensagem de Warning veremos mais adiante. Agora, veja que ele chamou primeiro o **WillMount** e depois chamou o **render** duas vezes, porque nossa chamada é **assíncrona**. Por isso, ele delegará a execução do Request e em seguida, continuará com a execução. Depois, virá a chamada do **render**. Para entendermos melhor, vamos ver a mensagem chegou a resposta no Console. E vemos o render novamente.

```js
componentWillMount(){
  console.log("willMount");
  $.ajax({
      url:"http://localhost:8080/api/autores",
      dataType: 'json',
      success:function(resposta){
        console.log("chegou a resposta");
        this.setState({lista:resposta});
      }.bind(this)
  }
);
```

O componente chamará o **render()** sempre que você chamar o **setState()**. Isto significa que nós nunca mais precisaremos concatenar as tags **<tr>** da tabela ou mexer manualmente na estrutura dos elementos. Nós só temos que nos procupar com o estado e o React se ocupa de fazer a mágica.

Mais adiante, veremos alguns detalhes sobre os ciclos de vida. Nós vimos o **componentWillMount()**, conheceremos outra função do ciclo de vida que é indicada pela documentação do React para casos em que queremos trabalhar com Ajax. Também veremos por que está aparecendo a mensagem com warning. E veremos uma explicação final sobre o que está sendo retornado.
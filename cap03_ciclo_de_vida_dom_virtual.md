# Ciclo de vida DOM virtual

Nós já criamos a listagem dinâmica. Agora, vamos ver mais alguns detalhes sobre o React.

Anteriormente falamos sobre a função do ciclo de vida do **componentWillMount()**, que é chamada antes da **render()** ser invocada. Vamos conhecer mais o que está acontecendo nos bastidores.

Faltou falar sobre um detalhe. O **componentWillMount()** não executa nenhuma lógica, não faz nenhuma preparação de informações que ficarão armazenadas no estado do componente que já poderá ser aproveitada para primeira invocação do **render()**.

```js
constructor() {
  super();
  this.state = {lista : []};

componentWillMount(){
  console.log("willMount");
  $.ajax({
      url:"http//localhost:8080/api/autores"
      dataType: 'json',
      sucess:functio(resposta){
        console.log("chegou a resposta");
        this.setState = ({lista:resposta});
      }
    }
  );
}
//...
```

![image](https://cloud.githubusercontent.com/assets/14116020/24084014/4148144c-0cc1-11e7-891c-1b39b4107978.png)

A única coisa que o **willMount** faz é disparar a requisição assíncrona. O ideal seria que ele fosse utilizado quando fizéssemos uma **requisição síncrona**. Por exemplo, essa lista poderia ser localizada do **local Storage do navegador** do seu cliente. Você poderia manter uma lista armazenada local e recuperar os dados. Como a nossa requisição é **assíncrona**, não faz muito sentido passar por esta função antes de passar pela renderização. Uma função mais apropriada seria a **componentDidMount**, que só será chamada após a primeira renderização.

```js
constructor() {
  super();
  this.state = {lista : []};

componentDidMount(){
  console.log("didMount");
  $.ajax({
      url:"http//localhost:8080/api/autores"
      dataType: 'json',
      sucess:functio(resposta){
        console.log("chegou a resposta");
        this.setState = ({lista:resposta});
      }
    }
  );
}
//...
```

Desta forma, renderizamos o que é necessário, e acabou. Caso seja necessário será feito uma atualização do estado que será refletido em outra renderização do componente.

Podemos consultar a documentação do **React LifeCycle**, na parte referente aos métodos, veremos que existem outras funções do ciclo do React.

![image](https://cloud.githubusercontent.com/assets/14116020/24084022/5835e44a-0cc1-11e7-8a54-d403586d3c85.png)

Por exemplo, se a tela for super completa, será que é vantajoso chamar o render para todos os componentes? Pode ser um processo pesado. Para estes casos, temos uma função chamada shouldComponentUpdate.

![image](https://cloud.githubusercontent.com/assets/14116020/24084028/637f8c34-0cc1-11e7-927b-27d165fb0808.png)

Você pode verificar a documentação e ver mais a respeito.

![image](https://cloud.githubusercontent.com/assets/14116020/24084031/6d8a57d6-0cc1-11e7-8ed8-a12331e8e554.png)

A mensagem nos diz que cada linha da tabela, com os vários elementos dentro de um elemento pai (a tabela) deveria ter um identificador. Na verdade, a pergunta é para que ele precisa que cada elemento tenha um identificador próprio. Para entendermos isso, precisamos compreender como o **React** trabalha. O React, sempre que chamamos o **setState()**, ele chamará o **render()**. Entre ele retornar o que foi retornado pelo render e aplicar essa alteração diretamente na página, existe uma distância. O algoritmo dele de atualização do DOM da sua página. A solução mais simples seria chamar o **setStages** e atualizar o DOM inteiro da página. Ele nem teria a oportunidade de cometer o erro. Porém, se a tela for complexa, existe uma grande chance de ficar lento.

Vamos voltar para o arquivo **App.js** e entender qual é a grande sacada do React. Lembrando que nós estamos usando um plugin do **Babel** que transformará um código **JSX** para outro que seja válido em JavaScript e para uma chamada do React.

```js
render() {
  console.log("render");
  return (
    React.createElement("div",{id:"layout"},React.createElement("a",{}))
    <div id="layout">
        <a href="#menu" id="menuLink" className="menu-link">
            <span></span>
        </a>
        <div id="menu">
//...
```

Com o React não retornaremos strings diretamente. Nós retornaremos vários elementos do React, que chamamos de **React Elements**. São eles que compõem o que chamamos de **DOM virtual**. Você encontrará mais ao respeito, na documentação.

A função **render()** retornará um conjunto de objetos do React - ou seja, parte do **Virtual DOM**. Ele pega o que foi retornado e avalia com Virtual DOM que está aplicado neste exato momento. Se tiver distinção, então ele irá alterar o estado do DOM real da sua tela.

Para isto, foi criado um algoritmo para que esse processo fosse realizado o mais rápido possível. Se a **render()** ora retornar uma <div> ou <table>, será fácil identificar essa diferenciação. A dificuldade estará nos casos em que sempre retornamos uma **<tbody>** com cinco **<tr>**s, mas com o conteúdo diferente. Para que ele identifique essa mudança será preciso o que é chamado de **reconciliação** (você encontrará mais a respeito nesta parte da documentação).

Ele precisará retirar o **diff**, ver se houve alguma mudança e fazer a alteração se for necessário. Quando temos elementos filhos que se repetem dentro de um pai, a sugestão é que adicionemos uma propriedade chama **key** no elemento.

```js
<tbody>
{
    this.state.lista.map(function(autor){
      return (
        <tr key={autor.id}>
          <td>{autor.nome}</td>
          <td>{autor.email}</td>
        </tr>
      );
    })
  }
</tbody>
```

Observe que usamos um valor que sabemos que se repete, no caso o **id **do autor. Se o seu objeto não tem id, concatene informações, use a função de hash e que gere um valor único.

No nosso exemplo, ficou fácil, porque ele precisa apenas identificar se o **id** modificou dentro dos **<tbody>**, ele simplesmente aplicará a alteração.

Vamos abordar um último tópico.

No nosso código, onde nós concatenamos elementos do nosso DOM? Quando carregamos a lista, onde demos um **append** na tabela? Ou onde você jogaria o código de um remove da linha? Nós não fizemos isso.

Nós apenas retornamos vários **React Elements**, e em um determinado ponto, nós estamos concatenando um código dinâmico que também irá gerar vários elementos do próprio React.

Porém, no nosso caso, o código não mudará. O que será alterado é o estado. Sempre que o **setState()** for chamado, o React invocará a função **render()**. Costumamos dizer que não manipulamos os elementos com o React, nós declaramos como queremos que um trecho de HTML se comporte. Então, o React será responsável pela manipulação em função das suas invocações do **setState**. Esta é uma informação super importante. Nós declaramos um comportamento, e o estado do componente indicará o que o React deverá fazer. Ele invocará o **render()** novamente, será aplicado um novo estado no seu componente, talvez seja gerado um novo **Virtual DOM**. Logo, ele irá aplicar as aplicações na página.

Meu objetivo era aprofundar mais nestes detalhes.
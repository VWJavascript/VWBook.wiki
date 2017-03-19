# Manutenção de estado no componente

Nos importamos o nosso layout e já conseguimos visualizar a versão do cadastro que será utilizada.

![image](https://cloud.githubusercontent.com/assets/14116020/24083703/0172d100-0cbb-11e7-8bb0-f1922721794c.png)

Porém, ele ainda está estático. Nós somos obrigados a implementar o método render(), porque ele que é invocado pelo React para retornar o pedaço de HTML na View.

Se olharmos no código, vemos que ele está estático. O menu e os campos do formulários devem ser assim mesmo, mas a tabela não. E nisto que iremos trabalhar agora: trabalhar com os dados da tabela dinamicamente. Quando falamos que o React nos ajuda a criar os nossos componentes, e que estes terão vida ou estado, falamos de certas similaridades com orientação de objeto.

Até agora a classe App definiu comportamento, usando a função render(). Como podemos ver no início do arquivo App.js.

```js
class App extends Component{
  render() {
    return (
      <div id="layout">
          <a href="#menu" id="menuLink" className="menu-link">

              <span></span>
          </a>

          <div i="menu">
              <div className="pure-menu">
                  <a className="pure-menu-heading" href="#">Company</a>
                  <ul className="pure-menu-list">
                      <li className="pure-menu-item"><a href="#" className="pure-menu-link">Home</a></li>
                      <li className="pure-menu-item"><a href="#" className="pure-menu-link">Autor</a></li>
                      <li className="pure-menu-item"><a href="#" className="pure-menu-link">Livro</a></li>
                  </ul>
//...
```

O método render() é invocado e depois retornará o trecho de HTML. Lembre-se que estamos usando o JSX, logo será transformado para invocações React.createElemente retornará a versão do DOM que será colocada na página pelo React. Tudo isso se refere a comportamento. No entanto, em orientação para objetos falamos de comportamento e estado - que ainda não foi adicionado na nosso código.

Em seguida, adicionaremos um estado ao Component. Ao misturarmos comportamento e estado, teremos um objeto de verdade. Vamos começar declarando um constructor(). A sintaxe usada será o ECMAScript 6, caso tenha alguma dúvida, consulte nossos cursos de JavaScript Avançado da Alura e fique mais à vontade com o assunto.

```js
class App extends Component {
  constructor() {
    this.state = {lista : []};
  }
//...
}
```

Observe que utilizamos a variável disponibilizada pelo React, chamada state. Nela, guardaremos o JSON que representa o estado do objeto. Dentro, iremos colocar a lista de autores.

Nós vamos rodar novamente o npm start para subir o servidor de desenvolvimento. E ele indicará que tivemos um falha de compilação. Esta ação evita que o erro só seja descoberto já no navegador.

![image](https://cloud.githubusercontent.com/assets/14116020/24083709/1c091d30-0cbb-11e7-8857-28370012ac5d.png)

A mensagem nos avisa que não podemos chamar o this antes de usarmos o super(), que a invocação do construtor do Component. Após isto, o this será setado e poderemos utilizá-lo.

```js
class App extends Component {
  constructor() {
    super();
    this.state = {lista : []};
  }
//...
```

Não teremos mais o problema com a compilação, mas não veremos mudança no cadastro. Até aqui, apenas avisamos ao React que guardamos a variável lista associado com o array, no state.

Dado que teremos uma lista, precisamos exibir as informações. Para começar, adicionaremos alguns dados estáticos.

```js
this.state = {lista : [{nome:'alberto', email:'alberto.souza@caelum.com.br',senha:'123456'}]};
```

Agora desceremos no código até a tag <tbody>em que temos outra informação estática.

```html
<div>
    <table className="pure-table">
      <thead>
        <tr>
          <th>Nome</th>
          <th>email</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Alberto</td>
          <td>alberto.souza@caelum.com.br</td>
        </tr>
      </tbody>
    </table>
</div>
```

Onde tem o código estático com os dados do Alberto, vamos gerar um código dinâmico. Sempre que falarmos em código dinâmico, precisaremos usar as chaves do JSX. Dentro delas, guardaremos o state.

```html
<tbody>
  {
    this.state.lista
  }
</tbody>
```

Do array de objetos literais lista nós devolvemos partes de HTML. Para cada novo cadastro que for feito no formulário, teremos que criar uma nova <tr>. No ECMAScript 6 foi incorporada uma função chamada map, usada geralmente quando temos um vetor (uma lista) e queremos mapeá-lo para outro vetor. No nosso caso, queremos mapear a lista de autores, para uma lista de trechos de HTML. E informaremos que vamos retornar uma <tr>, o que significa que devolveremos React.createElement.

```js
<tbody>
  {
    this.state.lista.map(function(autor){
      return (
        <tr>
        </tr>
       );
      })
  }
</tbody>
```

Para cada linha do autor, vamos exibir o "Nome" e o "Email".

```js
<tbody>
  {
    this.state.lista.map(function(autor){
      return (
        <tr>
          <td>{autor.nome}</td>
          <td>{autor.email}</td>
        </tr>
        );
      })
  }
</tbody>
```

Vamos compilar e ver se tudo está funcionando bem.

![image](https://cloud.githubusercontent.com/assets/14116020/24083717/58c21498-0cbb-11e7-9791-f0587b97d308.png)

Aparentemente, o nosso código funciona. Mas vamos fazer outro teste. A informação estática que foi preenchida com meu email, vou substitur pelo email "heisenberg@gmail.com".

```js
<tbody>
 <tr>
   <td>Alberto</td>
   <td>heisenberg@gmail.com</td>
 </tr>
</tbody>
```

![image](https://cloud.githubusercontent.com/assets/14116020/24083721/678c4a34-0cbb-11e7-8cf7-72f82780bd56.png)

Desta forma que mantemos estados dentro dos nossos componentes. Nós apenas começamos, por enquanto, o estado ainda é estático. Mas já montamos um componente com informações dinâmicas.

Mais adiante, iremos alterar o componente com informações estáticas para que este recupere os dados da API e montando-os em tempo de execução.
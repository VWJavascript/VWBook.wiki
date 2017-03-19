# Importando o CSS

Nós já conseguimos importar o projeto, mostramos um pouco de tudo que o **create-react-app** pode fazer. Ele trouxe parte do **Webpack** que pegou o nosso código escrito para **Node.js** e transformou em um código que pudesse rodar no navegador. Usamos também o **Babel** que fez as transformações de **JSX** para códigos válidos.

Agora, vamos começar a deixar a aplicação com a cara que desejamos. Usaremos um projeto que tem vários CSS prontos, chamado **Pure CSS** - mais simples que o Bootstrap.

![image](https://cloud.githubusercontent.com/assets/14116020/24083397/e86ce070-0cb4-11e7-8ff2-183f3b8f5536.png)

O projeto é bastante simples, usaremos um layout semelhante ao do Pure CSS, teremos a navegação no menu da lateral esquerda, enquanto o cadastro estará no conteúdo central da página.

Primeiramente, faremos o download do arquivo **.zip** do Pure CSS. O site também oferece o CSS de estilos prontos, nós aproveitaremos o Responsive Side Menu.

![image](https://cloud.githubusercontent.com/assets/14116020/24083400/f5564ef2-0cb4-11e7-878e-bf7e5f2663c1.png)

Os arquivos serão salvos na pasta Downloads.

![image](https://cloud.githubusercontent.com/assets/14116020/24083403/005f20e4-0cb5-11e7-9e59-a9ff9c79d27e.png)

Queremos entrar na pasata **pure-release-0.6.0** e depois, selecionar o **pure-min.css**.

![image](https://cloud.githubusercontent.com/assets/14116020/24083406/0b42cd1c-0cb5-11e7-9692-e71383d56d33.png)

Vamos voltar para o Terminal. Lembrando que todos os arquivos referentes ao código-fonte, guardaremos no **src**.

Vamos criar uma nova pasta **css**.

```sh
Alura-Azul: src alura$ pwd
/Usersalura/Documents/alberto/cdc-admin/src
Alura-Azul:src alura$ mkdir mkdir css
```

Depois, navegaremos dentro dessa pasta.

```sh
Alura-Azul: css alura$ pwd
/Users/alura/Documents/alberto/cdc-admin/src/css
Alura-Azul:css alura$ cp ~/Downloads/pure-release-0.6.0/
```

Em seguida, vamos entrar e copiar o **pure-min.css**.

```sh
Alura-Azul:css alura$ cp ~/Downloas/pure-release-0.6.0/pure-min.css
```

Após fazermos a cópia, navegaremos para layouts.

```sh
Alura-Azul:css alura$ cp ~/Downloads/pure- .
pure-layout-side-menu/     pure-release-0.6.0/
pure-layout-side-menu.zip  pure-release-0.6.0.zip
Alura-Azul:css alura$ cp ~/Downloads/pure-layout-side-menu/css/layouts/side-menu.css .
Alura-Azul:css alura$
```

Vamos copiá-lo igualmente.

```sh
Alura-Azul:css alura$ ls -l
total 56
-rwxr-xr-x@ 1 alura  staff   17286 Sep 5 15:38 pure-min.css
-rwrr-xr-x@ 1 alura  staff    5016 Sep 5 15:38 side-menu.css
Alura-Azul:css alura$
```

Agora, copiamos os dois arquivos CSS. Até o momento, estamos importando um arquivo **App.css**, que já existia desde que baixamos o **create-react-app**.

![image](https://cloud.githubusercontent.com/assets/14116020/24083419/41f6c462-0cb5-11e7-9104-87b38df9394e.png)

Mas não queremos usar este arquivo.

Este importe de CSS só será possível, porque o **Webpack** transforma o CSS em um código JS. Na documentação do JavaScript não existe nenhuma especificação que nos permita importar CSS.

O arquivo que queremos importar é o **pure-min.css**.

```js
import React, { Component } from 'react';
import logo from './logo.svg';
import './css/pure-min.css';
import './css/side-menu.css';
```

Observe que também importaremos o arquivo **side-menu.css**.

Para verificarmos se tudo corre bem, podemos usar o comando **start** na pasta padrão. Ele subirá o projeto, e irá inicializá-lo no servidor de desenvolvimento.

![image](https://cloud.githubusercontent.com/assets/14116020/24083423/5515a50e-0cb5-11e7-82f6-0ccb6547336a.png)

Agora, que já temos o CSS importado, vamos começar a brincar com o React. Nós já citamos que ele é muito utilizado para a construção de páginas e seus componentes. Vimos também que com ele podemos escrever HTML, dentro do JS. Vamos voltar para o nosso arquivo HTML e apagar o extenso comentário que havia nele. Observe que temos uma **div** de marcação: **id="root"**. Ele irá procurar automaticamente o **index.js** dentro da pasta **src**. Depois, ele importará itens do React. Temos dois módulos baixados: **react** e o **react-dom**.

Você também teria a opção de baixar o React e criar manualmente a estrutura. Nós pulamos esta parte, mas no fim do curso veremos detalhadamente.

Usando o **create-react-app**, nós estamos rodando o código basicamente usando o **Node.js**. Nele, nós instalamos módulos, que carregam classes expostas por estes. Existem dois módulos que vamos usar com maior frequência: o **ReactDOM** é uma classe que cria os elementos em memória e simula o DOM do seu navegador. Também precisaremos do módulo **React**, que permite criar novos componentes.

No github do Facebook, vemos que é possível criar novos elementos diretamente. Vamos acessar a documentação que é bastante detalhada.

![image](https://cloud.githubusercontent.com/assets/14116020/24083427/5f799ba4-0cb5-11e7-8a48-cdb47f49987c.png)

Nós vemos como poderíamos criar uma **li** ou uma **ul**, mas como usamos o **JSX** não foi necessário. Mas até aqui, estaríamos utilizado tags normais do HTML.

Mas vamos consultar na documentação o que seria necessário para criar novos componentes.

![image](https://cloud.githubusercontent.com/assets/14116020/24083431/69fd6704-0cb5-11e7-9fb6-fceb8bf907b3.png)

Vemos que a **classe React** tem um método chamado **createClass**, com ele podemos criar os nossos componentes.

Se acessarmos o arquivo **App.js**, veremos que estamos criando um Component.

```js
class App extends Component{
  render() {
    return (
      <div className="App>"
        <div className="App-header">
          <img src={logo} className="App-logo" alt="logo" />
          <h2>Welcome to React</h2>
        </div>
        <p className="App-intro">
          To get started, edit <code>src/App.js</code> and save to reload.
        </p>
      </div>
    );
  }
```

E além de importarmos o módulo **React**, fazermos o **import** do **Component** que está dentro do módulo React do Node.js:

```js
import React, { Component } from 'react';
```

Se vamos escrever o Component em classes, faremos o **extends Component**. Se formos usar a sintaxe do JavaScript mais antigo, será preciso invocar o método **createClass** e depois, passaremos as diversas funções que serão chamadas durante a construção da View. Por enquanto, a mais relevante é a função **render()**.

Vamos ver o **render()**, no arquivo **index.js**:

```js
ReactDOM.render(
  <App />,
  document.getElementById('root')
);
```

Nós estamos importando o módulo **App**.

```js
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
import './index.css';
```

Que exportará a si mesmo no fim do arquivo **App.js**.

```js
export default App;
```

Como ele exporta por **default** não é preciso usar as chaves **({})** quando vamos importar no **index.js**.

Já o **Component** não é o módulo default do react, precisamos especificar que queremos o Component no **App.js**.

```js
import React, { Component } from 'react';
```

Nós importamos o módulo **App**, o que permite usar **JSX** que irá transformar a chamada de tag **< App/>** em **React.createElement()** passando como parâmetro o módulo. Vemos o que acontecerá por debaixo do pano, na documentação do React.

![image](https://cloud.githubusercontent.com/assets/14116020/24083445/a986d4dc-0cb5-11e7-9912-bbc0481a05d9.png)

O módulo App exportará a classe que herda de Component, como vimos no **App.js**.

```js
class App extends Component {
}
```

E então, a mágica começa a acontecer. Na **DOM virtual** será criado o seu componente.

Agora, qual método será chamado na **class App**? O que será retornado pelo **render()**. Por isso, precisamos que ela esteja definida na nossa classe.

Porém, nós queremos retornar outro HTML. Vamos no **pure-layout-side-menu**, depois em **index.html** e então, selecionaremos o **layout** padrão do código. A parte selecionada começará a partir da seguinte linha:

```html
<div id="layout">
```

Copiaremos tudo, até o fechamento da <div>. Atualmente, o arquivo App.js, está assim:

```js
class App extends Component{
  render() {
    return (

    );
  }
}
 export default App;
```

Em seguida, vamos colar o HTML copiado do index, logo após o return. Fizemos a proeza de usar código HTML em um arquivo de formato JavaScript. Se não pudéssemos fazer isto, nunca poderíamos usar o React.

Mas se formos testar no navegador, teremos problemas com a compilação.

![image](https://cloud.githubusercontent.com/assets/14116020/24083453/cb3c593a-0cb5-11e7-9131-78be9a23891d.png)

Vemos na mensagem que o token é inválido. Esse comentário de HTML não é aceito. Se quisermos manter o comentário, teremos que fazer um código dinâmico, usando as chaves({}).

```js
{ /*Menu toggle*/}
```

Criamos um comentário comum de JS. Ele já será aceito pelo navegador, mas faltaram coisas para serem alterados.


![image](https://cloud.githubusercontent.com/assets/14116020/24083460/dc77bd7a-0cb5-11e7-932c-e8d00c74962e.png)

Ele apontou que falta fechar algumas tags. Vamos começar pela linha 52 que tem um <img>. Podemos ter um código XML no código JavaScript, mas para que ele seja válido precisamos fechar as tags.

Depois, veremos um outro tipo de mensagem.

![image](https://cloud.githubusercontent.com/assets/14116020/24083463/e7ae9498-0cb5-11e7-9ef0-7a7b6c8b127f.png)

Este problema com o warning nós resolveremos mais adiante. É um caso de propriedade duplicada, então por enquanto, não veremos isso. Não é um erro, mas sim um aviso.

Se testarmos a página no navegador, veremos que ela foi carregada...

![image](https://cloud.githubusercontent.com/assets/14116020/24083466/f378995e-0cb5-11e7-9a1d-2d2991867643.png)

Mas sem o CSS. Isto aconteceu porque utilizamos o **class** para definir a classe dos elementos no arquivo **App.js**.

```html
<a href="#menu" id="menuLink" class="menu-link">
```

Já explicamos que o **class** é uma palavra reservada do **ECMAScript**. No **JSX**, precisamos substituir por **ClassName**. Nós podemos usar o "Find > Replace" do editor ou fazer as alterações manualmente. A parte inicial do código ficará assim:

```js
import React, { Component } from 'react';
import './css/pure-min.css';
import './css/side-menu.css';

class App extends Component {
  render() {
    return (
<div id="layout">
//...
```

Lembre-se de que o **JSX** suporta marcação HTML, mas o atributo class das tags HTML já é uma palavra reservada.

Observe que não substituímos a class do App, porque se trata da classe em si.

Se rodarmos a página no navegador, já veremos que o CSS foi carregado.

![image](https://cloud.githubusercontent.com/assets/14116020/24083472/0e0ced92-0cb6-11e7-95f8-2a48c81a01f8.png)

Até aqui começamos a mexer com o React, herdamos de Components, pedimos para ReactDOM renderizar. Nós adicionaremos o layout padrão do cadastro mais adiante.
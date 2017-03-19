# Um pouco de jsx e babel

Já subimos a nossa aplicação, configurou o ambiente, falamos do **Node.js** e do **npm**. Também usamos o **create-react-app** para criar a nossa aplicação. Mas antes de começarmos a modificar o Hello World, vamos rever o que foi gerado, para não termos a impressão de que tudo foi criado magicamente.

Com o comando **npm start** vamos subir a aplicação. Ao usarmos o **create-react-app**, ele trouxe um servidor simples que subiu o nosso HTML rapidamente. Desta forma, tornou-se possível acessá-lo usando uma porta.

Outro ponto é que quando rodamos o **npm start**, ele executara um comando. Quando criamos um projeto que rodará dentro do Node e usa o npm, automaticamente, será gerado um arquivo chamado **package.json** que terá as explicações do seu projeto.

```json
{
  "name": "cdc-admin",
  "version": "0.1.0",
  "private": true,
  "devDependencies": {
    "react-scripts": "0.3.1"
  },
  "dependencies": {
    "recat": "^15.3.1",
    "react-dom": "^15.3.1"
  },
  "scripts": {
    "start": "react-scripts start",
    "built": "react-scripts build",
    "test": "react-scripts test --env=jsdom",
    "eject": "react-scripts eject"
  },
  "eslintConfig": {
    "extends": "./node_modules/react-scripts/config/eslint.js"
  }
}
```

Temos o nome do projeto, a versão, as dependências que declaramos do projeto. Iremos analisar uma propriedade do arquivo chamada **scripts** e dentro, uma que chama **start**. Quando executarmos **npm start** no Terminal, ele deve executar o comando **react-scripts start**.

O **create-react-app** criou a pasta **node_modules** e podemos ver que uma grande quantidade de itens foi configurado.

![image](https://cloud.githubusercontent.com/assets/14116020/24083097/b8467e6a-0caf-11e7-956e-f2b02e6dec2b.png)

Dentro da pasta da pasta **react-script**, encontraremos a bin, que quando selecionada, veremos **react-scripts.js**. O arquivo executará os comandos necessários para o **create-react-app**, podemos ver que ele chamará o node.

```js
var result = spawn.sync(
  'node',
  [require.resolve('.../scripts/' + script)].concat(args),
  {stdio: 'inherit'}
);
```

Outro ponto que você deve observar está no arquivo **index.js**.

```js
ReactDOM.render(
  <App />
  documente.getElementById('root')
);
```

A linha **<App />** é uma marcação XML, que se fosse simplesmente declarado no código JS não seria válido.

Com o **React**, nós escrevemos uma linguagem escrita sobre JS. Nós utilizamos a linguagem **JSX** que nos permite usar marcações XML.

![image](https://cloud.githubusercontent.com/assets/14116020/24083103/d3ab0d10-0caf-11e7-8d5c-e161f10c15c1.png)

Porém, o seguinte trecho do **App.js** também não seria válido dentro de um componente do React.

```html
<div className="App">
    <div className="App-header">
      <img src={logo} className="app-logo" alt="logo" />
      <h2>Welcome to React</h2>
    </div>
    <p className="App-intro">
      To get started, edit <code>src/App.js</code> and save to reload.
    </p>
  </div>
```

Precisamos conseguir transformar este código não válido, para outro em JS que seja aceito.

![image](https://cloud.githubusercontent.com/assets/14116020/24083110/ebf3781c-0caf-11e7-89c4-079379dde50d.png)

O **Babel** que está é instalado juntamente com o **create-react-app** é um compilador (ou um transpiler) de código fonte JavaScript.

Neste caso, ele pegará um código escrito com **ECMAScript 6**, que ainda só é exportada pelo **Node.js**, e irá suportar a sintaxe inválida do JS. Precisaremos usar o **Babel**, no entanto, na última versão do mesmo, ele vem puro. Isto significa que se você quer que as chamadas do **JSX** sejam convertidas em de **React**, precisaremos de um plugin do React chamado **JSX transform**. No site, vemos o exemplo de uma entrada e saída de um código:

![image](https://cloud.githubusercontent.com/assets/14116020/24083113/f67df316-0caf-11e7-823e-311dcbb7deeb.png)

Seria desanimador ter que escrever este código.

O **Babel** também nos ajudará a escrever classes, usando herança, graças aos imports da versão mais nova do JS.

```js
import React, { Component } from 'react';
import logo from './logo.svg';
import './App.css';

class App extends Component {
  render() {
    return (
      <div className="App">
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
}
export default App;
```

Nós podemos declarar uma biblioteca e importar os módulos expostos por esta. Todas estas features não funcionariam automaticamente dentro do Node.

Vamos conhecer a utilidade de outro plugin do Babel: **ES2015 preset**.

![image](https://cloud.githubusercontent.com/assets/14116020/24083117/0cfe7c14-0cb0-11e7-8c6a-2a4159359683.png)

Com ele, podemos fazer diversas conversões para versões antigas do JS. Este é outro plugin que já vem configurado com o create-react-app. Ele ainda possui um script que ficar verificando se existem falhas no nosso código. Veja o que aconteceria se esquecêssemos de fechar a <div>.

![image](https://cloud.githubusercontent.com/assets/14116020/24083119/1b3308f4-0cb0-11e7-8f90-9e05b60f694d.png)

Observe que ele apontou a falha de compilação no console.

Apenas esses benefícios já fariam valer a pena usar o **create-react-app**, porém, mais adiante conheceremos outros benefícios. Veremos como o seguintes imports serão suportados:

```js
import logo from './logo.svg';
import './App.css';
```

Conheceremos bem o que é feito pelo framework e ver que as coisas não acontecem magicamente no nosso código.
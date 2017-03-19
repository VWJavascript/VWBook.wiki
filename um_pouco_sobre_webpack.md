# Um pouco sobre webpack

No vídeo anterior comentamos sobre o **JSX**, o **Babel** e outros elementos que vieram incorporado pelo **create-react-app** e que não seriam tão fáceis de serem configuradas manualmente. Encontramos alguns itens na versão mais nova do JavaScript no nosso código.

```js
import React, { Component } from 'react';
import logo from './logo.svg';
import "./App.css";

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

Então, nós temos a sintaxe de **import**. Está é uma das maiores vantagens do React, ele permite criar boa parte do código usando sintaxe que será suportada, por exemplo, pelo Babel. Mas o diferencial é que instalamos o React como módulo do Node.Js - não foi necessário baixar o JavaScript. Após a importação, o seu código já funcionará "magicamente" no navegador.

Vamos ver o que o create-react-app teve que configurar:

![image](https://cloud.githubusercontent.com/assets/14116020/24083176/7848b736-0cb1-11e7-8dda-96caef486b3b.png)

No entanto, o HTML que roda no navegador não é o mesmo que está no arquivo **index.html**. A seguinte linha no fim do script recebeu uma alteração.

```html
<script type="text/javascript" src="/static/js/bundle.js"></script></body>
```

Ele adicionou o **bundle.js**, arquivo JS que foi gerado e possibilita que a sua aplicação funcione no navegador. Iremos nos aprofundar mais no assunto.

O **Babel** irá transformar boa parte do código em JS que irá rodar no **Node.Js**. Os imports que vimos no nosso código não irão ser usados no navegador. Na versão mais atual do JavaScrit, é possível importar módulos, funções e classes.

Mesmo que o código do **index.html** seja convertido pelo Node, que não funcionará no navegador. No código teremos que importar **logo.svg**, que não é suportado em nenhuma versão do JS.

```js
import React, { Component } from 'react';
import logo from './logo.svg';
import "./App.css";
```

Observe que importamos CSS em um arquivo JS, tudo isso seria impossível, mas nós conseguiremos que ele funcione.

Um detalhe ainda não citado, como estamos usando o **JSX**, a definição das classes que queremos no nosso HTML, precisam estar acompanhadas do **className**:

```html
<div className="App">
  <div className="App-header">
    <img src={logo} className="App-logo" alt="logo" />
    <h2>Welcome to React</h2>
  </div>
  <p className="App-intro">
    To get started, edit <code>src/App.js</code> and save to reload.
  </p>
</div>
```

Isto acontece, porque **class** se tornou palavra reservada do JavaScript. Podemos notar outros pontos que deveriam impedir o funcionamento, como os **imports** de módulos que estão na parte do navegador, mas deveriam estar na parte de Back-End. O responsável pela "mágica" é o **Webpack**.

![image](https://cloud.githubusercontent.com/assets/14116020/24083185/a6cab550-0cb1-11e7-9d35-f9f88674a4dc.png)

Ele irá converter tudo que escrevemos e não deveria rodar no navegador, como podemos ver no diagrama abaixo:

![image](https://cloud.githubusercontent.com/assets/14116020/24083193/c1d0f454-0cb1-11e7-9672-6d879334e0c3.png)

Ele irá pegar o **SVG** e o **CSS** e colocará no **bundle.js**. Você pode analisar todo o contudo gerado no arquivo, mas é um código gerado pela ferramenta. A sugestão é que você entenda que o código foi gerado pelo **Webpack**, mas compreender cada uma das linhas não é importante (a menos que você tenha o desejo de desenvolver plugins para o **Webpack** ou **Babel**).

Então, precisamos saber que apenas o **Babel** não faria o código funcionar no navegador. Uma outra opção além do **create-react-app** é a ferramenta chamada **Browserify**.

![image](https://cloud.githubusercontent.com/assets/14116020/24083197/cb875f06-0cb1-11e7-8cf0-a73e3c3e8c26.png)

Ele é usado com o mesmo objetivo que o **Webpack**. É provável que no futuro, ferramentas como estas que apresentamos não sejam mais necessárias e os navegadores conseguiram suportar as versões mais atuais do JavaScript.

Então, aproveite para visitar o site do Mozilla e pesquise sobre como importar e exportar um módulo. No nosso projeto, dentro do arquivo **React.js**, vemos que está sendo exportado o React:

```js
module.exports = React;
```

O **Webpack** irá englobar tudo isso e colocar no arquivo **bundle.js**.

# Configuração e Ambiente

Vimos como será nossa aplicação, agora montaremos o ambiente inicial para termos o "Hello World" funcionando.

Primeiramente, vamos fazer funcionar o React versão para Front-End.

O React é uma biblioteca do Facebook e podemos baixá-lo no seu Github.

![image](https://cloud.githubusercontent.com/assets/14116020/24082971/37d10158-0cad-11e7-906e-4c5d1e48795f.png)

Qual foi a motivação do Facebook para criar o React? Nós queremos manter ou alterar o estado dos componentes da nossa aplicação. Mas no Facebook, eles precisam trabalhar com diferente notificações no menu visualizado pelo usuário.

![image](https://cloud.githubusercontent.com/assets/14116020/24082975/4336f9b2-0cad-11e7-9206-71fc45e9d257.png)

Eles precisam gerenciar muita coisa na tela e o React é ótimo para isto!

Às vezes também o time precisa trabalhar com diferentes pontos de acesso do Back-End, não é necessário criar três aplicações diferentes. Você criará uma que devolve um formato de dados que pode ser lido por diferentes aplicações. Por exemplo, no nosso caso estamos retornando um JSON.

![image](https://cloud.githubusercontent.com/assets/14116020/24082980/4fc54878-0cad-11e7-890b-05c26e862a50.png)

Com este formato, podemos consumi-lo em uma aplicação Android ou iOS, por exemplo, ambas criadas com o React. Quando trabalhamos com JSON - um formato bastante conhecido - você tem a opção de trabalhar com diferentes clientes.

Em seguida, vamos começar a montar a nossa configuração. É possível baixar manualmente o React versão 15.3.1..

![image](https://cloud.githubusercontent.com/assets/14116020/24082985/5cae5336-0cad-11e7-9b82-0d411d7a3724.png)

Você tem a opção de fazer o download do **react.js** (com a core do framework) e **react-dom** (que permite manipular os elementos da página).

No entanto, no curso iremos seguir o que o Facebook nos sugeriu fazer: eles criaram um projeto que se chama **create-react-app** e que nos permite criar uma aplicação com React muito rapidamente. Com ele não precisaremos nos preocupar com as configurações do React. Às vezes você tem o interesse de trabalhar com **ECMAScript 6** ou um **transpiler**.

Para que o usuário não precisa se preocupar com isso, tudo já foi configurado. No fim do curso, temos um vídeo em que veremos como instalar o React e fazer as configurações manualmente.

Então, eu recomendo que você tenha o **create-react-app** para seguirmos.

Este é um projeto com um código JavaScript de Back-End escrito do lado do servidor, por isso, precisaremos ter instalado também o **Node.js**, versões posteriores à versão 4 LTS.

![image](https://cloud.githubusercontent.com/assets/14116020/24082988/6a9cfd3a-0cad-11e7-8ede-c5f93e517825.png)

Se já tivermos instalado, podemos descobrir qual versão estamos usando o comando **node -v**. Na minha máquina, eu estou usando a versão v4.2.3.

```sh
Alura-Azul:alberto alura$ node - v
v4.2.3
Alura-Azul:alberto alura$
```

Precisaremos do **Node** para usarmos o **create-react-app**, não iremos desenvolver efetivamente uma aplicação de back-end com JavaScript.

Com o **Node.js** instalado, faremos um teste no terminal se ele foi instalado e se o **npm - a** ferramenta de execução de script prontos - está disponível.

```sh
Alura-Azul:alberto alura$ node - v
v4.2.3
Alura-Azul:alberto alura$ npm -v
3.8.3
```

Com os dois instalados, chegou o momento de adicionarmos o **create-react-app**.

![image](https://cloud.githubusercontent.com/assets/14116020/24082994/92737730-0cad-11e7-802b-ac693fd6acfc.png)

Vemos que devemos escrever a seguinte linha no terminal:

```sh
npm install -g create-react-app
```

O **-g** gera uma instalação global na sua máquina. Mas eu segui uma outra opção, criei um pasta chamada alberto e vou usá-la como inicio dos código JavaScript. Para instalação, vou usar o seguinte comando:

```sh
Alura-Azul:alberto alura$ npm -v
3.8.3
Alura-Azul:alberto alura$ pwd
/Users/alura/Documents/alberto
Alura-Azul:alberto alura$ npm install create-react-app
```

Então, o **create-react-app** será instalado. Após a instalação, será criada a pasta **node_modules** e dentro dela, a pasta **.bin**.

![image](https://cloud.githubusercontent.com/assets/14116020/24083001/aef92e36-0cad-11e7-9b21-8a05b90a692b.png)

Depois, vamos adicionar a seguinte linha:

```sh
Alura-Azul:alberto alura$ ./node_modules/.bin/create-react-app
```

Estamos fazendo desta forma, porque não fizemos a instalação global. Se o **-g** foi usado anteriormente, você rodará apenas o **create-react-app**.

```sh
Alura-Azul:alberto alura$ create-react-app
```

Meu conselho é que você faça com o **.bin** forma, porque desta forma você terá controle do create-react-app usada e não precisará em ficar atualizando essa informação.

Agora, criaremos o cdc-admin.

```sh
Alura-Azul:alberto alura$ ./node_modules/.bin/create-react-app cdc-admin
```

Será feita a instalação de todas as depedências que o **create-react-app** fará o download. Já virá o **Babel**, **WebPack**. Agora, se precisamos usar o código de **ECMAScript 6**, que não funcionará no navegador, teremos que ter o suporte dentro do **Node.js**. Nós precisamos que o código seja transcrita para uma versão que o Node suporte - neste ponto, será útil o **Babel**, que será o responsável por fazer esta compilação. Porém, ele irá gerar um código final que terá um monte de coisas de Back-End e JavaScript. Ele então, precisará do **WebPack**. A configuração não é algo trivial. Ela tomará bastante tempo, então, ao eliminar esta parte do processo, o React facilitará bastante.

Após alguns minutos de instalação, será criado um servidor local para você subir sua aplicação JavaScript,

![image](https://cloud.githubusercontent.com/assets/14116020/24083008/d65b6598-0cad-11e7-9129-079f82218912.png)

Você também terá a opção de empacotar a aplicação para disponibilizá-la para o deploy.

Vamos entrar no cdc-admin e depois, rodaremos a aplicação.

```sh
Alura-Azul:alberto alura$ cd cdc-admin/
Alura-Azul:cdc-admin alura$ npm start

> cdc-admin@0.1.0 start /Users/alura/Documents/alberto/cdc-admin
> react-scripts start
```

Após subi-la, o nosso projeto estará criado.

![image](https://cloud.githubusercontent.com/assets/14116020/24083014/e81a8b88-0cad-11e7-8bc8-2093922e25ff.png)

**Importante**: O Facebook não criou uma ferramenta para ser customizável. Eles incluíram apenas o que acreditam ser suficiente para o desenvolvimento de uma aplicação. Então é necessário seguir alguma convenções.

Vamos abrir o cdc-admin no Sublime - você poderá utilizar outro editor de texto. Veremos que foi criada uma pasta chamada src, nela encontraremos o arquivo **index.html** com o código fonte.

![image](https://cloud.githubusercontent.com/assets/14116020/24083018/f2adafda-0cad-11e7-9d91-bc573a416cd1.png)

Este é um arquivo obrigatório. O servidor local que será configurado entende que o ponto de entrada da aplicação é o **index.html**. Não é possível modificar esta condição.

O código-fonte que chegará no navegador, terá incluído uma modificação no arquivo, ao inserir uma chamada para o arquivo JS gerada pelo webpack. Podemos ver isso na seguinte linha localizada no fim:

```html
<script type="text/javascript" src="/static/js/bundle.js">
```

Dentro do arquivo **bundle.js** encontraremos o CSS, além diversas bibliotecas JS e as classes que serão usadas. Ele também assumirá que foi criado um arquivo chamado **index.js**, em que encontraremos código de ECMAScript 6.

```js
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
import './index.css'
```

Nós veremos um pouco sobre o assunto, mas você encontrará mais sobre o assunto nos curso de JavaScript Avançado da Alura. Observe que encontraremos a informação de que o arquivo **index.css** foi importado. O responsável por disponibilizar isso é o **Webpack**.

Temos também um trecho com código do React:

```js
ReactDOM.render(
  <App />
  document.getElementById('root')
);
```

Nós veremos isso detalhadamente mais adiante. Outro ponto que iremos ver é o uso do **JSX**, um JavaScript que tem suporte a XML declarado dentro do código.

Então, esta é a estrutura que trabalharemos. O Hello World já está funcionando, entenderemos mais adiante o que foi feito e depois, iremos deixá-lo com a cara da nossa aplicação.
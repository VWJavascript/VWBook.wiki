# Criando um projeto React

Apenas deixando claro, essa é uma atividade super opcional :). Você pode simplesmente usá-la em outro momento da sua vida, caso realmente queira criar um projeto com React do zero, o que eu não recomendo. Não recomendo porque você vai gastar tempo em setup quando podia gastar desenvolvendo as funcionalidades do seu projeto.

### Instalação do Node e npm

Como já vimos na aula de configuração do ambiente, você precisa ter instalado o Node e o npm para que possamos rodar os comandos Javascript a partir do terminal.

### Duplicando o projeto atual

Para não perdermos o que foi feito, vamos pegar o nosso projeto atual e configurá-lo como se não estivéssemos utilizando o create-react-app. Para isso, o primeiro passo é justamente duplicar o projeto. Copie a pasta do projeto e cole onde você se sentir mais confortável. Minha sugestão é que você chame o projeto de cdcadmin-do-zero.

### Instalação de todas dependências necessárias

No começo do nosso treinamento, foi comentado que o create-react-app já trazia um ambiente todo configurado para que fosse possível focarmos apenas em implementar nosso código. Agora, estamos criando esse ambiente do zero, então precisamos instalar vários módulos do Node que realizam os mais diversos trabalhos para nós.

### Instalação do client do Babel

O Babel é a ferramenta capaz de nosso código escrito com características da última versão do JavaScript e transformá-lo em código Javascript da versão 5. É uma ferramenta conhecida como Transpiler, um compilador de código fonte para outro código fonte, diferente de um compilador de linguagem C, que pega o código fonte escrito em C e transforma para o binário executável.

Precisamos instalar a ferramenta de linha de comando do Babel e os plugins necessários para que ele realizar o trabalho para a gente. Abaixo segue a lista de instalações que você deve fazer e o motivo de cada uma delas.

npm install babel-cli --save-dev (client do babel para executá-lo pela linha de comando)
npm install --save-dev babel-preset-es2015 (plugin que transforma es6 para versão 5)
npm install --save-dev babel-preset-react (plugin que transforma os códigos escritos com JSX para as chamadas do React)
Instalação do cliente do Browserify
Um detalhe importante é o que o Babel gera código JavaScript que executa no servidor, só que precisamos que esse mesmo código execute no navegador. Para resolver este problema, precisamos de uma ferramenta que faça agora uma segunda transformação, agora de código Javascript de servidor para código Javascript que roda no navegador. O create-react-app usa o webpack, aqui no nosso exemplo vamos com outra, chamada Browserify. Abaixo seguem os módulos que devem ser instalados e os seus motivos.

npm install browserify --save-dev(instalação da ferramenta de linha de comando do browserify)
npm install --save-dev babelify (plugin para aplicar as transformações do babel antes de gerar o código client side)
npm install --save-dev browserify-css(plugin para interpretar os arquivos css e também permitir o import deles do código javascript)
npm install --save-dev watchify(ferramenta que permite que o browserify fique executando o tempo todo, enquanto estamos programando)
Rodando o Browserify pela linha de comando
Agora, com tudo instalado, de dentro da pasta do projeto, precisamos rodar o watchify para que ele fique observando nossas alterações. Apenas um lembrete, como instalamos tudo local ao nosso projeto, vamos rodar o comando relativo relativo a nossa pasta node_modules. Em geral, é sempre melhor fazer instalações locais, para você controlar exatamente a versão que quer para cada projeto. O comando é o que segue:

```
./node_modules/.bin/watchify src/ -o src/generated/bundle.js -t [babelify --presets [ es2015 react ] ] -t [browserify-css] --debug 
```

O comando acima junta tudo que a gente instalou :). Usamos o watchify indicando a pasta base que ele deve observar. Além disso, passamos uma sequência de plugins(transformers) do browserify que devem ser aplicados, antes da geração do arquivo bundle.js, que vai conter o código JavaScript necessário para que nossa aplicação rode no navegador. A última opção, --debug, é para que o arquivo final seja gerado com o sourcemap(https://developer.mozilla.org/en-US/docs/Tools/Debugger/How_to/Use_a_source_map).

### Alterações necessárias no projeto

#### Download e import das bibliotecas necessárias

Também serão necessárias algumas alterações no projeto em si. Agora, em vez de referenciarmos os módulos do Node dos nossos arquivos Javascript, teremos que referenciar os nossos próprios arquivos que podem ser baixados dos respectivos sites. Então, basicamente, o primeiro passo é justamente fazer o download de tudo que a gente precisa para fazer o nosso projeto rodar. Faça o download da lista de projetos que segue abaixo:

jQuery => https://code.jquery.com/jquery-3.1.0.min.js
PubSub => https://github.com/mroderick/PubSubJS/archive/v1.5.2.zip (arquivo está na pasta src)
React Router => https://unpkg.com/react-router/umd/ReactRouter.min.js
React => https://facebook.github.io/react/downloads/react-15.3.2.zip(arquivos estão na pasta build)
Para cada um dos zips que você fizer download, será necessário descompactar e copiar os arquivos JS dos respectivos projetos. Crie uma pasta chamada lib, dentro da pasta src do seu projeto duplicado, e jogue todos os arquivos javascript lá. Como resultado final, você deve ter algo parecido com o que segue:

jquery-3.1.0.min.js(renomeie para jquery.js)
pubsub.js(renomeie para pubsub-js.js)
ReactRouter.min.js(renomeie para react-router)
react.js
react-dom.js

### Alteração do arquivo index.html

Antes, em tempo de execução, o creat-react-app através do processo de build já pronto, altera nosso index.html e adicionava uma linha que apontava para o arquivo Javascript gerado com tudo necessário para rodar o código. Agora não temos mais isso, é necessário adicionarmos essa linha direto no arquivo, logo abaixo da declaração da <div id="root>". Ele deve ficar como segue:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>React App</title>
    <script src="/src/lib/react.js"></script>
    <script src="/src/lib/react-dom.js"></script>    

  </head>
  <body>
    <div id="root"></div>    
  </body>
  <script src="/src/generated/bundle.js"></script>  
</html>
```

Aqui temos algumas alterações. As relativas a importação dos arquivos Javascript, já comentamos. A parte relativa a nossa alteração, é a da importação do bundle.js. Eu adiciono a pasta src na frente porque vamos utilizar o módulo pushstate-server para subir um servidor local e servir os arquivos.

Alteração dos arquivos Javascript da aplicação
Agora precisamos dar uma passeada pela aplicação para alterar nossos imports, já que a localização dos módulos mudou. Os arquivos que necessitam de alteração são os seguintes:

index.js
App.js
Autor.js
Home.js
Livro.js

As alterações são exclusivamente nos imports relativos aos módulos que tínhamos instalados como dependência do Node. Eles são exatamente os mesmos que já fizemos os downloads. O seu trabalho é alterar esses imports para que eles façam referência aos arquivos na pasta lib. Um exemplo de como ficaria:

```js
import $ from "./lib/jquery.min";
import CustomInputText from "./componentes/CustomInputText.js"
import CustomSubmit from "./componentes/CustomSubmit.js"
import React, { Component } from './lib/react';
import PubSub from './lib/pubsub-js';
import TratadorDeErros from './TratadorDeErros'
```

### Detalhe relativo ao React Dom.

ReactDOM baixado para o navegador não se exporta como um módulo, então o import do react-dom não retorna nada. Para contornar essa problema, importamos os arquivos de maneira tradicional no index.htmle deixamos ele global mesmo.
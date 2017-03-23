# Descobrindo tudo que ficou escondido até agora

A ideia agora é que a gente tente dar uma olhada em tudo que o create-react-app escondeu para a gente. Para você não mexer no seu projeto do curso, faça o seguinte:

* Acesse o projeto no github => https://github.com/asouza/projeto-react-alura
* Aí você ir na sua máquina e realizar o clone do projeto ou você baixar direto pelo botão do github.

É importante ter outra versão do projeto, porque uma vez que ejetarmos a configuração, não poderemos voltar atrás. Uma vez que o projeto estiver baixado, entre na pasta dele e rode a seguinte sequência de comandos:

* npm install (para instalar as dependências do projeto)
* sudo npm run eject (comando pronto do create-react-app para "ejetar" a configuração escondida)

A sugestão de rodar o comando sudo serve para usuários que estejam com Linux ou Mac e tenham instalado o Node como super usuário. Caso você esteja no Windows ou não tenha instalado como root, o sudo não é necessário.

### Analisando o que foi gerado

Agora que a configuração está toda no seu projeto, podemos verificar que o projeto continua rodando. De dentro da pasta do projeto baixado, rode o comando npm start. Independente do backend estar ativo, pelo menos a cara da aplicação deveria ser apresentada no navegador.

Com tudo funcionando, vamos dar apenas uma olhada no que apareceu no nosso projeto.

#### package.json

Dê uma olhada no arquivo package.json e perceba que agora ele está consideravelmente maior. Todas as dependências que estavam escondidas, agora estão adicionadas lá como dependências de desenvolvimento. Perceba que não é pouca coisa!

#### Pasta config

Uma nova pasta foi gerada no projeto com o nome de config. Entrando nela, você vai encontrar arquivos de configuração de alguns projetos, abaixo segue a lista de alguns deles:

* Babel (que é nosso transpiler da versão mais nova do Javascript para a mais antiga)
* Eslint (configuração do verificador de boas práticas do nosso código)
* Webpack (ferramenta de build que pega nosso código javascript para servidor e transforma para Javascript que roda no navegador)

#### Pasta scripts

Nessa pasta existem dois scripts, que são utilizados para subir a nossa aplicação e para gerar o build final. Os nomes são até intuitivos, start e build. Apenas por curiosidade, dê uma olhada no código do start.jspara você ver o tanto de código que foi escrito para subir o servidor local com tudo certinho. Por exemplo, sempre que a gente sobe o servidor aparece a mensagem "Starting the development server...". Pode olhar, ela está lá no arquivo start.js.

### Sempre é bom ter noção do que está acontecendo

Lembre que sempre é bom ser curioso e tentar descobrir o que está acontecendo por baixo dos panos, mas você não precisa ficar criando tudo do zero só porque sabe como fazer. Como você viu, conseguimos desenvolver nosso projeto sem precisar encostar nos detalhes escondidos e eu sugiro que você tente sempre ir pelo caminho da automação. Caso já existe uma ferramenta que realiza o trabalho de configuração para a gente, não fique com medo de usá-la! Isso vai facilitar a sua vida, permitindo que você foque em escrever código que gera valor para o seu cliente, o que não é o caso do código de setup.
# FrontEnd
# React-Native e Expo
* O React Native é um framework em JavaScript voltado para desenvolvimento de aplicações Mobile Nativas. O principal conceito do React-Native se trata da utilização de **componentes** para a construção de interfaces baseadas em React para renderizar aplicações para Android/iOS.

* O Expo se trata de uma ferramenta para desenvolvimento mobile com React Native visando facilitar bastante o desenvolvimento da aplicação que deseja. No expo existe diversas bibliotecas prontas de forma nativa visando o aumentando a produtividade de um projeto removendo a complexidade. Você acompanha toda a construção que está sendo feita em JavaScript em aplicativos Android, iOS ou Web, o expo lhe permite isso.

# Instalando as Ferramentas
* O primeiro passo para que possamos utilizar ambas tecnologias que foram citadas acima é fazer o download do [NodeJs](https://nodejs.org/en/download/). Lembre-se de fazer o download das versões LTS para os seus devidos sistemas operacionais.

* Verifique no **terminal** do sistema se o node está funcionando corretamente. Para isso basta visualizar a versão que está instalada na sua máquina.
  > `node -v`

* Ainda no **terminal**, iremos fazer a instalação do Expo.
  > `npm install -g expo-cli`

  > Para saber se a instação foi feita corretamente digite: `expo whoami`

  > Após executar esse comando acima, vai aparecer uma mensagem que você não está _logado_. Não se preocupe, não é necessário realizar o _login_.
* [Vídeo - Tutorial parte 1](https://drive.google.com/file/d/1BWDs7QDaxgDvxfFmDq08BL3cFW0EU04U/view?usp=sharing)
* [Vídeo - Tutorial parte 2](https://drive.google.com/file/d/1UTHxeF_XntnP0k8r0g9JxV7KPeyERUxz/view?usp=sharing)

# Criando o projeto
* Agora daremos inicio a criação do nosso primeiro projeto. Crie uma pasta aonde irá ficar o seu projeto e abra ela no terminal.
  >Execute o seguinte comando: **expo init 'nome do seu projeto'**
  
  >Ex: `expo init meuApp`

  >Escolha o template do seu projeto. No nosso projeto utilizaremos o **Blank** 

  >Entre na pasta que vai ser criada com o nome do seu projeto: `cd meuApp`

  >Agora nós podemos iniciar o projeto que foi criado no **Expo**. Digite: `npm start`

* Pronto, nossa aplicação já está rodando. O expo vai abrir uma janela no seu navegador disponibilizando a integração de versões Android/iOS/Web.


# React Hooks
* Um dos principais Conceitos do react moderno é o conceito de Hooks. Hooks são funções que nos permitem fazer a ligação entre os recursos de state dentro de seu ciclo de vida apartir de componentes funcionais. O react conta com uma série de hooks internos nativos, porém também podemos criar nossos próprios hooks.

```jsx
  const [modelo,setModelo] = useState('')
  const [Ano,setAno] = useState('')
  const [defeito,setDefeito] = useState('')
  const [proprietario,setProprietario] = useState('')

```

No exemplo acima definimos 4 hooks de estado. Um hook de estado utiliza um dado e uma função que modifica aquele dado. No caso por exemplo da Modelo. Temos o dado modelo bem como a função setModelo que altera o valor do dado. No lado direito da igualdade o hook useState do react e passando para ele o 
valor inicial do estado, no caso o vazio (''). Um pouco sobre hooks > https://www.youtube.com/watch?v=G-M2JX_2Z6E

# Componentes
* Uma das características mais importantes do react é o seu sistema de componentes. Em uma página HTML, o processo de estilizar por exemplo um determinado botão e reutiliza-lo em vários locais do site, implica em copiar e colar este mesmo botão várias vezes. No react isto não ocorre, graças a capacidade de criarmos nossos próprios componentes, bem como passarmos propriedades específicas para cada "instância" desse componente. Vimos a cima 4 hooks de estado. Vamos criar um componente formulário que recebe as seguintes informações : Um Texto de placeholder , um dado que o formulario manipulará  e uma função que devidamente a modifica.

```jsx
const Formulario = ({myPlaceHolder,setData,data})=>{

  return (
  <View style = {styles.inputView}>
      <TextInput onChangeText = {data=>setData(data)} style = {styles.input} placeholderTextColor = "#ffff" placeholder = {myPlaceHolder}></TextInput>
  </View>
  )
}
```
* O componente chamado Formulário recebe as três propriedades myPlaceHolder , setData, data. O componente retorna uma View contento um textInput. onChangeText é uma propriedade de textInput que recebe uma função que será executada quando o valor contido no TextInput mudar. No exemplo utilizamos o setData para modificar o valor de data com o campo value do TextInput.

```jsx
<Formulario setData = {setModelo} myPlaceHolder = 'Modelo'/>
<Formulario setData = {setAno} data = {Ano} myPlaceHolder = 'Ano'/>
<Formulario setData = {setDefeito} data = {defeito}  myPlaceHolder = 'Defeito'/>
<Formulario data setData= {proprietario=>setProprietario(proprietario)} myPlaceHolder = 'Nome do Proprietário'/>
```
* Criado o componente, poderiamos reutiliza-lo para cada um dos campos de input da nossa aplicação, sem a necessidade de se repetir código. No exemplo, temos um componente com poucas linhas de código, mas uma aplicação pode contar com dezenas ou dezenas de componentes com tamanhos diversos. Esse processo de estruturar a interface em componentes é uma das chaves do React.
Um pouco sobre componentes >https://www.youtube.com/watch?v=Org2cV5rTbk

# Hooks de Efeito
* Um dos hooks nativos do react é o useEffect. O useEffect é uma forma moderna de aderessar situações em que se deseja executar alguma atividade em determinadas fases da renderização do aplicativo. O useEffect é utilizado dentro de um componente funcional e recebe como primeiro argumento uma função que descreve o que se deseja fazer e o segundo argumento é um array contendo variáveis que deseja criar a relação do estado. Isto é, sempre que o estado de uma das variáveis passadas para o useEffect mudar, o código passado na função useEffect será executado. No caso do segundo argumento ser vazio, significa que o código do effect deverá ser executado na montagem da tela, ou seja, sempre que a tela for atualizada o código será executado.


```jsx
useEffect(()=>{
   
   alert("Olá tenha um bom dia")    

},[])

```
O código acima apresenta um Hook de Efeito bem simples. Ele recebe como primeiro argumento uma função anônima que realiza um alert para o usuário e tem segundo argumento um array vazio, Ou seja, sempre que a tela for montada ou atualizada, o usuário veria essa mensagem no alert. Todos os hooks devem estar dentro um componente funcional.
## Oficina APP Exemplo
* Overview do que foi comentado anteriormente em uma tela bem simples que simularia uma requisição de serviço de uma oficina mecânica por exemplo.
https://www.youtube.com/watch?v=Yl7MJOLQ6a8
***
# BackEnd
## 🧾 Introdução
![Cloud Functions](https://miro.medium.com/max/3000/1*LuWPmqmcnANWdwzO4g5EtQ.png)
* O **Google Cloud Functions** é um ambiente de execução sem servidor para criar e conectar serviços em nuvem. Com o **Cloud Functions**, você escreve funções simples e com uma única finalidade anexadas a eventos emitidos pela infraestrutura em nuvem e pelos serviços. A função é acionada quando um evento em análise é disparado. O código é executado em um ambiente totalmente gerenciado. Não é necessário provisionar uma infraestrutura nem se preocupar com o gerenciamento dos servidores.
* O **Cloud Functions** pode ser programado usando os ambientes de execução JavaScript, Python 3, Go ou Java no Google Cloud Platform. É possível executar sua função em qualquer Node.js padrão (10 ou 12), Python 3 (3.7 ou 3.8), Go (1.11 ou 1.13) ou Java (11), o que facilita a portabilidade e os testes locais.
* O **Cloud Firestore** é um banco de dados flexível e escalonável para desenvolvimento focado em dispositivos móveis, Web e servidores a partir do Firebase e do Google Cloud, nisso, também oferece integração perfeita com outros produtos do Firebase e do **Google Cloud**, incluindo o **Cloud Functions**.
* No caso deste software usaremos o **Cloud Functions**(progamando com **Node.JS**), que se conectará com o **Cloud Firestore**, como nossa API, para as requisições provindas do FrontEnd.

***
## ⚙ Instalações Necessárias
### ![Visual Studio Code](https://img.shields.io/badge/-333333?style=flat&logo=visual-studio-code&logoColor=007ACC) Visual Studio Code - Ambiente de Desenvolvimento Integrado (IDE)
![Visual Studio Code](https://arquivo.devmedia.com.br/REVISTAS/net/imagens/127/3/1.png)
* O **Visual Studio Code** é um editor de texto multiplataforma disponibilizado pela Microsoft para o desenvolvimento de aplicações web/mobile, com suporte principalmente a **ASP.NET 5** e **Node.js**. Conhecer essa ferramenta é importante para os desenvolvedores que pretendem trabalhar em ambientes multiplataforma, por exemplo, seguindo a tendência de desenvolvimento web/mobile em ambiente Mac e Linux, ao mesmo tempo em que mantém o projeto compatível com Windows. Usaremos esse editor como ambiente de desenvolvimento deste software. Para mais informações sobre como instalar essa IDE clique [aqui](https://www.devmedia.com.br/introducao-ao-visual-studio-code/34418).

### ![Node.js](https://img.shields.io/badge/--333333?style=flat&logo=node.js) Node.Js
![Node.Js](https://imgur.com/79A9w6i.png)
* O **Node.Js** pode ser definido como um ambiente de execução **Javascript** server-side, com o Node.js é possível criar aplicações **Javascript** para rodar como uma aplicação standalone em uma máquina, não dependendo de um browser para a execução.
* O principal motivo de sua adoção é a sua alta capacidade de escala. Além disso, sua arquitetura, flexibilidade e baixo custo, o tornam uma boa escolha para implementação de **Microsserviços** e componentes da arquitetura **Serverless**, por isso usaremos o Node.JS no qual será essencial para a construção da API junto com o **Cloud Functions**, no qual, veremos mais a frente.
* Para a instalação do **Node.Js** no Linux, Windows ou Mac basta entrar neste [link](https://www.treinaweb.com.br/blog/instalacao-do-node-js-windows-mac-e-linux/#:~:text=js%20em%20Windows%2C%20Mac%20e,baixar%20(LTS%20e%20Current).) e seguir passo a passo o tutorial.

### ![Insomnia](https://img.shields.io/badge/--333333?style=flat&logo=insomnia) Insomnia
![Insomnia](https://raw.githubusercontent.com/Kong/insomnia/develop/screenshots/main.png)
* O Insomnia é uma das ferramentas mais fantásticas para testar as rotas da nossa API RESTful independente da linguagem.
* Será de extrema importância para testar requisições do tipo GET, POST, PUT e DELETE da api feita com o **Cloud Functions**.  
* A instalação dessa ferramenta para as Plataformas: Linux, Windows ou Mac é descrita [aqui](https://blog.cod3r.com.br/testes-de-api-rest-com-o-insomnia/).

## 💻 Mão na massa
* Depois de todas instalações feitas, agora iremos iniciar a parte de codar! 😎

### Iniciando projeto no Firebase
* Primeiramente precisamos criar um projeto no Firebase e em seguida iniciar o servidor da nossa API Rest(Cloud Functions) e o servidor do banco de dados(Cloud Firestore).
* Clique [aqui](https://drive.google.com/file/d/14elSOahTGWSKFDrM4vm2hJoVJf1oOrb-/view?usp=sharing) e veja o tutorial.

### Criando um Servidor com NodeJS.
Link do **vídeo** com um Tutorial para preparação da Cloud Functions:

[Como utilizar o Cloud Functions do Firebase](https://www.youtube.com/watch?v=7Iiy4-dSwTM)

* Crie uma pasta com o nome que quiser, ex: _aprendendo_nodejs_
* Com o botão direito do mouse escolha a opção **Abrir com o Code**

* Instalar o **Express** - que é um framework que permite gerenciar diferentes verbos do protocolo HTTP. 
  Para isto, no terminal do Vscode `Ctrl + "` execute o seguinte comando:

 `npm install express --save`

 Criado o projeto no firebase, siga o passo a passo do _**documento**_ neste link para preparar o servidor:

 [cloud_functions_preparacao](https://drive.google.com/file/d/1mVDsRU22wO5aoGECV76bhC7cpd0R48k3/view?usp=sharing)

 Será instalado todas as dependências e módulos necessários para conseguirmos utilizar o servidor do firebase.
 Para fins didáticos utilizaremos a opção de **servidor local** para não ficarmos fazendo deploy de cada rota criada, pois o processo é um pouco demorado. E é melhor implementarmos e realizar os testes no local para não haver consumo de requisições, já que é um serviço pago depois de número limite. 
 
 Na pasta **functions** localize o arquivo **_index.js_**
 E nele faremos a importação do express, como na imagem abaixo. 

![](https://imgur.com/Jel0ekt.png)

### Verbos HTTP
Basicamente nossa aplicação contém um endereço url e os verbos indicam a *ação* que está sendo requisitada pelo usuário. Elas podem ser: **_GET,POST,PUT,DELETE_**. 
* GET - quando queremos listar um único registro ou vários, depende se vai existir ou não parâmetro na url
* POST - quando queremos criar algo.
* PUT -  está relacionado a atualização de um registro. 
* DELETE - indica que queremos remover um registro. 

### Codificação
![](https://imgur.com/Acs7kOt.png)

Nessa imagem temos a parte prática da coisa, onde no nosso servidor invocamos o método GET e especificamos a rota na raiz da nossa url. Dentro da função que especifica um verbo do http, passamos uma função que será executada ao ser de fato efetivada aquela requisição. Ela possui dois parâmetros: req e res, onde ambos se relacionam respectivamente com a requisição feita pelo o usuário e a resposta que o servidor retornará. No caso nosso servidor retornará um JSON com uma mensagem informando a ação selecionada e um status code 200 informando que tudo deu certo. 
### Execução no server local

Esse exports na linha 11 serve para cadastrar nossa rota no servidor remoto. Agora para executarmos no servidor local, basta executarmos o seguinte código: 

`firebase serve --only functions`

Ao executarmos será disponibilizado um link para abrirmos como servidor local. 

![](https://imgur.com/OGF7dB3.png)


### JSON
É uma representação de dados para troca de informação entre sistemas, assim como o XML. 

### Status
É uma informação que responde algo sobre a requisição feita pelo usuário. Temos alguns exemplos:
* 200 - requisição atendida e tudo funcionou como o planejado.
* 301 - o que você está tentando acessar foi movido permanentemente.
* 400 - erro do lado do cliente ao fazer a requisição.
* 500 - erro do lado do servidor e ele não conseguiu processar a requisição.

Para mais informações, acesse:  [status_code](https://kinsta.com/pt/blog/lista-codigos-status-http/#:~:text=Isso%20significa%20que%20o%20servidor,n%C3%A3o%20vai%20devolver%20nenhum%20conte%C3%BAdo.)
### Teste no Insomnia

Nesse passo iremos simular nossa requisição GET, para isto iremos criar uma pasta denominada **TUTORIAL** e nela criamos uma request chamada _LISTAGEM GERAL_ . Veja um _**tutorial em vídeo**_ [primeiras_rotas_cloud](https://www.youtube.com/watch?v=2WWwQ3Doq2c)

![](https://imgur.com/8fqGjxP.png)

* Observe que colocamos o **verbo** e a **url**, como é um servidor local utilizamos o link disponibilizado e ele tem porta 5000. 
O passo final é só clicar em send e aguardar a resposta do nosso servidor. 


![](https://imgur.com/aEhgXpK.png)

### Outros Métodos

**GET - Filtrar**
Ao invés de buscarmos todos os itens, podemos está procurando apenas um registro específico. Logo, devemos passar algum parâmetro na nossa url e utilizar o mesmo método. Para pegar o dado passado na url, utilizamos o _req.params_ e dela tiramos o id e o colocamos na resposta do servidor para simularmos uma pesquisa. 

![](https://imgur.com/C4tJ3eE.png)

**No insomnia:**

Criamos outra request denominada Pesquisar registro e observe a seguinte diferença na rota:

`http://localhost:5000/seuimovel-2b042/us-central1/api/1`

![](https://imgur.com/nCz22Oc.png)

**PUT - Atualizar**

Assim como no GET para filtragem iremos passar um id na rota para especificar um item que queremos atualizar. 

![](https://imgur.com/ppwnbDg.png)

`http://localhost:5000/seuimovel-2b042/us-central1/api/10`

![](https://imgur.com/gbStXpa.png)

**DELETE**

Aqui também passamos um parâmetro na rota e executamos a exclusão de um registro. 

![](https://imgur.com/J5RBSIg.png)

![](https://imgur.com/ZTCb541.png)

### Post

Este verbo é responsável pela criação de algo. Nele enviaremos os dados para criar no corpo da requisição por meio de JSON. 
Mas antes disso precisamos configurar nosso servidor para poder compreender objetos em JSON. É só colocar as seguintes linhas de código a mais:

![](https://imgur.com/sV3eY6V.png)

Agora só precisamos criar uma rota com o método post para receber as informações. Na imagem abaixo eu utilizei o spread operator do Javascript, onde eu 
retiro do objeto de req.body somente os atributos com o mesmo nome dos itens entre chaves.  

![](https://imgur.com/OThhN3g.png)

No Insomnia eu criei a seguinte requisição e adicionei o corpo no formato JSON e passei o objeto: 

![](https://imgur.com/4pSIKAU.png)

Ao fazermos a requisição recebemos o objeto que foi enviado no body e mostramos como resposta:

![](https://imgur.com/VLHIYgx.png)


### Execução no Servidor remoto 

Execute o código abaixo para cadastrar suas rotas:
`firebase deploy --only functions `

Após isto, vá no seu projeto do firebase. Mais precisamente em cloud functions e você verá a execução e nele terá um link que você pode colar no insomnia e testar como fizemos anteriormente. 

![](https://imgur.com/Yp2VWaT.png)







<!--Parte João-->
### Routes, Controllers e Cloud Firestore(Database)
![Estrutra da API ](https://imgur.com/7ZxsD9V.png)

Visto todos tópicos anteriores, os principais elementos que precisaremos criar agora, são:

* As **Routes**, para encaminhar os pedidos suportados (e qualquer informação codificada em URLs de pedidos) para as funções de controller apropriadas.
* O **Controller**(para cada tabela do **Database**), no qual,  vai conter toda a lógica da rota que foi passada.
* **Cloud Firestore(Database)** que é servidor onde ficam todos os dados do software, logo precisamos criar uma conexão com o mesmo para depois usar esses dados dentro de cada **Controller** criado que necessitar de alguma informação com o **Database**.
* Clique neste [link](https://drive.google.com/file/d/1KFBQsAmOF5-tnbNE6PFBAJpdlEcddRoP/view?usp=sharing) e veja o tutorial em vídeo passo a passo desta estrutura essencial.

* Segue abaixo os arquivos utilizados no tutorial:

> functions/index.js
```javascript
const functions = require('firebase-functions')

const express = require('express')

const routes = require('./src/routes')

const app = express()

app.use(express.json())

app.use(routes)

exports.api = functions.https.onRequest(app)
```

> functions/src/routes.js
```javascript
const express = require('express')

const routes = express.Router()

const usersController = require('./controllers/usersControllers')

routes.get('/listaUsuarios',usersController.index)

module.exports = routes
```

> functions/src/database/db.js
```javascript
const admin = require('firebase-admin')

const functions = require('firebase-functions')

admin.initializeApp(functions.config().firebase)

const database = admin.firestore()

module.exports = database
```

> functions/src/controllers/userControllers.js
```javascript
const db = require('../database/db')

module.exports = {

async index(request, response){
    const docRef = db.collection('users')
    let usuarios = []

    await docRef.get()
    .then((snapshot=>{
        snapshot.forEach(doc =>{
            usuarios.push({
                name : doc.data().name,
                age : doc.data().idade

            })
        })
        response.json(usuarios)

    }))
    .catch(()=>{
        response.status(404).send()
    })
}

}

```

# Testes
### ## **Elaborados por João Lucas e Michael Lesley**
## Actions - BackEnd
* Os testes implementados sempre são executados pelas **Actions** do backend.
* Testes para cadastro de imóvel e configuração do usuário<br/>
![Testes no Actions](https://imgur.com/j7KC6nf.png)

* Testes Perfil do usuário<br/>
![Testes do Perfil](https://imgur.com/rF29936.png)


* Arquivo de teste
> functions/test/test.js
```javascript
const assert = require('assert');
const Imovel = require('../src/classes/imovel')//classe imóvel
const ConfigUsuario = require('../src/classes/ConfigUsuario')
const PerfilUsuario = require('../src/classes/PerfilUsuario')

// plano, descricaoPlano, notificacoes, raioNotificacoes
const configUsuario = new ConfigUsuario("premium","Plano de até 7 imóveis e até 7 fotos por imóvel",false,7,7,6)

const imovel1 = new Imovel(
    '05458903201', 
    'Casa com psicina e grande área de lazer', 
    8990, 
    4, 
    'Proximo ao Posto Ipiranga', 
    430, 
    ['https://resizedimgs.zapimoveis.com.br/crop/272x224/vr.images.sp/54dfc9f4a92cc0f90b4f737988369abc.jpg','https://imagens-revista.vivadecora.com.br/uploads/2020/03/arquitetura-para-casas-de-luxo-modernas-com-piscina-Foto-Pinterest.jpg'], 
    -5.1439291, 
    -42.7955821, 
    'João Lucas', 
    3, 
    'Venda', 
    500000)

const Perfil = new PerfilUsuario('2221110003','joaomota59@hotmail.com','11/02/1998','João Lucas',86999221344)



//Teste da Configuração
describe("Testes da Configuração",()=>{//dentro do decribe que serão colocados os testes

    it("Conferindo se o plano está correto", ()=>{
        assert.strictEqual(configUsuario.plano,'premium')
    })

    it("Conferindo a descrição do plano", () => {
        assert.strictEqual(configUsuario.descricaoPlano,"Plano de até 7 imóveis e até 7 fotos por imóvel")
    })

    it("Conferindo se a notificação está desativada", () => {
        assert.strictEqual(configUsuario.notificacoes,false)
    })

    it("Conferindo se a quantidade máxima de imagens está correta", () => {
        assert.strictEqual(configUsuario.quantImagens,7)
    })

    it("Conferindo se a quantidade máxima de imóveis está correta", () => {
        assert.strictEqual(configUsuario.quantImoveis,7)
    })

    it("Conferindo se a quantidade atual de imóveis está correta", () => {
        assert.strictEqual(configUsuario.quantAtualImoveis,6)
    })


})


//Testes do Imóvel
describe("Testes Imóvel",()=>{//dentro do decribe que serão colocados os testes

    it("Conferindo se o cpf passado está correto", ()=>{

        assert.strictEqual(imovel1.cpf,'05458903201')
    })

    it("Conferindo se o nome do proprietário passado está correto", ()=>{

        assert.strictEqual(imovel1.proprietario,'João Lucas')
    })

    it("Conferindo se a descrição passada está correta", ()=>{

        assert.strictEqual(imovel1.descricao,'Casa com psicina e grande área de lazer')
    })

    it("Conferindo se o valor passado está correto", ()=>{

        assert.strictEqual(imovel1.valor,500000)
    })

    it("Conferindo se a quantidade de banheiros passado está correta", ()=>{

        assert.strictEqual(imovel1.banheiros,4)
    })

    it("Conferindo se a quantidade de quartos passado está correto",()=>{
        assert.strictEqual(imovel1.quartos,3)
    })

    it("Conferindo se o tipo do imóvel está correto",()=>{
        assert.strictEqual(imovel1.tipo,'Venda')
    })

    it("Conferindo se a latitude está correta",()=>{
        assert.strictEqual(imovel1.latitude,-5.1439291)
    })

    it("Conferindo se a longitude está correta",()=>{
        assert.strictEqual(imovel1.longitude,-42.7955821)
    })

    it("Conferindo se as imagens passadas estão corretas",()=>{
        assert.strictEqual(imovel1.imagens[0],'https://resizedimgs.zapimoveis.com.br/crop/272x224/vr.images.sp/54dfc9f4a92cc0f90b4f737988369abc.jpg')
        assert.strictEqual(imovel1.imagens[1],'https://imagens-revista.vivadecora.com.br/uploads/2020/03/arquitetura-para-casas-de-luxo-modernas-com-piscina-Foto-Pinterest.jpg')
    })

    it("Conferindo se o complemento está correto",()=>{
        assert.strictEqual(imovel1.complemento,'Proximo ao Posto Ipiranga')
    })

    it("Conferindo se a dimensão está correta",()=>{
        assert.strictEqual(imovel1.dimensao,430)
    })

    it("Conferindo se o numero do imóvel está correto",()=>{
        assert.strictEqual(imovel1.numero,8990)
    })

})

describe("Testes Perfil do Usuário",()=>{//dentro do decribe que serão colocados os testes

    it("Conferindo se o Cpf está correto",()=>{
        assert.strictEqual(Perfil.cpf,'2221110003')
    })

    it("Conferindo se o E-mail passado está correto",()=>{
        assert.strictEqual(Perfil.email,'joaomota59@hotmail.com')
    })

    it("Conferindo se o nascimento passado está correto",()=>{
        assert.strictEqual(Perfil.nascimento,'11/02/1998')
    })

    it("Conferindo se o nome passado está correto",()=>{
        assert.strictEqual(Perfil.proprietario,'João Lucas')
    })

    it("Conferindo se o telefone passado está correto",()=>{
        assert.strictEqual(Perfil.telefone,86999221344)
    })

})
```





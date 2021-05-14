# Arquitetura de Software

## Visão Geral
![Visão Geral - Relação](https://imgur.com/2Nw6PEq.png)
Nessa aplicação utilizaremos a arquitetura de camadas, visto que podemos separar a complexidade do software de forma hierárquica. Com isso teremos 
3 camadas:

### Interface do Usuário
Essa parte é a que fica responsável pela interação com o usuário final, nessa camada há a exibição de informação, assim como coleta e processamento de entradas do usuário. Esta camada será uma aplicação **mobile** implementada em **React Native** com o expo.  O módulo de visualização contém dois **submódulos** : Interação e Conexão com a api Rest.

### Lógica de Negócio
É nessa camada que fica toda a parte funcional da aplicação, é onde ficam as regras de negócio. No **Seu Imóvel** utilizaremos um padrão Rest, que é um conjunto de boas práticas utilizadas nas requisições HTTP. Esse módulo é composto por três submódulos: Controlador, Modelo e Acesso de Dados. 

### Camada de Dados
Nesta última camada é onde os dados serão persistidos. Utilizaremos o banco de dados do **Firebase** - **Cloud Firestore**

[mais_informacoes](https://www.devmedia.com.br/padrao-mvc-java-magazine/21995)
***

## Detalhamento dos Módulos

### Aplicação Mobile
Se trata de um módulo da camada de visualização, onde vai ser possível o usuário e o sistema se comunicarem. Esse módulo tem os seguintes submódulos:

### Interação
Submódulo que se responsabiliza pela interação do usuário com as camadas lógicas da aplicação. É pela interface que o usuário poderá fornecer seus dados para criar um perfil, cadastrar um imóvel e onde haverá a saída de dados feita uma determinada requisição para a API.O usuário pode enviar ou receber dados diretamente da API Rest.  

### API Rest
***
É nesse submódulo que vai ser possível receber e enviar requisições para o servidos por meio de uma conexão HTTP/HTTPS. Os dados que são enviados para servidor, vem do submódulo de Interação e os dados que são recebidos, são mandados para o submódulo de Interação, fazendo com que o usuário os veja.

### Modelo
Aqui fica a lógica da aplicação, onde terá uma resposta a partir da interação do usuário. Mas antes de acessá-la tem que existir uma comunicação com o controlador. Por exemplo, se for uma filtragem de imóveis, você toca no botão "listar" que por sua vez se comunica com o controlador, e ele que se comunica com o submódulo que lista os imóveis de verdade. Logo, a camada modelo tem a lógica e acesso aos dados.

### Controle
Basicamente o controlador permite que a interface do usuário se comunique com a lógica de negócio, por exemplo no touch de um item na tela do celular e algo será retornado. É o submódulo de controle que aciona o DB Context para enviar e receber queries ao banco de dados.

### Banco de Dados
Esta aplicação utilizará o banco de dados em nuvem que é o Firebase. E ele persistirá ou lerá dados a partir das requisições da camada que tem a lógica de negócio na Api Rest. 
***

## Padrões de Projeto

### Facade
Se trata de uma classe que fornece uma interface simples para um subsistema complexo que contém diversas partes que se movem. Uma fachada pode fornecer funcionalidades limitadas em comparação com trabalhar com os subsistemas diretamente. Contudo, ela se difere em apenas incluir funcionalidades que o cliente se importa.

### Singleton
Ele permite criar objetos únicos para os quais há apenas uma instância. Este padrão oferece um ponto de acesso global, assim como uma variável global, porém sem as desvantagens das variáveis globais.

***

## Diagrama de Implantação
![Diagrama de Implantação - Explicação](https://imgur.com/X7AxU7z.png)
* Na aplicação mobile, após alguma interação do usuário(que precise de alguma conexão com API) é feita uma requisição Http/Https 
para obter dados da API Rest(Cloud Functions) que por sua vez utiliza os Controllers, que são classes que guardam toda lógica da rota
que foi solicitada, que por sua vez utiliza, também, conexão Http/Https para obter dados que estão armazenados no servidor em Cloud do Banco de dados (Cloud Firestore). Nisso, quando essas conexões Http/Https necessárias são feitas e os são dados obtidos, é feito todo o caminho inverso ao caminho que foi descrito aqui, até chegar a resposta de volta ao usuário, já com o resultado, no dispositivo mobile. 



***


## Definição Tecnológica
### React Native
Possibilita o desenvolvimento de aplicações mobile, tanto para Android, como para iOS. Uso desta Framework para a implementação do Front-End, utilizando apenas Javascript/TypeScript, no caso deste projeto, será implementado usado Javascript. 
> Motivações: Como o desenvolvimento é tanto para iOS e Android percebe-se que tem um aproveitamento do código, ou seja, é o mesmo código para ambas aplicações, isso significa uma grande economia de tempo e custo de desenvolvimento, além disso o React Native conta com o Live Reloading que permite que o desenvolvedor veja rapidamente as mudanças que está fazendo no código e como elas estão se comportando na aplicação, somando-se a isso é importante ressaltar que os aplicativos com React Native fazem uso da GPU (Unidade de Processamento de Gráficos), enquanto as plataformas nativas são mais CPU (Unidade de Processamento Central) intensivas, ou seja, são super rápidos. 
### Node.js
Software de código aberto, multiplataforma, que executa códigos JavaScript/TypeScript no Backend/servidor e Frontend/interface, no caso, deste software, será implementado no backend(API REST) com JavaScript, permitindo todos tipos de requisições HTTP para o FrontEnd.
> Motivações: O Node.js faz pouco processamento de dados e apenas passa a requisição para frente, se comunicando com serviços de backend, ademais, as base de dados NoSQL são baseadas em JSON (JavaScript Object Notation), portanto, sua comunicação com Node.js é bastante intuitiva. Com isso, não é necessário converter modelos de dados, por exemplo, pois os mesmos objetos JavaScript armazenados na base de dados podem ser enviados para o front-end sem a necessidade de nenhum tipo de tratamento ou conversão e ainda é uma boa escolha para implementação de Microsserviços e componentes da arquitetura Serverless. Inclusive, os principais fornecedores de produtos e serviços Cloud já têm suporte para desenvolvimento de soluções escaláveis utilizando o Node.js.
### Cloud Firestore
Banco de dados(em cloud) flexível e escalonável para desenvolvimento focado em dispositivos móveis, Web e servidores a partir do Firebase e do Google Cloud, utilizado como Banco de Dados principal desta aplicação.
> Motivações: Armazena dados como coleções de documentos, dados simples são fáceis de armazenar em documentos, que são muito semelhantes aos da árvore JSON, dados complexos e hierárquicos são mais fáceis de organizar em escala, utilizando subcoleções dentro dos documentos, requer menos desnormalização e desdobramento de dados, além disso irá está disponível a qualquer momento para alguma solicitação de leitura, escrita, adição ou deleção

### Cloud Functions
É uma solução de computação leve para desenvolvedores. Ele cria funções autônomas e de finalidade única que respondem a eventos do Cloud sem a necessidade de gerenciar um servidor ou um ambiente de execução. Será de extrema importância nesta aplicação para obter as requisições do Frontend para o Backend, aqui que fica todo código feito em Node.js do Backend.
> Motivações: Reduz o tempo de desenvolvimento de uma solução, já que o back-end será disponibilizado automaticamente(não é necessário um gerenciamento do servidor), possui limite de até 50 mil solicitações grátis que podem ser feitas a API por dia e, além disso, a função de nuvem vem com escalonamento automático, o que significa que a capacidade dos servidores é escalonada automaticamente de acordo com os requisitos do aplicativo, e como é um servidor em Cloud sempre estará disponível para o usuário.
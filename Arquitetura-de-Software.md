# Arquitetura de Software

## Visão Geral

Nessa aplicação utilizaremos a arquitetura de camadas, visto que podemos separar a complexidade do software de forma hierárquica. Com isso teremos 
3 camadas:

### Interface do Usuário
Essa parte é a que fica responsável pela interação com o usuário final, nessa camada há a exibição de informação, assim como coleta e processamento de entradas do usuário. Esta camada será uma aplicação **mobile** implementada em **React Native** com o expo.  

### Lógica de Negócio
É nessa camada que fica toda a parte funcional da aplicação, é onde ficam as regras de negócio. No **Seu Imóvel** utilizaremos um padrão Rest, que é um conjunto de boas práticas utilizadas nas requisições HTTP. 

### Camada de Dados
Nesta última camada é onde os dados serão persistidos. Utilizaremos o banco de dados do **Firebase** - **Cloud Firestore**

***

## Detalhamento dos Módulos

### Aplicação Mobile
Este é um módulo da camada lógica responsável por permitir a interação do usuário com o sistema para cada interação, realizar uma ou mais requisições para a camada lógica. Esse módulo possui os seguintes submódulos:

### Interação
Submódulo responsável pela interação do usuário com as camadas lógicas da aplicação. Neste, o usuário pode enviar ou receber dados diretamente da API Rest.

### API Rest
Submódulo responsável por receber e enviar requisições para o servidor através de uma conexão HTTP/HTTPS. Os dados enviados para o servidor são obtidos através do submódulo de Interação e os dados recebidos do servidor são enviados também para o submódulo de Interação, para que ele possa exibi-los ao cliente.

***

***

## Padrões de Projeto

### Facade
Se trata de uma classe que fornece uma interface simples para um subsistema complexo que contém diversas partes que se movem. Uma fachada pode fornecer funcionalidades limitadas em comparação com trabalhar com os subsistemas diretamente. Contudo, ela se difere em apenas incluir funcionalidades que o cliente se importa.

### Singleton
É um padrão de projeto criacional que permite a você garantir que uma classe tenha apenas uma instância, enquanto provê um ponto de acesso global para essa instância.

### API Rest
Submódulo responsável por receber e enviar requisições para o servidor através de uma conexão HTTP/HTTPS. Os dados enviados para o servidor são obtidos através do submódulo de Interação e os dados recebidos do servidor são enviados também para o submódulo de Interação, para que ele possa exibi-los ao cliente.

***



## Diagrama de Implantação
![Diagrama de Implantação - Explicação](https://imgur.com/X7AxU7z.png)


***


## Definição Tecnológica
### React Native
Possibilita o desenvolvimento de aplicações mobile, tanto para Android, como para iOS. Uso desta Framework para a implementação do Front-End, utilizando apenas Javascript/TypeScript, no caso deste projeto, será implementado usado Javascript.
### Node.js
Software de código aberto, multiplataforma, que executa códigos JavaScript/TypeScript no Backend/servidor e Frontend/interface, no caso, deste software, será implementado no backend(API REST) com JavaScript, permitindo todos tipos de requisições HTTP para o FrontEnd.
### Cloud Firestore
Banco de dados(em cloud) flexível e escalonável para desenvolvimento focado em dispositivos móveis, Web e servidores a partir do Firebase e do Google Cloud, utilizado como Banco de Dados principal desta aplicação.
### Cloud Functions
É uma solução de computação leve para desenvolvedores. Ele cria funções autônomas e de finalidade única que respondem a eventos do Cloud sem a necessidade de gerenciar um servidor ou um ambiente de execução. Será de extrema importância nesta aplicação para obter as requisições do Frontend para o Backend, aqui que fica todo código feito em Node.js do Backend.
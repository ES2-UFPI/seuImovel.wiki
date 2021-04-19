[[http://seuimovel.vistatemporario.com.br/wp-content/uploads/2018/02/Seu-Im%C3%B3vel-logomarca-2.png]]
# Bem-Vindo a wiki do Seu Imóvel!

## Documentos do projeto
* [Especificação dos Requisitos de Software](https://docs.google.com/document/d/1mqKlyNwd16YG5vKf3XAnkfEMasnJA3ng/edit)
* [Arquitetura de Software](https://github.com/ES2-UFPI/seuImovel/wiki/Arquitetura-de-Software)

## Visão Geral

Nessa aplicação utilizaremos a arquitetura de camadas, visto que podemos separar a complexidade do software de forma hierárquica. Com isso teremos 
3 camadas:

### Interface do Usuário
Essa parte é a que fica responsável pela interação com o usuário final, nessa camada há a exibição de informação, assim como coleta e processamento de entradas do usuário. Esta camada será uma aplicação **mobile** implementada em **React Native** com o expo.  

### Lógica de Negócio
É nessa camada que fica toda a parte funcional da aplicação, é onde ficam as regras de negócio. No **Seu Imóvel** utilizaremos um padrão Rest, que é um conjunto de boas práticas utilizadas nas requisições HTTP. 

### Camada de Dados
Nesta última camada é onde os dados serão persistidos. E utilizaremos o **Firebase**


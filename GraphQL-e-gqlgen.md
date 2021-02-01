## O que é GraphQL e gqlgen?

[GraphQL](https://graphql.org/) é uma linguagem de consulta e ambiente de execução voltado a servidores para as APIs cuja prioridade é fornecer exatamente os dados que os clientes solicitam e nada mais. 

[Gqlgen](https://github.com/99designs/gqlgen) é uma biblioteca de Go para criação de servidores GraphQL baseado na utilização de Schema para definir a API com geração automática de código.

## Fundamentos

No projeto do easyFood existem dois arquivos fundamentais para a criação do GraphQL: **schema.graphql** e **gqlgen.yml**

Ambos esses arquivos são utilizados pelo gqlgen para a geração do código do GraphQL, porém cada um possui um propósito diferente.

**schema.graphql:** o objetivo desse arquivo é especificar todas as entidades que teremos que implementar em nossa API, assim como as esperadas funções e retornos de Queries relacionadas, utilizando uma [linguagem própria do Schema](https://graphql.org/learn/schema/), de forma que o qglgen consuma este arquivo e seja capaz de gerar uma interface completa do serviço. 

**gqlgen.yml:** responsável por especificar as configurações de geração de código do próprio gqlgen. Ou seja, esse é o arquivo responsável por especificar o diretório em que o arquivo Schema se encontra, para qual diretório o código gerado do servidor deverá ser exportado, onde os modelos gerados deverão ser salvos, etc.

## Implementação

Essa seção irá descrever o fluxo de adicionar uma entidade no Schema e como realizar a geração dos códigos.

Nesse exemplo, iremos adicionar a entidade User ao Schema. 

Para começar, é preciso abrir o arquivo **schema.graphql** que se encontra na pasta **config/http/** 

O código abaixo representa a criação da entidade User, com seus respectivos campos e tipos.
```
type User {
	id: Int!
	firstName: String!
	lastName: String!
	phoneNumber: Int!
	email: String!
}
```
O uso do ponto de exclamação após a declaração dos tipos é para especificar que aquele campo é não-nulo.

Para mais informações à respeito da sintaxe do Schema, acesse esse [link](https://graphql.org/learn/schema/)

Agora que temos uma entidade criada, precisamos criar as Queries que serão responsáveis por realizar a troca de informações entre requisitantes e a API. 

No nosso caso, iremos criar uma Query que recebe o id do usuário como parâmetro e irá retornar a entidade User.

Nosso código final ficará assim:

```
type User {
	id: Int!
	firstName: String!
	lastName: String!
	phoneNumber: Int!
	email: String!
}

type Query {
	user(id: Int!): User!
}
```

O arquivo **schema.graphql**, também encontrado na mesma pasta que o **gqlgen.yml**, possui esse conteúdo:

```
schema: schema.graphql

exec:
        filename: ./../../pkg/graphql/gqlgen/generated.go


model:
        filename: ./../../pkg/graphql/models/generated.go
```

Assim, estamos especificando que o Schema se encontra no mesmo diretório, com o nome de **schema.graphql**, e o arquivo gerado do servidor GraphQL irá para **pkg/graphql/gqlgen/generated.go**, enquanto que os modelos gerados irão para **pkg/graphql/models/generated.go**. Nós podemos colocar [outros campos](https://gqlgen.com/config/) nesse arquivo também, porém, por enquanto, esses três já são o suficiente para a geração inicial de nossa API GraphQL.

Lembrando que o código gerado é apenas uma interface, a implementação do corpo das funções e das estruturas deverá ainda ser feita para que o código funcione da maneira esperada. 

Pronto! 

Agora basta realizar a geração do código, para isso iremos utilizar o Makefile na raíz do projeto com o parâmetro gqlgen através do comando: `make gqlgen`
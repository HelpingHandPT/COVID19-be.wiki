# Introdução

## CBVs e FBVs

Através desta extensão podemos criar RESTful APIs através de [Class Based Views](https://www.django-rest-framework.org/tutorial/3-class-based-views/) ou [Function Based Views](https://www.django-rest-framework.org/api-guide/views/#function-based-views).

Através de CBVs conseguimos criar com três linhas de código todas as operações CRUD de um modelo ou de uma tabela da base de dados. Se quisermos escrever lógica de negócios de uma forma mais customizável, para isso usamos FBVs.

_Nota_: além da documentação extensiva no site do DRF, existe ainda [Classy Django REST Framework](http://www.cdrf.co/) que providencia um interface navegável com métodos e atributos para todas as CBVs do DRF.

## Serializers

Uma outra funcionalidade oferecida por DRF são Serializers. Estes são simples de criar e úteis quando um pedido REST chega no protocolo HTTP (XML, JSON, CSV, ...), convertendo o conteúdo desses formatos em objetos Python que poderão ser, posteriormente, armazenados na BD (o oposto também se verifica, ou seja, também podem converter objetos Python vindos da BD em JSON, XML, ...).

## ORM

Outra funcionalidade útil é o Django Object Relational Mapping (ORM) que permite criar através de métodos operações de BD sem escrever qualquer linha de SQL.

## Web Browsable API

Para navegar pelo REST API, o DRF providencia um [Browsable API](https://www.django-rest-framework.org/topics/browsable-api/) onde poderemos realizar todas as operações HTTP (GET, POST, PUT, ...). É útil para operações CRUD, não substituíndo uma ferramenta como o Postman para certos pedidos.

## Paginação

DRF inclui suporte para estilos de [Paginação](https://www.django-rest-framework.org/api-guide/pagination/) personalizáveis. Isso permite modificar o quão grandes os conjuntos de resultados são divididos em páginas de dados individuais.

## Segurança

DRF suporta criação de Autenticação, Autorização e OAuth. Para isso basta apenas configurarmos, ou seja, não precisaremos de muito código para tal.

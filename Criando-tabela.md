## Criando Tabela

No PHPMyAdmin, **crie o banco de dados** "loja" e em seguida **crie a tabela** de produtos, com a seguinte instrução:

### **SQL:**
`create table produtos (id integer auto_increment primary key, nome varchar(255), preco decimal(10,2));`


Agora insira alguns **elementos** na tabela: 

`insert into produtos (nome, preco) values ('Carro', 20000);`

`insert into produtos (nome, preco) values ('Motocicleta', 10000);`

`insert into produtos (nome, preco) values ('Bicicleta', 300);`


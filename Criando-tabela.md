## Criando Tabela

No PHPMyAdmin, **crie o banco de dados** "loja" e em seguida **crie a tabela** de produtos, com a seguinte instrução:

### **SQL:**
`create table produtos (id integer auto_increment primary key, nome varchar(255), preco decimal(10,2));`


Agora insira alguns **elementos** na tabela: 

`insert into produtos (nome, preco) values ('Carro', 20000);`

`insert into produtos (nome, preco) values ('Motocicleta', 10000);`

`insert into produtos (nome, preco) values ('Bicicleta', 300);`


### Lógica de Inserção no banco de dados:

1. Conectar no banco
2. Escrever a query
3. Enviar para o banco
4. Verificar o resultado

Se foi inserido com sucesso, mostre na tela que foi adicionado. Se deu erro, diga que ocorreu um problema


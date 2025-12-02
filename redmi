Descrição do Projeto

Este projeto consiste na criação de um banco de dados relacional para uma loja virtual utilizando MySQL.
O objetivo é representar de forma estruturada produtos, clientes, endereços, pedidos e demais entidades envolvidas no funcionamento do e-commerce.

O projeto inclui:
	•	Modelagem conceitual e lógica
	•	Scripts DDL (criação das tabelas)
	•	Scripts DML (inserção de dados)
	•	Consultas SQL utilizando SELECT, JOIN, ORDER BY, LIMIT, etc.
	•	Comandos UPDATE e DELETE com condições
	•	Exportação do banco para repositório GitHub

⸻

🧱 Estrutura do Banco de Dados

As tabelas principais incluem:
	•	clientes
	•	enderecos
	•	categorias
	•	produtos
	•	pedidos
	•	itens_pedido
	•	estoque
	•	pagamentos

Cada tabela possui chaves primárias, estrangeiras e restrições adequadas para garantir a integridade dos dados.

/docs/der-loja-virtual.png

Script DDL (Criação das Tabelas)

Arquivo recomendado: /sql/ddl_loja_virtual.sql

Inclui:
	•	Criação do banco de dados
	•	Criação de todas as tabelas
	•	Definição de chaves primárias e estrangeiras
	•	Relacionamentos
	•	Constraints (NOT NULL, UNIQUE, DEFAULT etc.)

⸻

📥 2. Script DML (Inserção de Dados)

Arquivo recomendado: /sql/dml_inserts.sql

Inclui dados de exemplo para:
	•	Clientes
	•	Endereços
	•	Produtos
	•	Categorias
	•	Pedidos e itens

⸻

🔍 3. Consultas SQL (SELECT)

Arquivo recomendado: /sql/consultas_select.sql

Exemplos:
	•	Seleção de produtos filtrados por categoria
	•	Listagem de pedidos com JOIN
	•	Clientes ordenados por nome
	•	Retorno limitado com LIMIT

⸻

✏️ 4. Comandos UPDATE e DELETE

Arquivo recomendado: /sql/update_delete.sql

Inclui:

✔️ 3 comandos UPDATE
	•	Alterar preço de produto
	•	Atualizar endereço
	•	Trocar status do pedido

✔️ 3 comandos DELETE
	•	Remover cliente sem pedidos
	•	Deletar produtos sem estoque
	•	Excluir endereço órfão

⸻

📦 5. Exportação do Banco (Dump)

Arquivo recomendado no GitHub:
/database/loja_virtual_dump.sq

mysqldump -u root -p loja_virtual > loja_virtual_dump.sql

🔗 6. Como Importar o Banco

Execute no terminal:

mysql -u root -p < loja_virtual_dump.sql

🛠️ 7. Tecnologias Utilizadas
	•	MySQL
	•	Workbench / DBeaver
	•	Git & GitHub
	•	Modelo Entidade-Relacionamento

⸻

📁 Estrutura Recomendada do Repositório
📦 loja-virtual-banco
 ┣ 📂 docs
 ┃ ┗ 📄 der-loja-virtual.png
 ┣ 📂 sql
 ┃ ┣ 📄 ddl_loja_virtual.sql
 ┃ ┣ 📄 dml_inserts.sql
 ┃ ┣ 📄 consultas_select.sql
 ┃ ┗ 📄 update_delete.sql
 ┣ 📂 database
 ┃ ┗ 📄 loja_virtual_dump.sql
 ┣ 📄 README.md
 👨‍💻 Autor

Projeto desenvolvido por José Roberto Manoel de Siqueira Filho, como parte de estudos em banco de dados e desenvolvimento back-end.
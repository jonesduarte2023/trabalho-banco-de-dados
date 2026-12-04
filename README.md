# Projeto de Banco de Dados: Sistema de E-Commerce (TechStore)

Projeto prático desenvolvido para a disciplina de Banco de Dados. O objetivo foi modelar, implementar e validar um banco de dados relacional para um e-commerce com suporte a transações ACID e consultas analíticas.

## Integrantes do Grupo
* **Jones Paulo Duarte** — Matrícula: `20250028179` (Ciência de Dados/ITR)
* **Rodrigo Ventura da Cunha Coura** — Matrícula: `20250028230` (Ciência de Dados/ITR)

---

## Tecnologias Utilizadas
* **SGBD:** MySQL/MariaDB (phpMyAdmin)
* **Linguagem de Consulta:** SQL (DDL e DML)
* **Linguagem de Aplicação:** Python
* **Bibliotecas:** `mysql-connector-python`, `gradio`, `pandas`
* **Ambiente de Execução:** Google Colab

---

## Estrutura do Repositório
* `docs/`: Diagrama Entidade-Relacionamento (`modelo_ER.png`).
* `sql/`: Script de definição de esquema e carregamento inicial (`database_setup.sql`).
* `scripts/`: Script de autoteste estrutural e integridade referencial (`autoteste_ecommerce.py`).
* `app/`: Interface interativa Gradio com checkout ACID e consulta de pedidos (`app_vendas.ipynb`).

---

## Modelo Relacional e Regras de Negócio
O sistema atende exclusivamente clientes Pessoa Física e possui 7 tabelas normalizadas:

* **`CATEGORIA` e `MARCA`:** Domínios para catalogação de produtos.
* **`PRODUTO`:** Itens comercializáveis com controle de estoque (`CHECK (estoque >= 0)`) e preço atual em `DECIMAL(10,2)`.
* **`CLIENTE` e `ENDERECO`:** Relação 1:N com entidade fraca para múltiplos endereços de entrega (chave primária composta: `CPF` + `rótulo`).
* **`PEDIDO`:** Cabeçalho transacional de compras, entregue em um endereço do cliente (chave estrangeira composta para `ENDERECO`).
* **`ITENS_PEDIDO` (Tabela Associativa):** Resolução da cardinalidade N:M entre `PEDIDO` e `PRODUTO`, registrando quantidade e preço unitário histórico.

### Carga Inicial

| Tabela | Registros |
| :--- | :---: |
| `CATEGORIA` | 6 |
| `MARCA` | 8 |
| `PRODUTO` | 30 |
| `CLIENTE` | 9 |
| `ENDERECO` | 10 |
| `PEDIDO` | 10 |
| `ITENS_PEDIDO` | 13 |

---

## Funcionalidades da Aplicação (Gradio)
* **Verificar Estoque:** Consulta a quantidade disponível de um ou mais produtos.
* **Consultar Endereço:** Exibe os endereços de entrega cadastrados a partir do CPF.
* **Executar Compra (ACID):** Em uma única transação, insere o pedido, vincula os itens na tabela associativa e dá baixa no estoque. Em caso de falha, executa `ROLLBACK`.
* **Histórico de Compras:** Lista os pedidos de um cliente com data, itens e valor total (`JOIN` + `SUM`).
* **Relatório de Desempenho:** Quantidade vendida e receita por Categoria ou Marca (`GROUP BY`).

---

## Evidência do ROLLBACK
O notebook `app_vendas.ipynb` contém uma célula de teste que tenta comprar 6 unidades do **Galaxy Z Fold 5** (estoque disponível: 5). O banco recusa a operação pela restrição `CHECK` (erro `4025`), o `ROLLBACK` desfaz o pedido já criado e a contagem de pedidos e o estoque mantêm-se iguais antes e depois da tentativa.

## Segurança de Credenciais
O código não contém senhas, usuários, host ou nome do banco em texto plano. A conexão é feita em uma célula separada do Colab utilizando `getpass`, antes da interface. A interface Gradio não possui campos de credenciais.

---

## Como Executar o Projeto
1. Execute o script `sql/database_setup.sql` no **phpMyAdmin**, dentro de um banco de dados vazio, para criar as tabelas e popular a base.
2. Abra o notebook `app/app_vendas.ipynb` no **Google Colab** e execute as células na ordem.
3. Na célula de conexão, digite `host`, `usuário`, `senha` e `nome do banco` quando solicitado (os valores ficam ocultos e não são gravados no código).
4. Execute a célula da interface **Gradio** por último (pois ela permanece em execução) e teste as abas.
5. Execute o script `scripts/autoteste_ecommerce.py` para validar a estrutura relacional.

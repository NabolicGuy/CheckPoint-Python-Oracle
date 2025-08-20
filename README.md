📚 Checkpoint 2 — CRUD de Estudantes com Python + Oracle

Objetivo: implementar um algoritmo em Python que lê um CSV de alunos e oferece, via menu interativo, operações completas de CRUD (criar, ler, atualizar, excluir) em uma tabela Oracle, além de consulta por prefixo do nome. A entrega exigia um .py com o código e um .pdf com evidências (prints da execução, tabela criada/carregada e respostas). 

🔧 O que o programa faz

Conecta ao Oracle usando oracledb e cria um cursor para executar SQL. 

Cria a tabela T_ESTUDANTE com chave CD_ESTUDANTE gerada como IDENTITY (chave primária) e colunas NOME, IDADE, ENDERECO, CURSO. 

Carga do CSV (estudantes.csv, separador ;): lê linha a linha e insere usando bind parameters (inserts parametrizados). 

Exclui um estudante por código (DELETE … WHERE CD_ESTUDANTE = :id). 

Consulta todos os registros (SELECT * FROM T_ESTUDANTE). 

Altera dados de um estudante por código (UPDATE … WHERE CD_ESTUDANTE = :id). 

Inclui novo estudante via input interativo. 

Consulta por nome (prefixo): pede as 3 primeiras letras, usa UPPER(NOME) LIKE 'ABC%'. 

Menu em loop com opção 0 = sair, commit() após operações de escrita e tratamento de exceções. 

📎 Evidências e entrega

O PDF documenta: conexão estabelecida, criação da tabela, carga do CSV, exclusão, consultas, alteração, inclusão, busca por prefixo e o código completo usado nos testes, atendendo ao que a avaliação pedia (prints e comprovações). 

O enunciado especificava exatamente esse fluxo (criar tabela, carregar CSV, excluir/alterar/incluir/consultar e busca por 3 letras, além do menu para sair), com envio de .py + .pdf. 

Stack: Python (oracledb, csv) + Oracle DB. O código segue boas práticas de SQL parametrizado, commits explícitos e funções por operação.

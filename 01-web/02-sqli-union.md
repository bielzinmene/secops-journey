# SQL Injection: ataques UNION

`UNION SELECT` concatena o resultado de uma segunda consulta ao final da primeira. Como a página foi escrita para listar produtos, o HTML de saída acaba exibindo o que eu mandei buscar — inclusive de outras tabelas do mesmo banco.

Restrição do `UNION`: as duas consultas precisam devolver o mesmo número de colunas, e cada coluna precisa ser de tipos compatíveis entre si (ou implicitamente conversíveis).

## 1. Descobrir o número de colunas

Duas técnicas equivalentes:

- `ORDER BY N` incrementando até dar erro. O SGBD ordena pelo índice da coluna N; quando N excede o total de colunas, lança erro de "coluna inexistente". O último N sem erro é o número de colunas.
- `UNION SELECT NULL,NULL,...` adicionando `NULL` até o erro de "número de colunas incompatível" sumir. `NULL` é aceito por qualquer tipo de coluna, então serve de coringa.

## 2. Encontrar a coluna que aceita texto e é refletida na tela

Troco um `NULL` por `'abc'` por vez. Se a página renderiza o `abc`, essa coluna tem tipo texto (varchar/text) e aparece no output — é a "janela" que vou usar para exfiltrar dado.

## 3. Puxar dados de outra tabela

```sql
' UNION SELECT username, password FROM users--
```

Ordem de execução lógica do SQL: `FROM` → `WHERE` → `SELECT`, mas a ordem de escrita é `SELECT` antes de `FROM`.

## 4. Múltiplos valores numa coluna só

Quando só uma coluna de texto é refletida, concateno os campos com um separador antes de enviar:

```sql
' UNION SELECT NULL, username || '~' || password FROM users--
```

`||` é o operador de concatenação de string no padrão SQL (Postgres, Oracle); MySQL usa `CONCAT()`; SQL Server usa `+`.

## Descobrir schema sem conhecer nomes de tabela

Não é força bruta: todo SGBD relacional expõe um catálogo de metadados. No padrão ANSI é `information_schema.tables` e `information_schema.columns`; no Oracle é `all_tables`/`all_tab_columns`. Dá para ler esse catálogo com o mesmo mecanismo de UNION, listando primeiro os nomes de tabela e depois as colunas de cada uma. Fica para o próximo lab, nível Practitioner.

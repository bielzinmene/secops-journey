# SQL Injection: dados ocultos e login bypass

O site monta a consulta SQL concatenando o que eu digito dentro de uma string. As aspas em volta são só dois caracteres que o backend adiciona; elas não isolam nem sanitizam o que está no meio. Se a entrada contém uma aspa `'`, ela fecha a string antes da hora, e tudo que vem depois é interpretado como comando SQL pelo parser do banco.

Duas peças recorrentes:

- `'` sai da string e devolve o controle da sintaxe para mim.
- `--` é comentário de linha: o banco ignora o resto da query, o que serve para descartar a sobra da consulta original (ex.: um `AND` que eu não quero mais).

## Recuperar dados ocultos (WHERE)

Consulta original: `... WHERE category = 'Gifts' AND released = 1`. Payload no parâmetro `category`: `Gifts' OR 1=1--`. Resultado:

```sql
... WHERE category = 'Gifts' OR 1=1--' AND released = 1
```

`OR 1=1` é sempre verdadeiro, então a cláusula WHERE passa a aceitar qualquer linha; o `--` comenta o `AND released = 1` que filtrava produtos não lançados.

## Login bypass

Consulta original: `... WHERE username = 'X' AND password = 'Y'`.

Sabendo o usuário: `administrator'--` fecha a aspa do username e comenta inteiramente a checagem de senha, autenticando sem saber a senha real.

Sem saber o usuário: `' OR 1=1--` torna a condição sempre verdadeira para toda linha da tabela, e o SGBD normalmente retorna a primeira, que costuma ser o admin (depende da ordem física/índice da tabela).

## Defesa

Prepared statements (consultas parametrizadas). A query vai para o banco com um placeholder (`category = ?`), e o valor do usuário é enviado como dado, separado da sintaxe, numa segunda etapa do protocolo. O parser já compilou a estrutura da query antes de receber o valor, então `Gifts' OR 1=1--` é tratado inteiro como uma string literal de busca — não há mais superfície para quebrar a sintaxe.

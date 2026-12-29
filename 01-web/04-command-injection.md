# OS Command Injection

A aplicação executa um comando do sistema operacional usando dados fornecidos pelo usuário. No lab, a feature "Check stock" roda algo como `stockreport.pl <produto> <loja>` num shell. Sem filtragem de entrada, dá para anexar um segundo comando usando operadores de shell: `|`, `;` ou `&`.

## Caso prático (simple case)

Requisição: POST para `/product/stock`, corpo `productId=1&storeId=1`.

Foi aqui que usei o Burp Suite pela primeira vez: naveguei pelo browser embutido, interceptei a requisição no Proxy e mandei para o Repeater. Payload no corpo: `productId=1&storeId=1|whoami`. A resposta veio `peter-8No9oc` — o usuário do sistema operacional que roda o processo do servidor — em vez do número de estoque.

## As duas camadas do payload

- **Camada HTTP:** `&` é o separador de parâmetros no `application/x-www-form-urlencoded`. Um `&whoami` seria interpretado como um terceiro parâmetro do formulário e nunca chegaria ao `exec()`/`system()` do backend.
- **Camada shell:** quem encadeia comandos é o `|` (pipe) ou `;` (sequência). O `|` trafega pela camada HTTP como texto comum no valor do parâmetro `storeId`, e só é interpretado como operador quando o backend concatena esse valor numa chamada de shell.

Por isso o payload correto é `|whoami` concatenado ao valor de `storeId`, não `&whoami`.

## Por que o Burp foi necessário

`Check stock` é POST, com dados no corpo e não na URL — não dá para editar pela barra de endereço como nos labs de GET. Alternativas viáveis: DevTools (aba Network, editar e reenviar) ou `curl` manual. Burp é o padrão de mercado para esse tipo de manipulação.

## Defesa

Nunca passar entrada do usuário direto para uma chamada de shell (`system()`, `exec()`, `popen()`). Preferir APIs que recebem argumentos como array/lista separada, sem invocar um interpretador de shell, e validar contra allowlist quando a chamada ao shell for inevitável.

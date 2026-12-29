# GET vs POST

GET busca e lê. Os dados vão na própria URL, tipo `?category=Gifts`. Dá para copiar, favoritar, fica no histórico e nos logs.

POST envia e muda algo. Os dados vão no corpo da requisição, fora da URL. Login e formulário usam POST.

A diferença prática: GET é idempotente (repetir a mesma requisição não muda nada no servidor, só busca de novo); POST não é (repetir pode criar outro registro, cobrar de novo etc). É por isso que o HTML nunca usa GET para ações que alteram dado.

Editar um GET é só mexer na barra de endereço. Editar um POST já exige ferramenta: Burp, DevTools, curl. Por isso senha nunca vai em GET (ficaria em log) — vai em POST. POST não criptografa nada, quem faz isso é o HTTPS.

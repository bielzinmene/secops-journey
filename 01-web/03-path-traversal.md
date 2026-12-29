# Path Traversal

O servidor resolve um caminho de arquivo concatenando uma pasta base com um nome fornecido pelo cliente: `pasta_base + nome_do_arquivo`. Quando essa concatenação não é validada, o atacante injeta sequências que escapam da pasta base.

`../` sobe um nível no sistema de arquivos (diretório pai). Encadeando (`../../../`) sobe até a raiz `/`, de onde dá para descer para qualquer caminho absoluto do sistema. Como a raiz não tem pai, `../` excedentes ali não causam erro — dá para exagerar na profundidade sem quebrar o payload.

## Caso prático

Endpoint serve imagens de `/var/www/images/`. Payload no parâmetro `filename`: `../../../etc/passwd`.

Resolução: `/var/www/images/` + `../../../etc/passwd` → sobe três níveis (chega em `/`) → entra em `etc/` → lê `passwd`. Caminho final: `/etc/passwd`.

`/etc/passwd` lista as contas do sistema Linux, sem hashes de senha (esses ficam em `/etc/shadow`, com permissão restrita a root). É usado como prova de conceito porque existe em praticamente toda instalação Linux e é legível por qualquer usuário.

## Impacto

A mesma falha dá acesso a qualquer arquivo que o processo do servidor consiga ler: arquivos de configuração com credencial de banco, chave de API, código-fonte da aplicação, chave privada SSH. Esse tipo de leitura arbitrária costuma ser o primeiro passo para escalar a um comprometimento mais amplo.

## Defesa

Nunca concatenar entrada do usuário direto no caminho. Validar contra uma allowlist de nomes/extensões permitidos, remover sequências `../`, fixar a resolução numa pasta base e canonicalizar o caminho final (resolver symlinks e `..`) conferindo que ele ainda está dentro dessa pasta.

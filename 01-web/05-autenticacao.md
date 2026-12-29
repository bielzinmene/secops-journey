# Falhas de autenticação

Autenticação é o mecanismo pelo qual o sistema verifica identidade: usuário + senha, eventualmente reforçado por um segundo fator (2FA). As falhas aparecem em dois pontos distintos: vazamento de informação sobre quais contas existem, e ausência de enforcement de todas as etapas do fluxo.

Se o sistema responde de forma diferente para um username que existe e um que não existe, ele reduz drasticamente o espaço de busca de um ataque. Sem esse vazamento, descobrir usuário+senha de uma lista de N usuários e M senhas exige até N×M tentativas (ex.: 100×100 = 10.000). Com o vazamento, o ataque vira duas buscas sequenciais e independentes: até N para achar o usuário, depois até M para achar a senha — na prática, N+M (≈200).

## Enumeração de usuário via resposta diferencial

Objetivo: identificar um username válido observando a mensagem de erro do endpoint de login.

- Username inexistente → `"Invalid username"`.
- Username existente → a mensagem muda para `"Incorrect password"` — o backend já validou a existência da conta antes de checar a senha, e expõe esse resultado intermediário.

Execução: enviei o POST `/login` para o Burp Intruder, marquei o parâmetro `username` como posição de payload e rodei a wordlist de candidatos. Quase todas as respostas tinham o mesmo Content-Length; uma destoou (3354 contra 3352 nas demais) — era `application`, confirmado pela mudança para `"Incorrect password"`. O mesmo resultado seria obtido filtrando diretamente pela string da mensagem de erro, sem depender do tamanho da resposta.

## Brute force de senha

Com o username fixo em `application`, inverti o ataque: username fixo, senha como posição de payload, rodando a wordlist de senhas candidatas.

O indicador desta vez foi o status code HTTP, não o tamanho da resposta. Tentativas falhas retornavam 200 (a própria página de login renderizada de novo); a senha correta gerou um 302 (redirect para a área autenticada), com Content-Length também diferente. Ordenar a tabela de resultados pela coluna Status isolou a linha divergente.

## Intruder (Burp)

Automatiza o reenvio de uma requisição-base N vezes, substituindo uma posição marcada por cada item de uma wordlist — equivalente a scriptar o Repeater. `§valor§` delimita a posição que varia a cada request. O attack type **Sniper** varia uma posição por vez, mantendo as demais fixas (o modo certo para username-only ou password-only). Na versão Community o Intruder é rate-limited (throttled) — esperado, não é bug.

## 2FA bypass (IDOR na etapa pós-login)

2FA só é efetivo se o backend exigir e verificar todas as etapas do fluxo, nessa ordem. Neste lab o fluxo era: (1) usuário+senha → (2) código do segundo fator → (3) redirect para `/my-account?id=<user>`.

Bypass: autentiquei com as credenciais do `carlos` (etapa 1), e, na tela de código 2FA, naveguei direto para `/my-account?id=carlos` em vez de submeter o código. O backend já havia emitido uma sessão associada ao `carlos` na etapa 1 e a página `/my-account` não verificava se a etapa 2 havia sido concluída antes de servir o conteúdo.

Classificação: broken access control. O endpoint da conta não checava se o 2FA tinha sido concluído, só se havia uma sessão iniciada.

## Mitigações

- Mensagem de erro genérica e idêntica para usuário inválido e senha inválida (`"Invalid username or password"`), eliminando o oráculo de enumeração.
- Rate limiting / lockout / CAPTCHA após N tentativas falhas, por IP e por conta.
- A rota protegida precisa checar se o 2FA foi concluído antes de servir qualquer dado, independente do que a URL solicite.

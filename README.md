# Testes Caixa Cinza - Supabase e Postman

**Aluno:** Gabriel Chinaglia 251064 
**Data:** 26/11/2026

## Introdução

Nesta atividade utilizei o Supabase e o Postman Desktop para testar uma API de autenticação. Os testes são de caixa cinza porque conheço parte do funcionamento do sistema, como o endpoint, os headers e o body JSON, mas não conheço todo o código interno da autenticação.

## Objetivo da Atividade

O objetivo foi aprender a configurar uma API de autenticação e testar o login de um usuário em diferentes situações. Também busquei entender os métodos HTTP, os códigos de resposta e como documentar os testes.

Ferramentas: Supabase, Postman Desktop, GitHub e Excel.

## Configuração do Supabase

Criei um projeto no Supabase e utilizei a autenticação por e-mail e senha. No menu Authentication, na área Users, criei um usuário para realizar os testes. Obtive a URL do projeto e a chave pública da API (Publishable key) para conectar o Postman.

O objetivo dessa configuração foi ter um ambiente de autenticação para verificar quando o acesso deve ser permitido ou bloqueado.

Por segurança, os valores de credenciais e tokens não foram incluídos neste README.

### Evidências

![Projeto criado](prints/01-projeto-criado.png)

![Painel do Supabase](prints/02-painel-supabase.png)

![Autenticação por e-mail](prints/03-autenticacao-email.png)

![Usuário criado](prints/04-usuario-criado.png)

![Credenciais da API](prints/05-credenciais-api.png)

![Identificação do aluno](prints/06-identificacao-aluno.png)

## Configuração do Postman

Criei um Workspace para organizar a atividade e um Environment para guardar os dados utilizados nas requisições. O Environment foi planejado com as seguintes variáveis:

| Variável | Finalidade |
|---|---|
| `base_url` | URL do projeto Supabase |
| `api_key` | Chave pública da API |
| `email` | E-mail do usuário de teste |
| `password` | Senha do usuário de teste |

As variáveis servem para evitar repetir os dados em várias requisições. Também organizei os cinco cenários em requisições separadas no Postman.

Durante os testes tive dificuldade com as variáveis e, para resolver o problema, utilizei os valores diretamente nos campos da requisição. A versão para entrega deve usar as variáveis do Environment, sem armazenar a senha nos arquivos exportados.

### Evidências

![Workspace](prints/07-workspace-criado.png)

![Environment](prints/08-environment-criado.png)

![Variáveis](prints/09-variaveis-configuradas.png)

![Collection](prints/10-collection-criada.png)

## Configuração das Requisições

Utilizei o método **POST** para enviar os dados de login ao servidor.

Endpoint:

```text
/auth/v1/token?grant_type=password
```

URL com variável:

```text
{{base_url}}/auth/v1/token?grant_type=password
```

### Headers

| Header | Valor |
|---|---|
| apikey | XXXXX |
| Content-Type | application/json |
| Authorization | Não enviado no teste com Publishable key |

O header `apikey` permite acessar a API e o `Content-Type` informa que os dados estão em formato JSON.

Na configuração que funcionou, utilizei a Publishable key do Supabase no header `apikey` e deixei a aba Authorization como No Auth. Essa chave não é um JWT. O token de acesso do usuário é retornado depois do login. Caso seja necessário demonstrar o header Authorization exigido na atividade, a chave pública Legacy anon (JWT) permite testar a configuração `Authorization: Bearer {{api_key}}`, utilizando a chave anon também no header `apikey`. Essa configuração adicional não faz parte dos resultados registrados abaixo enquanto não for executada.

### Exemplo do Body JSON

```json
{
  "email": "usuario@email.com",
  "password": "123456"
}
```

Exemplo usando as variáveis do Environment:

```json
{
  "email": "{{email}}",
  "password": "{{password}}"
}
```

A finalidade da requisição é verificar se o e-mail e a senha informados são válidos. Se os dados estiverem corretos, o sistema permite a autenticação e retorna um token. Caso contrário, retorna uma mensagem de erro.

### Evidências

![Headers](prints/11-headers-configurados.png)

![Endpoint](prints/12-endpoint-configurado.png)

![Body JSON](prints/13-body-json.png)

## Execução dos Testes

Foram realizados cinco testes de autenticação. Mantive o mesmo endpoint e alterei os dados do Body de acordo com cada cenário.

### Tabela de cenários

| Cenário | Entrada utilizada | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|---|
| CT01 - Login válido | E-mail e senha corretos | HTTP 200 + access token | Login realizado (200 OK informado) | Sucesso |
| CT02 - Senha incorreta | E-mail correto e senha incorreta | HTTP 400, acesso negado | 400 - invalid_credentials | Sucesso |
| CT03 - Usuário inexistente | E-mail não cadastrado e senha correta | HTTP 400, acesso negado | 400 - invalid_credentials | Sucesso |
| CT04 - Campos vazios | E-mail e senha vazios | HTTP 400, erro de validação | 400 - validation_failed | Sucesso |
| CT05 - Credenciais inválidas | E-mail e senha incorretos | HTTP 400, acesso negado | 400 - invalid_credentials | Sucesso |

### CT01 - Login válido

Utilizei os dados do usuário cadastrado no Supabase. Após corrigir a configuração da requisição, consegui realizar o login.

Resultado: sucesso no login. O campo `access_token` deve ser conferido na evidência do teste, mantendo seu valor oculto.

![Login válido](prints/14-teste-login-valido.png)

### CT02 - Senha incorreta

Utilizei o e-mail cadastrado, mas informei uma senha diferente da correta. O acesso foi bloqueado.

Resposta obtida:

```json
{
    "code": 400,
    "error_code": "invalid_credentials",
    "msg": "Invalid login credentials"
}
```

![Senha incorreta](prints/15-teste-senha-incorreta.png)

### CT03 - Usuário inexistente

Utilizei o e-mail `usuarioinexistente@example.com` e a senha do usuário de teste. O sistema negou o acesso.

Resposta obtida:

```json
{
    "code": 400,
    "error_code": "invalid_credentials",
    "msg": "Invalid login credentials"
}
```

![Usuário inexistente](prints/16-teste-usuario-inexistente.png)

### CT04 - Campos vazios

Enviei o e-mail e a senha sem preencher os valores.

```json
{
  "email": "",
  "password": ""
}
```

Resposta obtida:

```json
{
    "code": 400,
    "error_code": "validation_failed",
    "msg": "missing email or phone"
}
```

![Campos vazios](prints/17-teste-campos-vazios.png)

### CT05 - Credenciais inválidas

Utilizei o e-mail `credencial.invalida@example.com` e uma senha incorreta. O acesso foi negado.

Resposta obtida:

```json
{
    "code": 400,
    "error_code": "invalid_credentials",
    "msg": "Invalid login credentials"
}
```

![Credenciais inválidas](prints/18-teste-credenciais-invalidas.png)

## Registro dos Testes

Registrei os cenários em uma planilha com o ID, a descrição, a entrada, o resultado esperado, o resultado obtido, o status e as observações.

Essa documentação ajuda a organizar os testes e facilita a comparação entre os resultados esperados e os resultados reais.

Durante a configuração encontrei dois problemas: a ausência da chave da API na requisição e um erro na formatação do JSON. Após corrigir esses problemas, os cinco cenários tiveram o comportamento esperado conforme os resultados registrados.

[Acessar planilha de testes](planilha/testes_autenticacao.xlsx)

![Planilha preenchida](prints/19-planilha-preenchida.png)

## Resultados Obtidos

| Indicador | Resultado |
|---|---|
| Testes executados | 5 |
| Testes com sucesso | 5 |
| Testes com falha | 0 |
| Taxa de sucesso | 100% |

O login válido funcionou e os quatro cenários inválidos foram bloqueados. Nos testes de senha incorreta, usuário inexistente e credenciais inválidas, o retorno foi `invalid_credentials`. No teste com campos vazios, o retorno foi `validation_failed`.

O erro 400 nos cenários inválidos era esperado. Por isso, esses testes foram classificados como sucesso.

Durante a configuração, também recebi o erro 401 com a mensagem `No API key found in request`. Depois de ajustar o header `apikey`, recebi o erro 400 `bad_json`, causado por uma aspa a mais no Body. Corrigi o JSON e consegui realizar o login.

### Arquivos do Postman

[Collection](postman/Testes_Autenticacao.postman_collection.json)

[Environment](postman/Supabase.postman_environment.json)

![Postman organizado](prints/20-postman-organizado.png)

## Conclusão

Com esta atividade aprendi a criar um ambiente de autenticação no Supabase e a utilizar o Postman para enviar requisições HTTP. Os cinco cenários executados tiveram o comportamento esperado conforme os resultados que registrei.

Minha maior dificuldade foi configurar os headers e as variáveis do Postman. Também tive um problema com a formatação do JSON, mas consegui corrigir e realizar o login.

Não identifiquei falhas na autenticação nos cinco cenários testados. Os erros encontrados inicialmente estavam relacionados à configuração da requisição.

Como melhorias, seria possível automatizar a validação das respostas no Postman, testar e-mails com formato inválido e verificar a expiração dos tokens.

Os testes de caixa cinza são importantes porque permitem testar um sistema conhecendo parte da sua estrutura, sem precisar ter acesso a todo o código. Isso ajuda a identificar problemas e a melhorar a qualidade e a segurança das APIs.


// Gabriel Chinaglia
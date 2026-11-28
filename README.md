# Introdução

Projeto originalmente desenvolvido por [Daniel Ohata](https://github.com/dr-ohata/foodexpress). A atividade proposta pelo **professor [Fabricio Lontero](https://github.com/Ernakh/foodexpressByOhata) da disciplina de UX/UI e Testes de Software da UniFacens, com base no [repositório utilizado na tarefa](https://github.com/Ernakh/foodexpressByOhata).

A atividade faz uso do Supabase para realizar a autenticação por e-mail e senha, do Postman Desktop para executar requisições HTTP e do GitHub para armazenar a documentação. Também foram incluídos testes de interface utilizando o Selenium IDE.

Ao todo, foram executados quatro testes HTTP no Postman, sendo dois bem-sucedidos e dois com falhas intencionais. Além disso, foram elaborados cinco cenários de teste de interface no Selenium IDE.

# Objetivo

Realizar testes de caixa cinza em uma API de autenticação, considerando o conhecimento de parte de sua estrutura, como endpoints, headers, corpo das requisições em JSON e respostas HTTP.

A atividade tem como finalidade configurar o Supabase, cadastrar usuários para os testes, preparar e executar requisições no Postman, conferir os códigos de status HTTP e os retornos em JSON, verificar a geração dos tokens de autenticação e documentar os resultados alcançados.

# Configuração para o Supabase

Foi desenvolvido um projeto denominado FoodExpress no Supabase. Na plataforma, é possível visualizar o projeto criado e confirmar que o provedor de autenticação por e-mail está ativado. Além disso, foram cadastradas contas de usuários que serão utilizadas durante os testes.

Essa configuração possibilita avaliar o comportamento da API diante de diferentes situações, verificando se dados de acesso corretos permitem iniciar uma sessão e se credenciais incorretas são rejeitadas. Para estabelecer a comunicação entre o Postman e o serviço de autenticação, são utilizadas a URL do projeto e a chave da API.

As capturas de tela mostram as principais etapas da configuração, incluindo a criação do projeto, o painel de gerenciamento, as opções de autenticação por e-mail, os usuários cadastrados e os dados necessários para a conexão com a API.

## Evidências

![Projeto criado](prints/supabase/01-projeto_criado.png)

Criação do projeto: mostra o FoodExpress na relação de projetos do Supabase, evidenciando que o ambiente foi configurado corretamente e identificando a organização à qual ele está vinculado.

![Painel do Supabase](prints/supabase/02-painel_supabase.png)

Painel de gerenciamento do Supabase: apresenta a tela inicial do projeto FoodExpress, com uma visão geral do ambiente configurado e dos recursos disponíveis para a realização dos testes de autenticação.

![Autenticação por e-mail habilitada](prints/supabase/03-autenticacao_por_email_habilitada.png)

Configuração da autenticação: exibe as opções de autenticação do projeto e confirma que o provedor Email está ativado, permitindo o acesso por meio de e-mail e senha.

![Usuários criados](prints/supabase/04-usuarios_criados.png)

Cadastro de usuários para teste: apresenta as contas registradas na seção Authentication → Users, que servem de base para executar e validar os diferentes cenários de autenticação.

![URL e credenciais da API](prints/supabase/05-credenciais_api_e_url.png)

Dados de conexão com a API: exibe a área de configuração do projeto, na qual estão disponíveis a URL e a chave de acesso necessárias para estabelecer a comunicação entre o Postman e a API do Supabase.

# Configuração do Postman

As evidências apresentam o workspace de Rafaela Marins, a coleção criada com a requisição de autenticação e o ambiente FoodExpress. Nele, ficam armazenadas as variáveis utilizadas em diferentes requisições, facilitando a reutilização das informações e a configuração dos testes no Postman.

| Variável | Finalidade |
|---|---|
| `base_url` | URL do projeto Supabase |
| `api_key` | Chave de acesso à API |
| `email` | E-mail do usuário de teste |
| `senha` | Senha do usuário; nome utilizado no ambiente registrado |
| `access_token` | Token de acesso associado ao login |

A variável `senha`, configurada no Environment, é aproveitada para preencher automaticamente o campo `password` no corpo JSON da requisição.

Por meio do Postman, são enviadas as solicitações à API, permitindo analisar os códigos de status HTTP, o conteúdo das respostas em JSON e os resultados das verificações realizadas.

## Evidências

![Workspace criado](prints/postman/01-workspace_criado.png)

Configuração do workspace: apresenta o espaço de trabalho de Rafaela Marins no Postman, juntamente com o ambiente FoodExpress, demonstrando a organização do local utilizado para desenvolver e executar os testes.

![Organização da coleção e do Environment](prints/postman/02-estrutura_colecao_e_enviroment.png)

Estrutura do Postman: exibe a coleção de testes, a requisição HTTP configurada e o Environment FoodExpress no painel lateral, mostrando como os elementos da atividade foram organizados na plataforma.

![Environment e variáveis configuradas](prints/postman/03-environment_e_variaveis.png)

Environment e variáveis: apresenta `base_url`, `api_key`, `email`, `senha` e `access_token`, utilizadas para centralizar os dados das requisições de autenticação.

# Configuração das Requisições

A autenticação utiliza o método `POST` no endpoint:

```text
{{base_url}}/auth/v1/token?grant_type=password
```

O objetivo é enviar e-mail e senha ao Supabase e obter uma sessão quando as credenciais forem aceitas.

## Headers

| Header | Valor utilizado no registro |
|---|---|
| `apikey` | `{{api_key}}` |
| `Content-Type` | `application/json` |

O cabeçalho `apikey` contém a chave de acesso à API, enquanto o `Content-Type` especifica que os dados enviados no corpo da requisição estão no formato JSON.
## Body JSON

O corpo registrado utiliza as variáveis do Environment:

```json
{
  "email": "{{email}}",
  "password": "{{senha}}"
}
```

O Postman troca `{{email}}` e `{{senha}}` pelos valores configurados no Environment antes do envio.

## Evidências

![Método POST e endpoint configurado](prints/postman/04-metodo_post_e_endpoint.png)

Configuração do endpoint: apresenta a requisição utilizando o método `POST` e a URL `{{base_url}}/auth/v1/token?grant_type=password`, responsável por enviar as credenciais do usuário e solicitar a autenticação por e-mail e senha.

![Headers da requisição](prints/postman/05-headers_da_requisicao.png)

Configuração do header: exibe o campo `apikey`, preenchido com a variável `{{api_key}}`, e o `Content-Type` definido como `application/json`, indicando a chave utilizada para acessar a API e o formato dos dados transmitidos na requisição.

![Body JSON com e-mail e senha](prints/postman/06-body_json.png)

Body JSON: mostra os campos `email` e `password`, preenchidos com as variáveis `{{email}}` e `{{senha}}` do Environment.

# Execução dos Testes

No Postman, foram executados quatro testes de requisições HTTP, sendo dois com respostas bem-sucedidas (status 200) e outros dois com falhas provocadas intencionalmente. As capturas de tela apresentam os retornos em JSON, os códigos de status HTTP, a geração do `access_token` e os resultados das validações realizadas.

Já no Selenium IDE, foram desenvolvidos cinco cenários de teste voltados à interface de login, com o objetivo de verificar seu funcionamento em diferentes situações:

| Cenário | Entrada utilizada | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|---|
| Login válido — Requisição 1 | E-mail correto e senha correta | Login realizado com sucesso | Alerta `Login realizado com sucesso!` validado | Sucesso |
| Senha incorreta — Requisição 2 | E-mail correto e senha incorreta | Mensagem de erro de autenticação | Alerta `Erro no login: Invalid login credentials` validado | Sucesso |
| E-mail incorreto — Requisição 3 | E-mail incorreto e senha correta | Acesso negado com mensagem de erro | Alerta `Erro no login: Invalid login credentials` validado | Sucesso |
| Credenciais inválidas — Requisição 4 | E-mail incorreto e senha incorreta | Mensagem de erro de autenticação | Alerta `Erro no login: Invalid login credentials` validado | Sucesso |
| Campos vazios — Requisição 5 | E-mail e senha vazios | Verificar o envio do formulário sem credenciais | Execução com campos vazios e clique no botão de login concluída | Sucesso na execução |

As entradas registradas na planilha são `user.email@gmail.com`, `wrong.email@gmail.com`, `user.password` e `wrong.password`. Na Requisição 5, ambos os campos foram deixados vazios.

## Evidências do Postman

![Login válido com status HTTP 200](prints/postman/07-verificacao_status.png)

Verificação do status HTTP: evidencia o código 200 OK retornado após uma tentativa de login com credenciais válidas, confirmando que a autenticação foi realizada com sucesso.

![Access token retornado](prints/postman/08-access_token.png)

Access token: evidencia o campo `access_token` presente na resposta em JSON, demonstrando a geração do token após a validação bem-sucedida das credenciais do usuário.

![Resposta JSON do login válido](prints/postman/09-dados_resposta_json_do_login.png)

Dados da resposta JSON: exibe as informações recebidas após uma tentativa de login bem-sucedida, contendo os dados do usuário e da sessão de autenticação, acompanhados do código `200 OK`. 

![Validações de status 200 e access token](prints/postman/10-validacoes_de_status_aprovado.png)

Validações aprovadas: mostra os dois testes que verificam o status 200 e a presença de `access_token`, ambos com resultado aprovado no Postman.

![Falhas nas validações de erro com resposta 200](prints/postman/11-falhas_nas_validacoes_de_erro.png)

Falhas propositais: apresenta duas asserções reprovadas durante a execução dos testes, pois esperavam receber o status 400 e uma mensagem de erro, mas a resposta obtida foi 200 OK.

Esses resultados foram provocados de forma proposital para demonstrar como o Postman sinaliza falhas quando os valores recebidos pela requisição não correspondem às condições definidas nas validações.

## Evidências complementares do Selenium

![Login válido na interface](prints/selenium/01-login_valido.png)

Requisição 1 — login válido: utiliza credenciais corretas para acessar o sistema e verifica se a mensagem `Login realizado com sucesso!` é exibida na interface. O registro da execução confirma que o cenário foi concluído com êxito.

![Senha incorreta na interface](prints/selenium/02-senha_incorreta.png)

Requisição 2 — senha incorreta: Utiliza um endereço de e-mail válido acompanhado de uma senha incorreta para realizar a tentativa de acesso. Em seguida, verifica se a interface apresenta o alerta `Erro no login: Invalid login credentials`, confirmando o tratamento de uma tentativa de autenticação malsucedida.

![E-mail incorreto na interface](prints/selenium/03-email_incorreto.png)

Requisição 3 — e-mail incorreto: Utiliza um endereço de e-mail inválido junto a uma senha de teste para tentar realizar o login. O teste verifica se a mensagem `Erro no login: Invalid login credentials` é exibida na tela, demonstrando que o sistema rejeita os dados de acesso informados.

![Credenciais inválidas na interface](prints/selenium/04-credenciais_invalidas.png)

Requisição 4 — credenciais inválidas: realiza uma tentativa de login utilizando um e-mail e uma senha inválidos, verificando se o sistema exibe a mensagem `Erro no login: Invalid login credentials`. O registro de execução indica que o teste foi concluído com sucesso, pois o comportamento apresentado corresponde ao resultado esperado.

![Execução com campos vazios](prints/selenium/05-campos_vazios.png)

Requisição 5 — campos vazios: registra a abertura da tela de login e o clique no botão sem preencher e-mail e senha, documentando a execução do cenário de entrada vazia.

# Registro dos Testes

Os cinco cenários foram registrados na [planilha de testes](planilha/Planilha%20POSTMAN%20%26%20Selenium.xlsx). Cada coluna representa uma requisição, com ID, cenário, entrada de e-mail, entrada de senha, resultado esperado, resultado obtido, status e observações.

![Planilha preenchida com os cinco testes](prints/planilha/01-planilha-preenchida-registro-dos-cinco-testes.png)

Registro dos testes: apresenta a planilha preenchida com os cinco cenários, seus IDs, entradas, resultados esperados e obtidos, status e observações, conforme a etapa de documentação dos testes.

Como exemplo, o registro de senha incorreta utiliza e-mail correto e senha incorreta; o print do Selenium mostra uma asserção do alerta `Invalid login credentials` aprovada.

A planilha marca os cinco registros como `Sucesso` e utiliza mensagens como `Requisição 1 completed successfully` nos resultados, correspondentes à conclusão das execuções no Selenium.

A documentação permite consultar as entradas utilizadas, comparar os resultados esperados e obtidos e relacionar cada cenário ao seu print de execução.

# Resultados

O ambiente de autenticação foi configurado no Supabase, com acesso por e-mail e senha e cadastro de usuários destinados à realização dos testes. No Postman, foram preparados o workspace, o Environment e a requisição responsável por realizar o login.

Na tentativa de autenticação com dados válidos, a API retornou o status 200 OK, acompanhado das informações da sessão em JSON e do access_token. Ao todo, foram realizados quatro testes HTTP, sendo dois com respostas de sucesso e dois com falhas intencionais, permitindo analisar tanto as validações aprovadas quanto aquelas que apresentaram resultados diferentes do esperado.

No Selenium IDE, foram executados cinco cenários de teste na interface de login. A Requisição 1 verificou a exibição do alerta de autenticação bem-sucedida. As Requisições 2, 3 e 4 avaliaram o tratamento de credenciais inválidas, enquanto a Requisição 5 verificou o comportamento do sistema quando os campos de e-mail e senha são deixados vazios.

Por fim, todas as cinco execuções do Selenium foram documentadas em uma planilha, acompanhadas de suas respectivas capturas de tela, permitindo consultar os resultados e as evidências de cada cenário.

# Conclusão

A realização da atividade possibilitou analisar o funcionamento da autenticação do FoodExpress por meio de requisições HTTP no Postman e testes da interface utilizando o Selenium IDE.

Durante os testes, foi possível confirmar que o Supabase retorna os dados da sessão e o token de acesso quando o login é realizado com credenciais válidas. Já nos cenários executados no Selenium com informações incorretas, a aplicação apresentou a mensagem de erro esperada. As falhas intencionais configuradas no Postman também ajudaram a compreender como as validações identificam situações em que a resposta recebida não corresponde ao resultado definido como esperado.

Além disso, a organização dos resultados em planilha e das capturas de tela permitiu documentar as configurações, os dados utilizados e as execuções de cada ferramenta.

Dessa forma, os testes de caixa cinza contribuíram para relacionar o conhecimento sobre os endpoints, os headers e a estrutura do corpo JSON ao comportamento da autenticação, facilitando a compreensão das respostas da API e a identificação de possíveis inconsistências.


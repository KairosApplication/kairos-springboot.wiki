# Kairos API

API REST em Java 21 e Spring Boot 4, com PostgreSQL e Maven Wrapper. Esta página descreve a branch `main`; funcionalidades de PRs abertas ainda não estão disponíveis nela. Consulte também o [README](https://github.com/KairosApplication/kairos-springboot/blob/main/README.md).

## Navegação

- [Execução local](#execução-local)
- [Arquitetura e endpoints](#arquitetura-e-endpoints)
- [Segurança](#segurança)
- [Testes e CI](#testes-e-ci)
- [Contribuição](#contribuição)

## Execução local

Instale JDK 21 e configure um PostgreSQL local ou hospedado. O Maven Wrapper já vem no repositório; Docker só é necessário para a suíte de integração com PostgreSQL. Copie `.env.example` para `.env` na raiz e preencha os dados do seu ambiente:

```dotenv
API_PORT=8080
DB_URL=jdbc:postgresql://HOST:PORTA/BANCO
DB_USERNAME=USUARIO
DB_PASSWORD=SENHA
JPA_DDL_AUTO=update
```

Não versione credenciais. O Spring importa `.env` como propriedades; variáveis do processo têm prioridade. Use `?sslmode=require` na URL quando o provedor exigir SSL. `JPA_DDL_AUTO=update` é apenas o padrão de desenvolvimento.

Windows:

```powershell
./mvnw.cmd spring-boot:run
```

Linux/macOS:

```bash
bash ./mvnw spring-boot:run
```

A API usa a porta 8080 por padrão. Verifique `GET http://localhost:8080/health`. O Swagger UI fica em [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html) e o OpenAPI em `/v3/api-docs`. Se a conexão falhar, confira o diretório de execução, as variáveis, host, porta, rede e SSL.

## Arquitetura e endpoints

O código está em `src/main/java/com/kairos/kairosapipostgres`. Os pacotes `controller`, `service`, `repository`, `model`, `dto`, `mapper`, `exception`, `config` e `utils` separam rotas, regras de negócio, persistência, contratos, conversões, erros, configuração e validações.

Na `main`, os recursos `users`, `employees`, `customers`, `categories`, `sectors` e `products` ficam sob `/api/v1`. Todos oferecem `POST /registration`, `GET /list`, `GET /find/{id}` e `DELETE /delete/{id}`. Usuários, funcionários, categorias, setores e produtos também oferecem `PATCH /update/{id}`; clientes ainda não têm atualização.

Produtos também oferecem `GET /list/{brand}`, `GET /find/name?name=...` e `GET /find/price?maxPrice=...`. Setores oferecem buscas por nome e tipo. Consulte o Swagger para schemas e campos obrigatórios. Erros tratados usam `ApiErrorResponse`; validação inválida retorna 400, entidade inexistente 404 e conflitos 409 conforme o handler.

## Segurança

A API usa autenticação por sessão HTTP com `CustomUserDetailsService` e cookie `JSESSIONID`. HTTP Basic está desabilitado; não há JWT neste fluxo. O login de formulário usa `email` e `password` e retorna 204 no sucesso ou 401 na falha:

1. `GET /api/v1/auth/login` obtém o token CSRF.
2. `POST /api/v1/auth/login` envia `application/x-www-form-urlencoded` e o header CSRF.
3. `GET /api/v1/auth/me` consulta e-mail e roles da sessão.
4. `POST /api/v1/auth/logout` encerra a sessão e exige CSRF.

O frontend deve enviar `credentials: "include"`. Os endpoints públicos são login, `POST /api/v1/users/registration`, `/health` e Swagger/OpenAPI. Mesmo o cadastro público exige CSRF por ser POST. As permissões atuais são:

| Rotas | Acesso |
| --- | --- |
| `GET /api/v1/products/**` | Role `CUSTOMER` |
| `/api/v1/employees/**` | Role `MANAGER` |
| `/api/v1/users/**`, `/api/v1/customers/**`, `/api/v1/categories/**`, `/api/v1/sectors/**` | Sessão autenticada |

Métodos de escrita em produtos e demais rotas não liberadas explicitamente são negados. Requisições que alteram estado exigem CSRF. O CORS atual permite `http://localhost:5173` com credenciais e o header `X-CSRF-TOKEN`; para produção, a origem em `CorsConfig` precisa ser alterada ou configurabilizada. Consulte o [guia de autenticação](https://github.com/KairosApplication/kairos-springboot/blob/main/docs/authentication.md) para exemplos de frontend e limitações.

Não exponha senhas, hashes, CPF ou credenciais em logs. Em produção, restrinja os detalhes do health check, desative SQL em logs e configure HTTPS/cookies de sessão adequadamente.

## Testes e CI

A suíte padrão usa H2 em memória, sem `.env` ou Aiven:

```powershell
./mvnw.cmd -B -ntp clean verify
```

No Linux/macOS, use `bash ./mvnw -B -ntp clean verify`. O `verify` executa testes, Checkstyle, SpotBugs e JaCoCo, com mínimo de 90% de cobertura de linhas. O relatório HTML fica em `target/site/jacoco/index.html`.

Para executar a suíte com PostgreSQL 17 descartável via Testcontainers, inicie o Docker e rode:

```powershell
./mvnw.cmd -B -ntp -Ppostgres-tests clean verify
```

Os workflows versionados em `.github/workflows/` incluem:

| Workflow | Verificação |
| --- | --- |
| CI | Build/testes com H2 e integração com PostgreSQL, além da cobertura |
| CodeQL | Análise estática do código Java |
| Dependency check | Auditoria OWASP das dependências Maven de produção; CVSS ≥ 7 falha |
| Secret scan | Gitleaks no histórico em PRs e pushes na `main` |

`Dependency check` roda em PRs que alteram o build Maven, em pushes na `main`, semanalmente e manualmente; não é o antigo `Dependency review`. O [Dependabot](https://github.com/KairosApplication/kairos-springboot/blob/main/.github/dependabot.yml) propõe atualizações semanais de GitHub Actions, não atualizações periódicas de dependências Maven. Relatórios ficam disponíveis como artefatos por 14 dias. Consulte o [README](https://github.com/KairosApplication/kairos-springboot/blob/main/README.md#testes-e-integração-contínua) para comandos e detalhes dos checks.

## Contribuição

Crie uma branch, implemente e teste a mudança, abra uma PR para `main` e descreva problema, solução e validação. Resolva os comentários antes de solicitar aprovação. Ao configurar o ruleset da `main`, os checks contínuos relevantes são `Analyze Java`, `Build and test`, `PostgreSQL integration tests` e `Secret scan`. Não torne `Dependency vulnerability check` obrigatório para toda PR, pois ele só executa quando o build é alterado. Confirme as regras de aprovação diretamente nas [configurações do repositório](https://github.com/KairosApplication/kairos-springboot/settings/rules).

A wiki tem histórico separado do código. Para atualizá-la, use `Edit` nesta página e descreva a mudança.

<!-- docs-bot:start -->
## Documentação sincronizada

Origem: `KairosApplication/kairos-springboot` — branch `main`. Apenas conteúdo já integrado.

- [Kairos API PostgreSQL](Bot-README)
- [Perfil da própria conta](Bot-Doc-646f63732f6163636f756e742d70726f66696c652e6d64)
- [Referência de rotas](Bot-Doc-646f63732f6170692d656e64706f696e74732e6d64)
- [Autenticação JWT, Redis e renovação automática](Bot-Doc-646f63732f61757468656e7469636174696f6e2e6d64)
- [Entrega: relato de avaria do cliente](Bot-Doc-646f63732f637573746f6d65722d64616d6167652d7265706f7274732e6d64)
- [Revisao do fluxo de avarias - 2026-11-05](Bot-Doc-646f63732f637573746f6d65722d64616d6167652d7265766965772e6d64)
- [DAU de atividade autenticada](Bot-Doc-646f63732f6461752e6d64)
- [Dependabot](Bot-Doc-646f63732f646570656e6461626f742e6d64)
- [Ambiente local de desenvolvimento e testes](Bot-Doc-646f63732f646576656c6f706d656e742d656e7669726f6e6d656e742e6d64)
- [Gravação de produtos por empresa](Bot-Doc-646f63732f70726f647563742d636f6d70616e792d7772697465732e6d64)
- [Histórico semanal com a API Redis do kairos-data](Bot-Doc-646f63732f726573746f636b696e672d72656469732d6170692e6d64)
- [Segurança, Redis e PostgreSQL](Bot-Doc-646f63732f73656375726974792d72656469732e6d64)
- [Consulta do mapa por empresa](Bot-Doc-646f63732f73746f72652d6d61702e6d64)
- [Swagger e autenticação](Bot-Doc-646f63732f737761676765722e6d64)
<!-- docs-bot:end -->

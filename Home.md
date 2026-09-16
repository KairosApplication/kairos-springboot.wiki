# Kairos API

API REST em Java 21 e Spring Boot 4, com PostgreSQL e Maven Wrapper.

## Navegação

- [Execução local](#execução-local)
- [Arquitetura e endpoints](#arquitetura-e-endpoints)
- [Segurança](#segurança)
- [Testes e CI](#testes-e-ci)
- [Contribuição](#contribuição)

## Execução local

Instale JDK 21 e Git. O projeto fornece Maven Wrapper; não exige Maven instalado separadamente. Configure um PostgreSQL de desenvolvimento e crie `.env` na raiz:

```dotenv
API_PORT=8080
DB_URL=jdbc:postgresql://HOST:PORTA/defaultdb?sslmode=require
DB_USERNAME=USUARIO
DB_PASSWORD=SENHA
JPA_DDL_AUTO=update
```

Não versione credenciais. O Spring importa `.env` como propriedades; variáveis do processo têm prioridade.

Windows:

```powershell
./mvnw.cmd spring-boot:run
```

Linux/macOS:

```bash
bash ./mvnw spring-boot:run
```

A aplicação usa a porta 8080 por padrão. Verifique `GET http://localhost:8080/health`. A documentação interativa fica em `http://localhost:8080/swagger-ui/index.html` e o OpenAPI em `/v3/api-docs`.

Se a conexão falhar, confira diretório de execução, variáveis, host, porta, rede e SSL. A URL precisa começar com `jdbc:postgresql://`. O `ddl-auto=update` é o padrão atual de desenvolvimento; mudanças de schema em produção precisam de planejamento.

## Arquitetura e endpoints

Código em `src/main/java/com/kairos/kairosapipostgres`.

| Pacote | Responsabilidade |
| --- | --- |
| controller | Rotas HTTP e validação de entrada |
| service | Regras de negócio |
| repository | Persistência com Spring Data JPA |
| model | Entidades e enums |
| dto/request e dto/response | Contratos de entrada e saída |
| mapper | Conversão entre DTOs e entidades |
| exception | Tratamento centralizado de erros |
| config | Spring Security e CORS |
| utils | Validação e formatação de CPF |

Na main, os recursos são `users`, `employees`, `customers`, `categories` e `products`, sob `/api/v1`. Cada recurso possui:

| Método | Sufixo da rota |
| --- | --- |
| POST | /registration |
| GET | /list |
| GET | /find/{id} |
| DELETE | /delete/{id} |

Users, employees, categories e products também possuem `PATCH /update/{id}`. Customers ainda não possui atualização. Products oferece `GET /list/{brand}`, `/find/name?name=...` e `/find/price?maxPrice=...`. Consulte o Swagger para schemas e campos obrigatórios. Setores estão em PR separada e devem ser documentados após entrar na main.

Erros tratados usam `ApiErrorResponse`: `status`, `error`, `message` e `validationErrors`. Validação inválida retorna 400; entidade inexistente, 404; conflitos, 409, conforme os handlers implementados.

## Segurança

A configuração atual usa HTTP Basic e sessão stateless. Saúde, cadastro de usuários e documentação Swagger/OpenAPI são públicos; os demais endpoints exigem autenticação. Ainda não há login JWT nem um `UserDetailsService` que autentique usuários cadastrados no banco: cadastrar um usuário não o habilita automaticamente no HTTP Basic.

CORS permite o frontend em `http://localhost:5173`, métodos GET, POST, PUT, PATCH, DELETE e OPTIONS e cabeçalhos Authorization e Content-Type nas rotas configuradas.

Não exponha senhas, hashes, CPF ou credenciais em logs. Para produção, configure `MANAGEMENT_ENDPOINT_HEALTH_SHOW_DETAILS=never` e `SPRING_JPA_SHOW_SQL=false`.

## Testes e CI

Windows:

```powershell
./mvnw.cmd --batch-mode --no-transfer-progress clean verify
```

Linux/macOS:

```bash
bash ./mvnw --batch-mode --no-transfer-progress clean verify
```

Os testes usam `src/test/resources/application.yaml`, H2 em memória no modo PostgreSQL e schema recriado. Não precisam de `.env` ou Aiven. H2 não garante todos os comportamentos específicos do PostgreSQL.

Há testes de services, mappers, utilitários e controllers. Classes `*IntegrationTest` também são executadas pelo Surefire, pois terminam em `Test`.

Workflows em implantação pela branch `chore/repository-governance`:

| Check | Quando executa | O que verifica |
| --- | --- | --- |
| Build and test | PR para main, push na main e execução manual | Compilação, testes e empacotamento em Java 21 |
| Dependency review | PR para main | Dependências adicionadas/alteradas com vulnerabilidade high ou critical |

Relatórios Surefire são publicados como artifact `test-reports` por 14 dias, inclusive em falhas. Dependency review exige dependency graph habilitado e verifica o diff da PR; não substitui auditoria do inventário inteiro.

## Contribuição

Crie uma branch, implemente e teste a mudança, abra PR para main e descreva problema, solução e validação. Resolva comentários antes de solicitar as aprovações.

Política solicitada para o ruleset `main-protection` (a ativação depende de confirmação de acesso do administrador no GitHub):

- PR obrigatória e pelo menos 3 aprovações.
- Novos commits revisáveis invalidam aprovações antigas.
- Último push aprovado por outra pessoa.
- Conversas resolvidas e branch atualizada com a main.
- Build and test e Dependency review obrigatórios.
- Exclusão e force push bloqueados; lista de bypass vazia.

Sem bypass, administradores também precisam cumprir as regras enquanto estiverem ativas; administradores ainda podem editar as configurações. É preciso haver revisores elegíveis suficientes além do autor.

O review automático do Copilot será solicitado em novas PRs e novos pushes, sem incluir drafts. Depende do acesso/cota do autor e das políticas da organização. As instruções de review em `.github/copilot-instructions.md` passam a orientar revisões após entrar na branch base. Use o Copilot como apoio e mantenha as aprovações dos mantenedores como processo da equipe.

Referência: [configuração oficial do Copilot code review](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review).

Para manter esta wiki, use Edit nesta página e descreva a mudança. A wiki tem histórico separado do código.

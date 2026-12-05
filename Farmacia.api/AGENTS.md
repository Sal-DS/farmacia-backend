# Farmácia API — orientações para o Codex

## Contexto do projeto

API REST de estudo e portfólio em C# com ASP.NET Core, PostgreSQL e Entity Framework Core. Gerencia produtos farmacêuticos e categorias, com CRUD, DTOs, validações, tratamento de erros e pesquisa de produtos.

O objetivo é manter uma base backend funcional, legível, organizada e fácil de explicar e manter. Evitar complexidade arquitetural desnecessária.

## Código e comentários

- Escrever código para humanos: nomes claros, métodos focados e fluxo fácil de acompanhar.
- Usar indentação consistente de quatro espaços em C#, com chaves em linhas próprias.
- Quebrar parâmetros e expressões longas em linhas bem alinhadas; evitar código comprimido.
- Seguir as convenções de nomes e a organização existentes no projeto.
- Manter comentários enxutos e resumidos, explicando apenas decisões ou regras que não sejam evidentes no código.
- Não comentar cada linha nem repetir em comentários o que o código já diz.
- Fazer alterações focadas na tarefa, sem refatorações ou dependências desnecessárias.

## Arquitetura e regras da API

- Controllers recebem requisições, usam repositories e retornam respostas HTTP apropriadas; não acessam diretamente o DbContext.
- DTOs definem os dados de entrada e saída, separados das entidades do Entity Framework Core.
- Repositories concentram o acesso aos dados com Entity Framework Core e LINQ, usando injeção de dependência.
- Product contém identificador, nome, descrição, preço, fabricante e categoria.
- Cada Product pertence a uma Category; uma Category pode ter vários produtos (1:N).
- Preservar a integridade da chave estrangeira Products.CategoryId → Categories.Id.
- Impedir a exclusão de categorias com produtos associados e retornar 409 Conflict.
- Validar entradas com Data Annotations e verificar regras como existência da categoria antes da persistência.
- Usar os códigos HTTP adequados: 200, 201, 204, 400, 404 e 409, conforme a operação.
- Manter o tratamento global de exceções com ProblemDetails, sem expor detalhes internos ao cliente.
- Controlar alterações no esquema do PostgreSQL por migrations do Entity Framework Core.
- Para pesquisa por nome, seguir o contrato descrito para a API: GET /api/products?name=Dipirona. Conferir a implementação atual antes de alterar rotas.

## Commits

- Escrever mensagens enxutas, resumidas e específicas, em português.
- Preferir o formato `tipo: descrição curta`, como `feat: pesquisar produtos por nome` ou `fix: validar categoria do produto`.
- Manter cada commit focado em uma mudança coerente, sem descrições genéricas ou explicações longas.

## Fluxo de trabalho

- Para cada nova feature, criar uma branch própria a partir de `development`, preferencialmente com o prefixo `feat/`.
- Toda alteração deve passar por pull request com destino à branch `development`.
- Não realizar commits diretamente em `development`, `main` ou `staging`.
- Preservar alterações locais existentes e incluir no PR apenas mudanças pertencentes à tarefa.

## Verificação

- Para alterações de código, executar `dotnet build` no diretório da API e os testes pertinentes, quando disponíveis.
- Quando mudar endpoints, validar os cenários afetados, incluindo entradas inválidas e respostas HTTP, usando os testes ou as coleções Postman existentes.
- Para mudanças apenas na documentação, revisar o conteúdo e o diff.
- Informar de forma breve o que mudou, o que foi verificado e qualquer limitação de validação.

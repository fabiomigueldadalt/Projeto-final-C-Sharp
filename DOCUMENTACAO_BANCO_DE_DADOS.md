# Documentação do Banco de Dados

## Objetivo

Este documento define o modelo inicial do banco MySQL para as oito telas do
projeto. Cada tela possui uma tabela principal, conforme o requisito do
projeto, e algumas telas usam tabelas auxiliares para preservar a normalização
dos dados.

O modelo considera três papéis de acesso:

| Papel | Identificador no banco | Descrição |
| --- | --- | --- |
| Usuário | `USUARIO` | Cliente que realiza compras e mantém seu cadastro. |
| Funcionário | `FUNCIONARIO` | Colaborador que registra livros e opera vendas. |
| Administrador | `ADMINISTRADOR` | Responsável pelas configurações administrativas. |

## Convenções técnicas

- SGBD: MySQL 8.0 ou superior, com tabelas `InnoDB` e codificação
  `utf8mb4_0900_ai_ci`.
- Nomes de tabelas e colunas: `snake_case`, em português e no plural quando a
  tabela contém uma coleção de entidades.
- Chaves primárias: `BIGINT UNSIGNED AUTO_INCREMENT`.
- Datas: gravadas em UTC. A aplicação converte para o horário de Brasília
  apenas na apresentação.
- Valores financeiros: `DECIMAL(12,2)`, nunca `FLOAT` ou `DOUBLE`.
- Exclusão lógica: usar `ativo` ou `status` quando o histórico precisar ser
  preservado; evitar apagar vendas, usuários ou livros com relacionamentos.
- Toda chave estrangeira deve ter índice. E-mails, nomes de usuário e códigos
  de livro devem ter índices `UNIQUE` quando indicados.

## Autorização entre telas

Em toda navegação e operação, a aplicação deve validar que a sessão está
ativa, que o usuário está ativo e que ele tem o papel necessário. A tela não é
uma barreira de segurança: a mesma validação deve ocorrer no serviço ou na
consulta responsável pela operação.

| # | Tela | Usuário | Funcionário | Administrador | Tabela principal |
| --- | --- | :---: | :---: | :---: | --- |
| 1 | Login | Sim | Sim | Sim | `sessoes` |
| 2 | Cadastro de Usuário | Sim* | Não | Não | `usuarios` |
| 3 | Página Principal | Sim | Sim | Sim | `paineis_usuario` |
| 4 | Perfil | Sim | Sim | Sim | `perfis_usuario` |
| 5 | Compras / Carrinho | Sim | Sim | Não | `carrinhos` |
| 6 | Registro de Livros | Não | Sim | Sim | `livros` |
| 7 | Vendas / Relatórios | Não | Sim | Sim | `vendas` |
| 8 | Administração | Não | Não | Sim | `configuracoes_sistema` |

\* O cadastro é público apenas para criar uma nova conta com o papel
`USUARIO`. Um cadastro não pode escolher, receber ou promover a conta para
`FUNCIONARIO` ou `ADMINISTRADOR`.

## Tabelas de segurança e suporte

Estas tabelas suportam as telas, mas não substituem a tabela principal de cada
uma delas.

### `papeis`

Catálogo dos papéis permitidos.

| Coluna | Tipo | Regras |
| --- | --- | --- |
| `id` | `TINYINT UNSIGNED` | Chave primária. |
| `codigo` | `VARCHAR(20)` | Obrigatório e único: `USUARIO`, `FUNCIONARIO` ou `ADMINISTRADOR`. |
| `nome` | `VARCHAR(50)` | Obrigatório. |

### `auditorias`

Registra operações sensíveis, principalmente alterações administrativas,
mudanças de papel, criação de livros e cancelamento de vendas.

| Coluna | Tipo | Regras |
| --- | --- | --- |
| `id` | `BIGINT UNSIGNED` | Chave primária. |
| `usuario_id` | `BIGINT UNSIGNED` | FK para `usuarios`; pode ser nulo em eventos de sistema. |
| `acao` | `VARCHAR(100)` | Obrigatório. |
| `entidade` | `VARCHAR(60)` | Obrigatório. |
| `entidade_id` | `BIGINT UNSIGNED` | Identificador do registro afetado. |
| `dados_anteriores` | `JSON` | Não incluir senhas, tokens ou dados sigilosos. |
| `dados_novos` | `JSON` | Não incluir senhas, tokens ou dados sigilosos. |
| `criado_em` | `DATETIME` | Obrigatório, em UTC. |

Índice recomendado: `idx_auditorias_entidade (entidade, entidade_id)` e
`idx_auditorias_usuario_data (usuario_id, criado_em)`.

## Especificação por tela

### 1. Login — `sessoes`

`sessoes` registra a autenticação e permite encerrar ou revogar acessos. A
credencial do usuário fica em `usuarios`; a tabela de sessão não deve guardar
senha.

| Coluna | Tipo | Regras |
| --- | --- | --- |
| `id` | `BIGINT UNSIGNED` | Chave primária. |
| `usuario_id` | `BIGINT UNSIGNED` | FK obrigatória para `usuarios`. |
| `token_hash` | `CHAR(64)` | Obrigatório, único; armazenar somente o hash SHA-256 de um token aleatório. |
| `criado_em` | `DATETIME` | Obrigatório, em UTC. |
| `expira_em` | `DATETIME` | Obrigatório. |
| `encerrado_em` | `DATETIME` | Nulo até o logout ou revogação. |
| `ultimo_acesso_em` | `DATETIME` | Atualizado a cada uso da sessão. |
| `origem` | `VARCHAR(255)` | Opcional; identifica o dispositivo ou a origem para auditoria. |

**Validações**

- Permitir os três papéis.
- Exigir e-mail ou nome de usuário e senha; ambos obrigatórios.
- Buscar o usuário por identificador único, verificar `ativo = 1` e confirmar a
  senha com Argon2id ou BCrypt.
- Criar uma nova sessão apenas após a confirmação da senha. Retornar ao cliente
  o token puro uma única vez; no banco, guardar somente `token_hash`.
- Aplicar limitação de tentativas por conta e origem, com mensagem genérica de
  falha para evitar enumeração de usuários.

### 2. Cadastro de Usuário — `usuarios`

`usuarios` é a origem da identidade de cada pessoa no sistema. Uma conta nova
sempre recebe o papel `USUARIO`.

| Coluna | Tipo | Regras |
| --- | --- | --- |
| `id` | `BIGINT UNSIGNED` | Chave primária. |
| `papel_id` | `TINYINT UNSIGNED` | FK obrigatória para `papeis`. |
| `email` | `VARCHAR(254)` | Obrigatório e único. Armazenar em minúsculas. |
| `nome_usuario` | `VARCHAR(50)` | Obrigatório e único. |
| `senha_hash` | `VARCHAR(255)` | Obrigatório; hash Argon2id ou BCrypt, nunca senha em texto. |
| `ativo` | `BOOLEAN` | Obrigatório, padrão `TRUE`. |
| `ultimo_login_em` | `DATETIME` | Opcional, em UTC. |
| `criado_em` | `DATETIME` | Obrigatório, em UTC. |
| `atualizado_em` | `DATETIME` | Obrigatório, em UTC. |

**Validações**

- Acesso de cadastro destinado a novos usuários; funcionário e administrador
  não podem ser criados por esta tela.
- Validar formato e unicidade do e-mail e de `nome_usuario` no banco, não só
  na interface.
- Exigir senha com pelo menos 12 caracteres e bloquear senhas expostas em
  listas de credenciais vazadas quando essa verificação estiver disponível.
- Não aceitar `papel_id` enviado pela interface de cadastro: o serviço deve
  atribuir internamente o papel `USUARIO`.

### 3. Página Principal — `paineis_usuario`

A página principal não precisa armazenar cópias de vendas ou livros. Como o
requisito exige uma tabela própria por tela, `paineis_usuario` persiste apenas
preferências do painel, evitando dados duplicados e cache de negócio obsoleto.

| Coluna | Tipo | Regras |
| --- | --- | --- |
| `id` | `BIGINT UNSIGNED` | Chave primária. |
| `usuario_id` | `BIGINT UNSIGNED` | FK obrigatória e única para `usuarios`. |
| `layout` | `JSON` | Obrigatório; preferências validadas por esquema na aplicação. |
| `ultima_visualizacao_em` | `DATETIME` | Opcional, em UTC. |
| `criado_em` | `DATETIME` | Obrigatório, em UTC. |
| `atualizado_em` | `DATETIME` | Obrigatório, em UTC. |

**Validações**

- Permitir os três papéis, sempre para o próprio `usuario_id`.
- Carregar dados resumidos diretamente das tabelas de origem (`carrinhos`,
  `livros` e `vendas`), de acordo com as permissões do papel atual.
- Limitar tamanho e formato de `layout`; nunca executar conteúdo salvo no JSON.

### 4. Perfil — `perfis_usuario`

Separar o perfil da credencial evita expor a senha e os dados de login em
consultas comuns.

| Coluna | Tipo | Regras |
| --- | --- | --- |
| `id` | `BIGINT UNSIGNED` | Chave primária. |
| `usuario_id` | `BIGINT UNSIGNED` | FK obrigatória e única para `usuarios`. |
| `nome_completo` | `VARCHAR(150)` | Obrigatório. |
| `telefone` | `VARCHAR(20)` | Opcional; normalizar para E.164 quando informado. |
| `cpf` | `CHAR(11)` | Opcional e único; armazenar somente dígitos, com acesso restrito. |
| `data_nascimento` | `DATE` | Opcional; não aceitar data futura. |
| `criado_em` | `DATETIME` | Obrigatório, em UTC. |
| `atualizado_em` | `DATETIME` | Obrigatório, em UTC. |

**Validações**

- Permitir os três papéis; cada pessoa edita apenas o próprio perfil.
- Um administrador pode consultar perfis quando necessário, mas alterações em
  perfis de terceiros devem ser auditadas.
- Validar CPF, telefone e limites de tamanho no serviço. Mascarar CPF e
  telefone em telas e relatórios que não precisem do dado completo.

### 5. Compras / Carrinho — `carrinhos` e `carrinho_itens`

`carrinhos` é a tabela principal da tela. `carrinho_itens` guarda cada livro
incluído, pois uma compra contém vários itens.

| Tabela | Colunas essenciais | Regras |
| --- | --- | --- |
| `carrinhos` | `id`, `usuario_id`, `status`, `criado_em`, `atualizado_em` | `usuario_id` é FK para `usuarios`; `status`: `ABERTO`, `FINALIZADO` ou `CANCELADO`; no máximo um carrinho aberto por usuário. |
| `carrinho_itens` | `id`, `carrinho_id`, `livro_id`, `quantidade`, `preco_unitario` | FKs para `carrinhos` e `livros`; `quantidade > 0`; preço com `DECIMAL(12,2)`. |

Índices e restrições: `UNIQUE (carrinho_id, livro_id)` em `carrinho_itens` e
índice em `carrinhos (usuario_id, status)`.

**Validações**

- Permitir usuário e funcionário; administrador não acessa esta tela conforme
  a matriz do projeto.
- O usuário pode ver e alterar somente carrinhos próprios. Funcionário deve
  informar o cliente atendido e ter a operação auditada.
- Aceitar apenas livros ativos, com estoque disponível, e quantidade positiva.
- No fechamento, recalcular preço, estoque e total no servidor dentro de uma
  transação; nunca confiar no valor enviado pela interface.

### 6. Registro de Livros — `livros`

`livros` concentra o catálogo e o controle de estoque disponíveis para venda.

| Coluna | Tipo | Regras |
| --- | --- | --- |
| `id` | `BIGINT UNSIGNED` | Chave primária. |
| `isbn` | `VARCHAR(17)` | Opcional e único quando informado; armazenar sem separadores. |
| `titulo` | `VARCHAR(255)` | Obrigatório. |
| `autor` | `VARCHAR(150)` | Obrigatório. |
| `editora` | `VARCHAR(150)` | Opcional. |
| `ano_publicacao` | `SMALLINT UNSIGNED` | Opcional; entre 1450 e o ano atual. |
| `preco` | `DECIMAL(12,2)` | Obrigatório e maior que zero. |
| `estoque_atual` | `INT UNSIGNED` | Obrigatório, padrão zero. |
| `ativo` | `BOOLEAN` | Obrigatório, padrão `TRUE`. |
| `criado_por_usuario_id` | `BIGINT UNSIGNED` | FK obrigatória para `usuarios`. |
| `criado_em` / `atualizado_em` | `DATETIME` | Obrigatórios, em UTC. |

**Validações**

- Permitir funcionário e administrador.
- Impedir título, autor, preço ou estoque inválidos; validar ISBN-10 ou ISBN-13
  quando informado.
- Desativar livros com histórico de venda, em vez de excluí-los fisicamente.
- Registrar em `auditorias` toda inclusão, edição de preço, ajuste de estoque e
  desativação.

### 7. Vendas / Relatórios — `vendas` e `venda_itens`

`vendas` é a tabela principal da tela e representa a transação concluída.
`venda_itens` preserva o preço aplicado e os itens adquiridos no momento da
venda. Relatórios devem ser consultas, *views* ou procedimentos de leitura
sobre essas tabelas, e não cópias persistidas dos mesmos dados.

| Tabela | Colunas essenciais | Regras |
| --- | --- | --- |
| `vendas` | `id`, `usuario_id`, `funcionario_id`, `carrinho_id`, `status`, `valor_total`, `vendido_em`, `criado_em` | FKs para `usuarios` e, opcionalmente, `carrinhos`; valores finais e data são obrigatórios. |
| `venda_itens` | `id`, `venda_id`, `livro_id`, `quantidade`, `preco_unitario`, `subtotal` | FKs para `vendas` e `livros`; quantidade positiva e `subtotal = quantidade × preco_unitario`. |

Os status permitidos são `CONCLUIDA`, `CANCELADA` e `ESTORNADA`. O valor total
é calculado pela soma dos itens dentro da mesma transação que encerra o
carrinho e atualiza o estoque.

**Validações**

- Permitir funcionário e administrador.
- Funcionário registra vendas e consulta apenas os relatórios autorizados pela
  regra de negócio. Administrador consulta relatórios consolidados e pode
  cancelar ou estornar, com motivo e auditoria.
- Ao cancelar ou estornar, executar a reposição de estoque em transação e
  preservar a venda original; não apagar registros.
- Indexar `vendido_em`, `status` e `funcionario_id` para os relatórios mais
  frequentes.

### 8. Administração — `configuracoes_sistema`

`configuracoes_sistema` armazena parâmetros globais controlados pelo
administrador. Dados de operação não devem ser usados como configuração.

| Coluna | Tipo | Regras |
| --- | --- | --- |
| `id` | `BIGINT UNSIGNED` | Chave primária. |
| `chave` | `VARCHAR(100)` | Obrigatória e única. |
| `valor` | `JSON` | Obrigatório; formato validado por chave na aplicação. |
| `descricao` | `VARCHAR(255)` | Obrigatória. |
| `atualizado_por_usuario_id` | `BIGINT UNSIGNED` | FK obrigatória para `usuarios`. |
| `atualizado_em` | `DATETIME` | Obrigatório, em UTC. |

**Validações**

- Permitir somente administrador.
- Manter uma lista fechada de chaves permitidas; não aceitar nomes de chaves ou
  estruturas JSON arbitrárias enviados pela interface.
- Toda alteração cria registro em `auditorias`, com valor anterior e novo valor
  sem expor segredos.
- Senhas, chaves de API e strings de conexão não devem ser gravadas nesta
  tabela; use o gerenciador de segredos e a configuração segura do ambiente.

## Relacionamentos principais

```text
papeis 1 ─── N usuarios 1 ─── 1 perfis_usuario
                  │  ├── 1 paineis_usuario
                  │  ├── N sessoes
                  │  ├── N carrinhos 1 ─── N carrinho_itens N ─── 1 livros
                  │  ├── N vendas    1 ─── N venda_itens    N ─── 1 livros
                  │  └── N auditorias
                  └── N configuracoes_sistema (atualizado_por_usuario_id)
```

Em `vendas`, tanto `usuario_id` (cliente) quanto `funcionario_id` (responsável
pelo atendimento) referenciam `usuarios`. A aplicação valida que
`funcionario_id` tem papel `FUNCIONARIO` ou `ADMINISTRADOR` antes de persistir.

## Regras de integridade e segurança

1. Aplicar chaves estrangeiras com `RESTRICT` para impedir a exclusão de
   usuários, livros e vendas que tenham histórico relacionado.
2. Usar consultas parametrizadas em toda a aplicação C#; nunca concatenar
   valores de formulários em SQL.
3. A aplicação cliente não deve se conectar com uma conta MySQL administrativa.
   O ideal é acessar uma API; se a conexão direta for inevitável, usar um
   usuário MySQL de privilégios mínimos e proteger a string de conexão fora do
   repositório.
4. Validar autorização a partir de `usuario_id` da sessão atual. Nunca aceitar
   o papel ou o identificador do proprietário enviados pelo formulário como
   fonte de verdade.
5. Usar transações para finalizar, cancelar ou estornar vendas e para qualquer
   ajuste de estoque. Em falha, executar `ROLLBACK`.
6. Criar *backup* automático, testar a restauração periodicamente e restringir
   o acesso ao arquivo de backup, pois ele contém dados pessoais.

## Próxima etapa de implementação

Antes de criar as tabelas no MySQL Workbench, confirmar com o responsável pelo
projeto os campos comerciais ainda não definidos (forma de pagamento, endereço
de entrega, categorias, múltiplos autores e política de devolução). Após essa
validação, o esquema deve ser criado por uma migration SQL versionada no
repositório, e não por alterações manuais não rastreáveis no Workbench.

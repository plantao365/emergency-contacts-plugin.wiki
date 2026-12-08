# Documentação técnica

Referente à versão **2.0.0** do plugin, id `emergency-contacts`, contrato do kernel `^2.0.0`. Uso pelas telas em [[Documentacao-Funcional]]; o contrato geral está em [Plugins: contrato](https://github.com/plantao365/app/wiki/Plugins-Contrato).

## Arquitetura

```mermaid
flowchart LR
  subgraph Web["App web (host)"]
    UI["Remote Module Federation<br/>/ext/emergency-contacts + slot no Perfil"]
  end
  subgraph API["API do Plantão365 (kernel)"]
    R["/api/extensions/emergency-contacts"]
    EV["assinante team.member_added"]
    JOB["revisão: ativação + job de 6 h"]
  end
  subgraph PG["PostgreSQL"]
    S[("schema plugin_emergency_contacts")]
    CORE[("core: users, teams, audit_log, email_outbox")]
  end
  UI --> R
  R --> S
  R -->|audit| CORE
  EV --> S
  EV -->|enqueueEmail| CORE
  JOB --> S
```

O plugin roda no mesmo processo da API. Os assets do front são servidos em `/plugins-assets/emergency-contacts/<versão>/web/`.

## Estrutura do repositório

| Caminho | Papel |
| --- | --- |
| `plantao365.plugin.json` | manifesto: id, versão, `kernelApi`, `guestReadPaths`, `permissions`, `settingsSchema` |
| `server/index.ts` | rotas, assinante de evento e job |
| `server/contacts.ts` | validação e SQL |
| `web/index.tsx` | rotas, item de menu e slot |
| `web/ContactsList.tsx`, `ContactForm.tsx`, `ProfileContacts.tsx` | telas |
| `web/types.ts` | tipos, paths, chaves de permissão e validação do cliente |
| `web/styles.css` | estilos sob `.plg-emergency-contacts`, só com tokens semânticos |
| `web/vite.config.ts` | build do remote |
| `migrations/` | pares `NNNN_nome.up.sql` / `.down.sql`, idempotentes |
| `docs/` | ícone do plugin |
| `vendor/` | `plugin-sdk` e `web-sdk` empacotados |

## Dados

Tabela `contacts` no schema `plugin_emergency_contacts`. A migração roda quando o plugin é ativado, uma vez entre réplicas (advisory lock), e é idempotente (`if not exists`): reaplicar sobre schema parcialmente migrado não falha.

| Coluna | Tipo | Padrão |
| --- | --- | --- |
| `id` | `uuid` (PK) | `gen_random_uuid()` |
| `team_id` | `uuid` | obrigatório |
| `name` | `text` | obrigatório |
| `phone` | `text` | obrigatório |
| `role` | `text` | `''` |
| `notes` | `text` | `''` |
| `needs_review` | `boolean` | `false` |
| `reviewed_at` | `timestamptz` | `now()` |
| `created_at` | `timestamptz` | `now()` |
| `updated_at` | `timestamptz` | `now()` |

Índice `contacts_team_idx (team_id, name)`. `team_id` **não tem chave estrangeira** para `teams`: excluir uma equipe não apaga os contatos dela por cascata.

`ctx.withSchema` abre a transação com o `search_path` no schema do plugin; as consultas às tabelas do core (`users`, `teams`) acontecem no assinante de evento, que qualifica o schema do plugin explicitamente.

## API

Base: `/api/extensions/emergency-contacts`. Autenticação por sessão. A equipe vem do cabeçalho `X-Team-Id` (sem ele, a primeira equipe acessível em ordem alfabética). Mutações exigem `X-Requested-With: plantao360`.

Cada rota exige uma permissão do manifesto (o kernel as prefixa com `emergency-contacts.`), avaliada na equipe ativa:

| Método e caminho | Permissão | Sucesso |
| --- | --- | --- |
| `GET /contacts` | `contact:view` (convidado lê por `guestReadPaths`, se o papel tiver a permissão) | `200 { contacts }` |
| `GET /contacts/:id` | `contact:edit` | `200 { contact }` |
| `POST /contacts` | `contact:create` | `201 { contact, message }` |
| `PUT /contacts/:id` | `contact:edit` | `200 { contact, message }` |
| `DELETE /contacts/:id` | `contact:delete` | `200 { message }` |

`contact:view-notes` não protege uma rota: controla o campo `notes` de `GET /contacts`.

Corpo do `POST` e do `PUT`:

```json
{ "name": "Ana Souza", "phone": "+55 11 91234-5678", "role": "Coordenação", "notes": "" }
```

Objeto `contact`:

```json
{
  "id": "951ee292-6ce3-4136-8e6c-84f5f9370955",
  "teamId": "00000000-0000-0000-0000-000000000001",
  "name": "Ana Souza",
  "phone": "+55 11 91234-5678",
  "role": "Coordenação",
  "notes": "Primeiro acionamento em incidente crítico.",
  "needsReview": false,
  "reviewedAt": "2026-11-27T23:50:24.741Z",
  "updatedAt": "2026-11-27T23:50:24.741Z"
}
```

`GET /contacts` devolve `notes` só a quem tem `contact:view-notes`; para os demais o campo é omitido do objeto. `GET /contacts/:id`, `POST` e `PUT` sempre o incluem, pois já exigem `contact:edit` ou `contact:create`.

### Erros

| HTTP | `error` | Causa |
| --- | --- | --- |
| 400 | `team_required` | nenhuma equipe ativa |
| 401 | `unauthenticated` | sem sessão |
| 403 | `forbidden` | falta a permissão da rota |
| 403 | `csrf` | cabeçalho `X-Requested-With` ausente ou origem não permitida |
| 403 | `team_forbidden` | sem acesso à equipe do `X-Team-Id` |
| 404 | `not_found` | id inválido, inexistente ou de outra equipe |
| 404 | `plugin_not_found` | plugin não está ativo |
| 422 | `validation_error` | corpo inválido; `details` lista as mensagens |

```json
{
  "error": "validation_error",
  "message": "Nome: obrigatório. Telefone: use de 8 a 20 dígitos.",
  "details": ["Nome: obrigatório.", "Telefone: use de 8 a 20 dígitos."]
}
```

### Validação

Servidor (`parseContact`) e cliente (`validateContact`) aplicam as mesmas regras, com `trim` nos campos. O telefone aceita dígitos, espaço, parênteses e hífen, com `+` opcional no início (`^\+?[0-9 ()-]{1,40}$`), e precisa ter de 8 a 20 **dígitos**. Um contato salvo antes da 1.0.1 que não atenda à regra continua listado, mas precisa ser corrigido na próxima edição.

## Auditoria

Gravada na mesma transação da mutação, com `entityType` `emergency_contact`.

| Ação | `before` | `after` |
| --- | --- | --- |
| `emergency-contacts.contact.create` | — | os quatro campos |
| `emergency-contacts.contact.update` | os quatro campos | os quatro campos |
| `emergency-contacts.contact.delete` | nome e telefone | — |

## Evento: `team.member_added`

```mermaid
sequenceDiagram
  participant G as Gestor
  participant C as Core
  participant P as Plugin
  participant O as email_outbox
  G->>C: PUT /api/teams/:id/members/:userId
  C->>C: grava vínculo e publica team.member_added
  C->>P: entrega o evento (teamId, userId)
  P->>P: lê contatos, pessoa e equipe
  P->>O: enqueueEmail (dedupeKey welcome:teamId:userId)
```

- O handler não faz nada se `welcomeEmail` for `false`, se a equipe não tiver contatos ou se pessoa ou equipe não existirem.
- Falha no handler é tentada de novo pelo kernel (até 5 tentativas). Evento processado com o plugin desabilitado não é reenviado depois.
- O pré-cadastro com equipes (`POST /api/users` com `teams`) não publica `team.member_added`, portanto não dispara o e-mail.

## Job `review`

Intervalo de 6 horas. Executa `needs_review = true` nos contatos com `reviewed_at` anterior a `now() - reviewDays`. O `PUT` zera a marca e atualiza `reviewed_at`.

- A mesma marcação roda no `setup`, antes de o plugin ficar ativo: habilitar, atualizar, reconfigurar o plugin ou reiniciar a API marca os vencidos na hora.
- O kernel só dispara o job 6 horas depois da ativação, e cada reativação recomeça a contagem.
- Falha na marcação durante o `setup` faz a ativação falhar (status `failed`).
- Cada réplica agenda o próprio job; a operação é idempotente.

## Configuração

| Chave | Tipo | Padrão | Faixa |
| --- | --- | --- | --- |
| `reviewDays` | inteiro | `180` | 30 a 730 |
| `welcomeEmail` | booleano | `true` | |

Os valores são lidos no `setup`. Salvar pela tela (`PUT /api/plugins/emergency-contacts/settings`) reativa o plugin habilitado.

## Front

| Rota | Componente | Permissão |
| --- | --- | --- |
| `/ext/emergency-contacts` | `ContactsList` | `contact:view` |
| `/ext/emergency-contacts/new` | `ContactForm` | `contact:create` |
| `/ext/emergency-contacts/:id` | `ContactForm` | `contact:edit` |

- Menu: **Contatos**, grupo `schedule`, com `contact:view`.
- Slot: `profile.sections` com `ProfileContacts`, exibido só com `contact:view`.
- Botões: **Novo contato** (`contact:create`), **Editar** e clique na linha (`contact:edit`), **Excluir** (`contact:delete`), via `usePermissions().can(...)`. Esconder no front é só experiência; a API decide.
- `react`, `react-dom`, `react-router` e `@plantao365/web-sdk` são singletons compartilhados com o host.
- Mantenha o `root` **absoluto** em `web/vite.config.ts`; relativo, o plugin carrega uma cópia própria do React e os hooks quebram.
- Mensagens de sucesso e erro das mutações são os toasts do host.

## Build, instalação e operação

Requisitos: Node 22 ou mais novo e uma instância com o kernel de plugins.

```sh
npm ci
npm run typecheck
npm test
npm run build            # gera emergency-contacts-<versão>.p365
npx plantao-plugin install emergency-contacts-<versão>.p365 --url https://plantao.exemplo --token "$PLANTAO365_PLUGIN_TOKEN" --accept-risk
```

O Plantão365 2.0 **não verifica assinatura de pacote** nem tem chaves confiáveis: a barreira é o aceite do risco (o plugin executa código no servidor), que a CLI exige com `--accept-risk`. Este plugin não pede acessos ao core, então não precisa de `--grant-all`. Para instalar pela CLI, defina `PLUGIN_INSTALL_TOKEN` na API (mínimo de 32 caracteres). Pela tela, use **Instalados › Instalar de arquivo** com o `.p365`: a revisão prévia mostra a compatibilidade e os acessos pedidos, e um diálogo pede a confirmação do risco; **Habilitar após instalar** já ativa o plugin. Depois, atribua as permissões aos papéis. Atualizar é instalar a versão nova; com o plugin habilitado, ela entra sem reiniciar a API.

O `.p365` (e o `.p365.sig`, hoje ignorado pelo app) é publicado a cada release nos [releases](https://github.com/plantao365/emergency-contacts-plugin/releases) e no GitHub Packages, como `@plantao365/plugin-emergency-contacts`. Variáveis, API de administração e réplicas: [Plugins: operação](https://github.com/plantao365/app/wiki/Plugins-Operacao).

## Versionamento

Push em `main` roda tipos, testes, build e semantic-release (Gitmoji + Conventional Commits). Detalhes no [CONTRIBUTING](https://github.com/plantao365/emergency-contacts-plugin/blob/main/CONTRIBUTING.md).

## Testes

- No repositório do plugin: `web/contacts.test.tsx` (front, incluindo botões e seção do Perfil por permissão), `server/contacts.test.ts` (telefone na API e no formulário), `server/index.test.ts` (revisão na ativação, `notes` e rotas por permissão, com contexto falso, sem banco) e `server/migrations.test.ts` (migração idempotente).
- No app (branch do kernel): regressão visual do plugin em `e2e/plugin-visual.spec.ts`, em claro e escuro, desktop e celular.

## Solução de problemas

| Sintoma | Verifique |
| --- | --- |
| Item **Contatos** não aparece | plugin habilitado; recarregue a página; `/plugins-assets/...` deve responder JavaScript |
| `404 plugin_not_found` | plugin desabilitado, removido ou com status `failed` |
| `403 forbidden` ou botões ausentes depois de instalar | o papel da pessoa tem as permissões `emergency-contacts.contact:*` na equipe ativa (só o Admin as recebe sozinho) |
| Instalação recusada por versão do kernel (`incompatible_kernel` / `incompatible_app`) | o Plantão365 precisa estar na 2.0.0 ou mais nova: o plugin 2.0.0 exige contrato `^2.0.0` |
| Instalação pela CLI recusada | `PLUGIN_INSTALL_TOKEN` definido na API e `--accept-risk` no comando |
| E-mail de boas-vindas não chega | opção ligada; equipe com contatos; vínculo feito depois do cadastro; e-mail configurado na instância; tabela `plugin_event_deliveries` |
| Marca **Revisar** não aparece | prazo vencido; a marcação roda na ativação do plugin e a cada 6 horas |

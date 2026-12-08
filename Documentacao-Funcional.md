# Documentação funcional

Cada equipe tem a própria lista de contatos de emergência. A tela mostra sempre os contatos da **equipe ativa**.

## Quem pode fazer o quê

O acesso é por **permissão**, não por papel fixo. O plugin declara cinco, que aparecem em **Configuração › Papéis** com o prefixo `emergency-contacts.`:

| Permissão | Libera |
| --- | --- |
| `contact:view` | item **Contatos** no menu, a listagem e a seção no Perfil (convidado também, se o papel dele tiver) |
| `contact:view-notes` | `notes` na resposta da API da lista; a tela não exibe observações na listagem |
| `contact:create` | botão **Novo contato** e o formulário de cadastro |
| `contact:edit` | botão **Editar**, o formulário de edição (que mostra as observações) e salvar |
| `contact:delete` | botão **Excluir** no formulário de edição |

As permissões valem na **equipe ativa** da pessoa. Instalar, habilitar, configurar e remover o plugin dependem das permissões do próprio Plantão365 (`plugin:install`, `plugin:enable`, `plugin:edit`, `plugin:delete`), por padrão do Gestor.

> **Declarar não concede acesso.** Depois de instalar, só o Admin tem as cinco permissões; atribua-as aos papéis em **Configuração › Papéis** (veja [Papéis e permissões](https://github.com/plantao365/app/wiki/Papeis-e-Permissoes)). Para reproduzir o comportamento da 1.0.1: Gestor com as cinco; Membro e Convidado só com `contact:view`.

Atualizar o plugin remove dos papéis as permissões que a versão nova deixou de declarar.

## 1. Ativar o plugin

Depois de instalado (veja [[Documentacao-Tecnica]]), o plugin aparece em **Configuração › Plugins**.

![Plugin instalado na lista](images/plugins-instalado.png)

Abra o plugin, ajuste a configuração, marque **Habilitado** e salve. Se instalou com **Habilitar após instalar**, esse passo já está feito. Em seguida, atribua as [permissões](#quem-pode-fazer-o-quê) aos papéis.

![Tela de configuração do plugin](images/plugin-configuracao.png)

| Campo | Padrão | Efeito |
| --- | --- | --- |
| Revisar contatos a cada (dias) | 180 (de 30 a 730) | prazo sem edição para o contato ser marcado como **Revisar** |
| Enviar os contatos a quem entra na equipe | ligado | envia o [e-mail de boas-vindas](#6-e-mail-para-quem-entra-na-equipe) |

![Confirmação de plugin habilitado](images/plugin-habilitado.png)

Quem já está com o app aberto precisa recarregar a página para ver o item **Contatos** no menu (a aba que fez a ação atualiza sozinha).

## 2. Primeiro contato

Sem registros, a tela explica a situação. Só quem tem `contact:create` vê o botão **Novo contato**.

![Equipe sem contatos](images/contatos-vazio.png)

## 3. Cadastrar

![Formulário de novo contato](images/contato-novo.png)

| Campo | Obrigatório | Regra |
| --- | :-: | --- |
| Nome | sim | até 100 caracteres |
| Telefone | sim | de 8 a 20 dígitos; aceita espaços, parênteses e hífen, com `+` opcional no início (até 40 caracteres, fora o `+`) |
| Função | não | até 60 caracteres |
| Observações | não | até 500 caracteres |

Os erros aparecem no próprio formulário:

![Validação do formulário](images/contato-validacao.png)

Ao salvar, a tela volta para a listagem e confirma a criação:

![Contato criado](images/contato-criado.png)

> As observações aparecem **só no formulário do contato**, que exige `contact:edit`. Não aparecem na listagem nem no Perfil, e a API da lista só as entrega a quem tem `contact:view-notes`.

## 4. Consultar

![Listagem completa](images/contatos-lista.png)

- Ordem alfabética, com paginação (25 por página, por padrão).
- Tocar no telefone abre o discador do aparelho.
- Quem tem `contact:edit` clica na linha ou em **Editar** para abrir o contato.

A busca ignora acentos e maiúsculas e procura em nome, função e telefone:

![Busca por função](images/contatos-busca.png)

![Busca sem resultado](images/contatos-sem-resultado.png)

O filtro **Só a revisar** mostra apenas os contatos vencidos, e **Limpar filtros** volta à lista completa:

![Filtro de contatos a revisar](images/contatos-revisar.png)

Quem só tem `contact:view` (por exemplo membros e convidados) vê a mesma listagem, sem os botões de edição:

![Visão do membro](images/membro-lista.png)

## 5. Editar e excluir

![Edição de um contato](images/contato-editar.png)

**Salvar** também marca o contato como revisado, mesmo sem alterar campos: a marca **Revisar** some e o prazo recomeça.

**Excluir** exige `contact:delete` e pede confirmação. O contato sai da lista e dos próximos e-mails.

![Confirmação de exclusão](images/contato-excluir.png)

## 6. E-mail para quem entra na equipe

![E-mail de boas-vindas](images/email-boas-vindas.png)

O e-mail leva nome, função e telefone de todos os contatos da equipe (sem as observações).

| Situação | Envia? |
| --- | :-: |
| Alguém vincula à equipe uma pessoa já cadastrada | sim |
| Pessoa é pré-cadastrada já com a equipe selecionada | **não** (o app não gera o evento nesse fluxo; a pessoa recebe só o convite) |
| Equipe sem contatos | não |
| Opção desligada na configuração | não |
| Mesma pessoa vinculada de novo à mesma equipe | não |

O envio depende de o e-mail estar configurado na instância.

## 7. Seção no Perfil

A tela **Perfil** ganha a lista da equipe ativa, somente leitura, para quem tem `contact:view`. Sem contatos, mostra "Nenhum contato cadastrado"; se a consulta falhar, a seção não aparece e o restante do Perfil funciona normalmente.

![Contatos no Perfil](images/perfil-contatos.png)

## 8. Revisão periódica

Um contato sem edição há mais tempo que o prazo configurado recebe a marca **Revisar**. A verificação roda quando o plugin é ativado (habilitação, atualização, mudança de configuração ou reinício da API) e, depois, a cada 6 horas; um contato que vence entre duas verificações pode demorar até 6 horas para ser marcado. Não há aviso por e-mail.

Aumentar o prazo não remove marcas existentes: edite e salve o contato.

## 9. Auditoria

Criar, editar e excluir contatos fica registrado em **Gestão › Auditoria** (para quem tem `audit:view`), com autor e data.

![Registros na auditoria](images/auditoria.png)

## 10. Desabilitar ou remover

Desabilitar (desmarcar **Habilitado**) tira o plugin do ar e mantém os dados; as permissões atribuídas aos papéis continuam, e voltam a valer ao habilitar de novo. **Remover** também mantém os dados, a menos que a opção de apagar seja marcada. Apagar os dados **não pode ser desfeito**.

![Confirmação de remoção do plugin](images/plugin-remover.png)

## Tema escuro e celular

O plugin segue o tema e o layout do app.

![Tema escuro](images/contatos-escuro.png)

<img src="images/contatos-mobile.png" width="360" alt="Listagem no celular" />

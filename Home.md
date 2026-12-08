<p align="center"><img src="images/emergency-contacts-icon.png" width="96" alt="Plantão365 + Contatos de emergência" /></p>

# Contatos de emergência

Plugin do [Plantão365](https://github.com/plantao365/app) que responde **quem acionar em um incidente**, equipe por equipe. É também o plugin de referência para quem vai escrever o próprio.

![Listagem de contatos](images/contatos-lista.png)

## Documentação

| Página | Para quem | Conteúdo |
| --- | --- | --- |
| [[Documentacao-Funcional]] | gestores, membros e convidados | telas, permissões, regras de negócio, e-mail e revisão |
| [[Documentacao-Tecnica]] | quem instala, opera ou desenvolve | arquitetura, dados, API, front, configuração, build e solução de problemas |

## Em resumo

- Tela **Contatos** no menu, com listagem, busca, filtro **Só a revisar**, paginação e formulário em rota própria.
- Acesso por **permissões** (`contact:view`, `view-notes`, `create`, `edit`, `delete`), atribuídas aos papéis em **Configuração › Papéis**.
- Seção **Contatos de emergência** no Perfil.
- E-mail com os contatos para quem é vinculado à equipe.
- Marca **Revisar** nos contatos sem edição dentro do prazo configurado (180 dias por padrão).
- Criar, editar e excluir ficam na auditoria.
- Configuração em **Configuração › Plugins**.

## Disponibilidade

O plugin (versão **2.0.0**) exige o kernel de plugins com contrato `^2.0.0`, o das permissões por papel. Esse kernel vem no Plantão365 **2.0.0**, já publicado nos [releases do app](https://github.com/plantao365/app/releases). Em kernel 1.x o plugin não instala; a versão 1.0.1, com papéis fixos, era a do contrato `^1.1.0`. A 2.0.0 é a versão com permissões por papel (a 1.1.0 só passou a publicar o pacote assinado).

## Sobre os prints

Capturados em 27/11/2026 em um ambiente local descartável, com o plugin **v1.0.1** (`8f795bf`) e o app na branch `feat/microkernel-plugins` (`781b7f6`). A 2.0.0 não mudou o layout das telas (conferido no código: só passou a decidir botões, menu e seção do Perfil por permissão em vez de papel). Nomes, telefones e e-mails são fictícios. Os avisos de e-mail e login corporativo não configurados, próprios do ambiente local, foram ocultados.

## Links

- [Repositório](https://github.com/plantao365/emergency-contacts-plugin)
- [Releases](https://github.com/plantao365/emergency-contacts-plugin/releases)
- [Plugins no Plantão365](https://github.com/plantao365/app/wiki/Plugins) e [guia do autor](https://github.com/plantao365/app/wiki/Plugins-Guia-do-Autor)

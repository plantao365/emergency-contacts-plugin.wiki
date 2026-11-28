# Contatos de emergência

Plugin do [Plantão365](https://github.com/plantao365/app) que responde **quem acionar em um incidente**, equipe por equipe. É também o plugin de referência para quem vai escrever o próprio.

![Listagem de contatos](images/contatos-lista.png)

## Documentação

| Página | Para quem | Conteúdo |
| --- | --- | --- |
| [[Documentacao-Funcional]] | gestores, membros e convidados | telas, papéis, regras de negócio, e-mail e revisão |
| [[Documentacao-Tecnica]] | quem instala, opera ou desenvolve | arquitetura, dados, API, front, configuração, build e solução de problemas |

## Em resumo

- Tela **Contatos** no menu, com listagem, busca e formulário.
- Seção **Contatos de emergência** no Perfil.
- E-mail com os contatos para quem é vinculado à equipe.
- Marca **Revisar** nos contatos sem edição dentro do prazo configurado (180 dias por padrão).
- Configuração em **Configuração › Plugins**.

## Disponibilidade

O plugin exige o kernel de plugins (contrato `^1.1.0`). Em 27/11/2026 o kernel ainda estava na branch `feat/microkernel-plugins` do Plantão365 ([PR plantao365/app#86](https://github.com/plantao365/app/pull/86)), prevista para a versão 2.0.0.

## Sobre os prints

Capturados em 27/11/2026 em um ambiente local descartável, com o plugin **v1.0.0** (`0d1a33f`) e o app na branch `feat/microkernel-plugins` (`781b7f6`). Nomes, telefones e e-mails são fictícios. Os avisos de e-mail e login corporativo não configurados, próprios do ambiente local, foram ocultados.

## Links

- [Repositório](https://github.com/plantao365/plugin-emergency-contacts)
- [Releases](https://github.com/plantao365/plugin-emergency-contacts/releases)
- [Plugins no Plantão365](https://github.com/plantao365/app/wiki/Plugins) e [guia do autor](https://github.com/plantao365/app/wiki/Plugins-Guia-do-Autor)

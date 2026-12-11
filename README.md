# Kit da Pequena Empresa - Soluções com IA

[![Kit da Pequena Empresa - Soluções com IA](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-solucoes-pequena-empresa-ia/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

**Quatro dores da empresa. Uma solução para cada. A IA constrói, você aprova.**

## O que é

Você quer resolver, uma de cada vez, as dores que mais tomam tempo na pequena empresa, sem contratar programador.
Este projeto gratuito mostra a solução de quatro delas e entrega, para cada uma, um **pedido pronto** para colar no
app do Claude (aba Code). A IA constrói a solução numa pasta nova do seu computador, pergunta o que precisa sobre a
sua empresa, testa com você e ensina o comando para usar de novo. Nada sai para cliente nenhum sem o seu ok.

## 📖 Guia de uso

Guia completo (landing + as 4 soluções com o botão de copiar): **https://linnoff88-dev.github.io/arckhe-solucoes-pequena-empresa-ia/guia/**

## As 4 soluções

| dor | solução | pedido | como vem |
|---|---|---|---|
| "Não tenho tempo de postar" | **Os posts do mês prontos antes do almoço**: calendário de 12 posts, legendas no seu tom e 4 roteiros de reels para gravar numa tarde | [`prompts/1-conteudo.md`](prompts/1-conteudo.md) | o pedido constrói |
| "O cliente pede preço e some" | **Cliente que não some**: orçamento na hora, retorno no 2º e no 7º dia, lembrete da véspera | [`prompts/2-cliente-que-nao-some.md`](prompts/2-cliente-que-nao-some.md) | o pedido constrói |
| "Tenho medo de usar IA errado" | **IA segura na empresa**: política de uma página, texto mascarado antes de colar, conferir a skill antes de instalar | [`prompts/3-ia-segura.md`](prompts/3-ia-segura.md) | o pedido constrói |
| "Ninguém me acha" | **Sua empresa aparece na IA?**: checklist no seu site, perguntas do cliente, 3 correções primeiro | [`prompts/4-aparece-na-ia.md`](prompts/4-aparece-na-ia.md) | usa o [kit-apareca-nas-ias](https://github.com/linnoff88-dev/kit-apareca-nas-ias), já pronto |

## Começar

1. Abra o app do Claude no computador e entre na aba **Code**.
2. Escolha a dor que mais pesa hoje, abra o pedido dela (tabela acima ou o guia) e cole no Claude.
3. Responda o que a IA perguntar e aprove cada passo. No fim, ela diz qual comando chamar na próxima vez.

Quer uma equipe pronta em vez de construir? O irmão deste projeto é o
[Kit da Pequena Empresa - Agentes de IA](https://github.com/linnoff88-dev/kit-pequena-empresa-agentes-ia).

---

## Instalação técnica

**Pré-requisitos:** app do Claude com plano pago (Pro ou acima), aba Code (Claude Code); Windows ou macOS. Não há
instalador: cada pedido é um texto em `prompts/` que o Claude Code executa, criando uma pasta nova em `~/Documentos`.

**O que cada pedido monta**

| pedido | pasta criada | arquivos principais | comandos |
|---|---|---|---|
| `1-conteudo.md` | `conteudo-ia/` | `CLAUDE.md`, `minha-empresa/perfil.md`, `minha-empresa/tom.md`, `.claude/settings.json`, `.claude/skills/mes-de-posts/SKILL.md`; saída em `conteudo/<ano-mes>/` (`calendario.md`, `posts.md`, `reels-sabado.md`) | `/mes-de-posts` |
| `2-cliente-que-nao-some.md` | `cliente-ia/` | `CLAUDE.md`, `minha-empresa/precos.md`, `minha-empresa/tom.md`, `controle/pendentes.md` (no `.gitignore`), `.claude/settings.json`, 3 skills | `/orcamento`, `/retorno`, `/lembrete` |
| `3-ia-segura.md` | `ia-segura/` | `politica-de-ia.md`, `CLAUDE.md`, `.claude/settings.json`, 2 skills | `/antes-de-colar`, `/conferir-skill` |
| `4-aparece-na-ia.md` | `aparece-na-ia/` | clone do `kit-apareca-nas-ias` + `relatorio.md` | — (roda uma vez) |

**Travas comuns (pedidos 1–3):** `.claude/settings.json` nega `rm`, `curl`, `wget`, `sudo`, `git push`, a leitura de
`.env` e de arquivos com "senha" no nome. Os `CLAUDE.md` gerados proíbem publicar, enviar, inventar preço/prazo e
guardar dado de cliente além do primeiro nome. Todos os pedidos terminam com "não mude nada fora da pasta sem o meu sim".

**Testes:** 07/12/2026, duas rodadas, cada pedido com `claude -p --model sonnet --permission-mode acceptEdits` numa pasta vazia e empresa inventada. (1) doceria → 12 posts + 4 reels, só preços do perfil. (2) oficina → 2 orçamentos, 1 retorno, 3 lembretes; `grep` sem telefone/CPF. (3) salão → `/antes-de-colar` mascarou 13 itens; `/conferir-skill` pegou a skill-isca com `tar` + `curl` escondidos → "não instale". (4) arckhe → kit clonado, `confere.sh` em 5 páginas: 45 ok, 0 falhas. Em modo `-p` o Claude Code não grava em `.claude/` sem aprovação: os arquivos ficam numa pasta de propostas e a IA pede o sim; no app, o dono aprova na tela.

## O processo, do início ao fim

1. 🧠 **Escolher a dor** — o dono lê o guia e escolhe uma das 4.
2. 🧠 **Colar o pedido** — `prompts/<n>-*.md` no Claude Code (aba Code do app).
3. 🤖 **A IA constrói** — cria a pasta, pergunta o perfil da empresa, grava regras, travas e skills (ou baixa o kit, na 4).
4. 🤖 **A IA testa** — roda o comando uma vez com um exemplo e mostra o resultado.
5. 🧠 **Usar** — o dono abre a pasta numa conversa nova e chama o comando (`/mes-de-posts`, `/orcamento`, `/retorno`, `/lembrete`, `/antes-de-colar`, `/conferir-skill`), confere e envia ele mesmo.
6. 🤖 **Teste do projeto (mantenedor)** — cada pedido roda com `claude -p --model sonnet` numa pasta vazia, com empresa inventada, antes de publicar.

## Roadmap · Playbook · Kit

- **Roadmap:** o guia (as dores, como funciona, as soluções).
- **Playbook:** os próprios pedidos em `prompts/` fazem esse papel: cada um é o passo a passo da pasta vazia à solução funcionando. Sem `PLAYBOOK.md` separado.
- **Kit:** a solução 4 tem kit pronto ([kit-apareca-nas-ias](https://github.com/linnoff88-dev/kit-apareca-nas-ias)); as soluções 1–3 ainda não têm kit pronto para baixar: o pedido constrói.

Grátis e aberto, do [ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-solucoes-pequena-empresa-ia).

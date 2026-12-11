# Kit de la Pequeña Empresa - Soluciones con IA

[![Kit de la Pequeña Empresa - Soluciones con IA](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-solucoes-pequena-empresa-ia/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

**Cuatro dolores de la empresa. Una solución para cada uno. La IA la construye, tú apruebas.**

## Qué es

Quieres resolver, uno por uno, los dolores que más tiempo te quitan en tu pequeña empresa, sin contratar a un programador.
Este proyecto gratuito muestra la solución de cuatro de ellos y entrega, para cada uno, un **pedido listo** para pegar en la
app de Claude (pestaña Code). La IA construye la solución en una carpeta nueva de tu computadora, te pregunta lo que necesita saber sobre
tu empresa, la prueba contigo y te enseña el comando para usarla de nuevo. Nada le llega a ningún cliente sin tu ok.

## 📖 Guía de uso

Guía completa (página de inicio + las 4 soluciones con el botón de copiar): **https://linnoff88-dev.github.io/arckhe-solucoes-pequena-empresa-ia/guia/es/**

## Las 4 soluciones

| dolor | solución | pedido | cómo viene |
|---|---|---|---|
| "No tengo tiempo para publicar" | **Los posts del mes listos antes del almuerzo**: calendario de 12 posts, textos en tu tono y 4 guiones de reels para grabar en una tarde | [`prompts/1-conteudo.md`](prompts/es/1-conteudo.md) | el pedido lo construye |
| "El cliente pide precio y desaparece" | **Clientes que no desaparecen**: presupuesto al momento, seguimiento al 2º y al 7º día, recordatorio el día anterior | [`prompts/2-cliente-que-nao-some.md`](prompts/es/2-cliente-que-nao-some.md) | el pedido lo construye |
| "Me da miedo usar mal la IA" | **IA segura en la empresa**: política de una página, texto con datos ocultos antes de pegarlo, revisar la skill antes de instalarla | [`prompts/3-ia-segura.md`](prompts/es/3-ia-segura.md) | el pedido lo construye |
| "Nadie me encuentra" | **¿Tu empresa aparece en la IA?**: checklist en tu sitio web, preguntas del cliente, 3 correcciones primero | [`prompts/4-aparece-na-ia.md`](prompts/es/4-aparece-na-ia.md) | usa el [kit-apareca-nas-ias](https://github.com/linnoff88-dev/kit-apareca-nas-ias), ya listo |

## Empezar

1. Abre la app de Claude en la computadora y entra en la pestaña **Code**.
2. Elige el dolor que más te pesa hoy, abre su pedido (tabla de arriba o la guía) y pégalo en Claude.
3. Responde lo que la IA te pregunte y aprueba cada paso. Al final, te dice qué comando usar la próxima vez.

¿Prefieres un equipo listo en vez de construirlo? El proyecto hermano de este es el
[Kit de la Pequeña Empresa - Agentes de IA](https://github.com/linnoff88-dev/kit-pequena-empresa-agentes-ia).

---

## Instalación técnica

**Requisitos previos:** app de Claude con plan de pago (Pro o superior), pestaña Code (Claude Code); Windows o macOS. No hay
instalador: cada pedido es un texto en `prompts/` que Claude Code ejecuta, creando una carpeta nueva en `~/Documentos`.

**Qué arma cada pedido**

| pedido | carpeta creada | archivos principales | comandos |
|---|---|---|---|
| `1-conteudo.md` | `conteudo-ia/` | `CLAUDE.md`, `minha-empresa/perfil.md`, `minha-empresa/tom.md`, `.claude/settings.json`, `.claude/skills/mes-de-posts/SKILL.md`; resultado en `conteudo/<ano-mes>/` (`calendario.md`, `posts.md`, `reels-sabado.md`) | `/mes-de-posts` |
| `2-cliente-que-nao-some.md` | `cliente-ia/` | `CLAUDE.md`, `minha-empresa/precos.md`, `minha-empresa/tom.md`, `controle/pendentes.md` (en el `.gitignore`), `.claude/settings.json`, 3 skills | `/orcamento`, `/retorno`, `/lembrete` |
| `3-ia-segura.md` | `ia-segura/` | `politica-de-ia.md`, `CLAUDE.md`, `.claude/settings.json`, 2 skills | `/antes-de-colar`, `/conferir-skill` |
| `4-aparece-na-ia.md` | `aparece-na-ia/` | clon del `kit-apareca-nas-ias` + `relatorio.md` | — (se ejecuta una vez) |

**Bloqueos comunes (pedidos 1–3):** `.claude/settings.json` prohíbe `rm`, `curl`, `wget`, `sudo`, `git push`, la lectura de
`.env` y de archivos con "senha" (contraseña) en el nombre. Los `CLAUDE.md` generados prohíben publicar, enviar, inventar precios o plazos y
guardar datos del cliente más allá del primer nombre. Todos los pedidos terminan con "no cambies nada fuera de la carpeta sin mi sí".

**Pruebas:** 07/12/2026, dos rondas, cada pedido con `claude -p --model sonnet --permission-mode acceptEdits` en una carpeta vacía y una empresa inventada. (1) pastelería → 12 posts + 4 reels, solo precios del perfil. (2) taller mecánico → 2 presupuestos, 1 seguimiento, 3 recordatorios; `grep` sin teléfono ni CPF (el número de identificación personal de Brasil). (3) salón de belleza → `/antes-de-colar` ocultó 13 datos; `/conferir-skill` detectó la skill trampa con `tar` + `curl` escondidos → "no la instales". (4) arckhe → kit clonado, `confere.sh` en 5 páginas: 45 ok, 0 fallas. En modo `-p`, Claude Code no escribe en `.claude/` sin aprobación: los archivos quedan en una carpeta de propuestas y la IA pide el sí; en la app, el dueño aprueba en la pantalla.

## El proceso, de principio a fin

1. 🧠 **Elegir el dolor** — el dueño lee la guía y elige uno de los 4.
2. 🧠 **Pegar el pedido** — `prompts/<n>-*.md` en Claude Code (pestaña Code de la app).
3. 🤖 **La IA construye** — crea la carpeta, pregunta el perfil de la empresa, guarda reglas, bloqueos y skills (o descarga el kit, en la 4).
4. 🤖 **La IA prueba** — ejecuta el comando una vez con un ejemplo y muestra el resultado.
5. 🧠 **Usar** — el dueño abre la carpeta en una conversación nueva y llama al comando (`/mes-de-posts`, `/orcamento`, `/retorno`, `/lembrete`, `/antes-de-colar`, `/conferir-skill`), revisa y envía él mismo.
6. 🤖 **Prueba del proyecto (mantenedor)** — cada pedido se ejecuta con `claude -p --model sonnet` en una carpeta vacía, con una empresa inventada, antes de publicar.

## Roadmap · Playbook · Kit

- **Roadmap:** la guía (los dolores, cómo funciona, las soluciones).
- **Playbook:** los propios pedidos en `prompts/` cumplen ese papel: cada uno es el paso a paso desde la carpeta vacía hasta la solución funcionando. No hay un `PLAYBOOK.md` aparte.
- **Kit:** la solución 4 tiene un kit listo ([kit-apareca-nas-ias](https://github.com/linnoff88-dev/kit-apareca-nas-ias)); las soluciones 1–3 todavía no tienen un kit listo para descargar: el pedido lo construye.

Gratis y abierto, de [ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-solucoes-pequena-empresa-ia).

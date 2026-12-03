# atta-skills

Skills para trabajar con [Atta](https://github.com/esneyder/atta), la colonia de agentes que toma
un issue y lo lleva hasta el merge en `develop`.

Son skills con el formato estándar (`SKILL.md` con frontmatter `name` y `description`): funcionan en
Pi / gentle-ai y en Claude Code.

## Skills

| Skill | Para qué |
|---|---|
| [`atta-ticket`](skills/atta-ticket/SKILL.md) | Convierte una conversación de planeación en un issue de GitHub que la colonia puede construir: contexto sin prescribir la implementación, 2 a 4 criterios verificables, fuera de alcance y dependencias. Nunca crea el issue sin mostrarte el borrador y nunca lo encola por su cuenta. |

## Instalar

Copia la carpeta de la skill a la carpeta de skills de tu agente.

**Pi / gentle-ai**

```bash
git clone https://github.com/esneyder/atta-skills.git
cp -R atta-skills/skills/atta-ticket ~/.pi/agent/skills/
```

**Claude Code**

```bash
cp -R atta-skills/skills/atta-ticket ~/.claude/skills/
```

En Windows, las carpetas son `%USERPROFILE%\.pi\agent\skills\` y `%USERPROFILE%\.claude\skills\`.
El agente carga la skill al iniciar una sesión nueva.

## Usar `atta-ticket`

En el repositorio donde corre Atta, pide algo como «crear ticket para atta: …». La skill:

1. aclara el resultado y qué significa «terminado» (como mucho 3 preguntas; las decisiones de
   producto te las deja a ti);
2. busca issues parecidos abiertos;
3. te muestra el título y el cuerpo con la plantilla [`assets/ticket.md`](skills/atta-ticket/assets/ticket.md);
4. con tu sí, crea el issue con `gh issue create`;
5. solo si se lo pides, le pone la label de la cola (`atta`, o `labels.queue` de `atta/config.json`):
   ese gesto es el que autoriza a la fábrica a trabajar y gastar.

Requiere [`gh`](https://cli.github.com/) autenticado con una cuenta que tenga acceso al repositorio.

## Licencia

[MIT](LICENSE).

# atta-skills

Skills para trabajar con [Atta](https://github.com/esneyder/atta), la colonia de agentes que toma
un issue y lo lleva hasta el merge en `develop`.

Son skills con el formato estándar (`SKILL.md` con frontmatter `name` y `description`): funcionan en
Pi / gentle-ai y en Claude Code.

## Skills

| Skill | Para qué |
|---|---|
| [`atta-ticket`](skills/atta-ticket/SKILL.md) | Convierte una conversación de planeación en issues de GitHub que la colonia puede construir: un ticket suelto o un plan ordenado por tandas, con contexto sin prescribir la implementación, 2 a 4 criterios verificables, fuera de alcance y dependencias (`Depende de #n`). Nunca crea issues sin mostrarte los borradores y nunca los encola por su cuenta. |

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

### Modo plan

Cuando el trabajo necesita varios PRs, el proyecto está vacío o pides «planear proyecto para atta»,
la skill arma primero un plan con [`assets/plan.md`](skills/atta-ticket/assets/plan.md):

1. mira el estado del repo; si está vacío, el primer PR es la **base** (esqueleto, un test que pasa
   y el comando de tests que usa `atta/checks.json`), y todo lo demás depende de él;
2. ordena los PRs (cada uno de 5-6 archivos como mucho y que se pueda fusionar solo) en **tandas**:
   la tanda 1 arranca ya, y cada PR va en la primera tanda después de sus dependencias;
3. te muestra el plan y luego todos los borradores; con tu sí, crea los issues en ese orden, los
   bloqueadores primero, para que cada `Depende de #n` apunte a un issue que ya existe;
4. si se lo pides, los encola todos de una vez: Atta no arranca un issue hasta que sus
   dependencias se fusionen (`atta queue` muestra «espera a #n» y `atta queue --plan` las tandas).

No hay un campo de prioridad: el orden lo dan las dependencias y, si empatan, el número de issue.

### Decisiones tomadas

Cada issue lleva una sección `## Decisiones tomadas`: dependencias nuevas con su versión, qué pasa
con los datos que ya existen (sobrescribir, conservar o fallar) y las herramientas externas con su
versión. La skill no crea el issue mientras una de esas decisiones siga abierta: cada decisión que
la fábrica no puede tomar sola termina en `needs-human`. Las notas nombran archivos concretos de
este repo; una referencia ambigua a otro repo hace que la Exploradora rechace o pregunte.

Requiere [`gh`](https://cli.github.com/) autenticado con una cuenta que tenga acceso al repositorio.

## Licencia

[MIT](LICENSE).

<img src="dg-skills-header.png" width="100%" alt="data-governance-skills">

# data-governance-skills

Colección de skills para Claude Code, Codex, Cursor, Gemini CLI, etc. enfocadas en gobierno de datos, calidad de datos y cumplimiento normativo en LATAM. Cada skill vive en su propia carpeta dentro de `skills/`, sigue el estandar abierto de Agent Skills, y funciona de forma independiente: puedes instalar solo la que necesites.

Si no sabes que es una skill: es una carpeta con un archivo `SKILL.md` (instrucciones en markdown) mas scripts y recursos de apoyo que contienen una "habilidad". Claude Code, Codex, Cursor, Gemini CLI, entre otras IAs, detectan esa carpeta y la cargan automaticamente cuando la tarea lo amerita, sin que tengas que copiar y pegar instrucciones cada vez.

## Skills disponibles

| Skill                             | Qué hace                                                                                                                                                                                    | Estado          |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| [`dq-checker`](skills/dq-checker) | Evalua un datataset contra las 9 dimensiones oficiales de calidad de datos de DMBOK2-R1 (DAMA International) y entrega un reporte tipo semaforo (verde/amarillo/rojo) mas un score general. | Disponible      |
| `ley21719-prechecker`             | Escanea un repositorio bajo la Ley 21.719 (Chile) como paso previo al diagnostico de cumplimiento.                                                                                          | En construccion |

Este repo va a seguir creciendo con nuevas skills de gobierno de datos. Si buscas algo especifico que no esta aca todavia, abre un issue.

## Instalación

**Para un proyecto específico** (recomendado si trabajas en equipo):

```bash
cd tu-proyecto

# Si trabajas con Claude Code:
mkdir -p .claude/skills
cp -r ruta/a/data-governance-skills/skills/dq-checker .claude/skills/

# Si trabajas con Codex, Cursor o Gemini CLI:
cp -r .claude/skills/dq-checker .codex/skills/
cp -r .claude/skills/dq-checker .cursor/skills/
cp -r .claude/skills/dq-checker .gemini/skills/

```

Si usas git, puedes agregar este repo como submodulo para mantenerlo actualizado:

```bash
git submodule add https://github.com/mhsilvav/data-governance-skills.git .claude/skills/data-governance-skills
```

**Para uso personal, disponible en todos tus proyectos:**

```bash
mkdir -p ~/.claude/skills
cp -r ruta/a/data-governance-skills/skills/dq-checker ~/.claude/skills/
```

Despues de copiar la carpeta, Claude Code detecta la skill automaticamente la proxima vez que le pidas algo relacionado (por ejemplo, "evalua la calidad de este CSV"). No hace falta reiniciar la sesion.

## Estructura de cada skill

```
skills/<nombre-skill>/
├── SKILL.md            # instrucciones que Claude Code lee automaticamente
├── scripts/            # codigo ejecutable (Python, etc.)
├── references/         # documentacion de apoyo, se carga solo si hace falta
└── assets/             # plantillas, archivos de configuracion de ejemplo, datos de muestra
```

## Por qué este enfoque?

La mayoría de las herramientas de gobierno de datos se venden como plataformas cerradas. Estas skills toman el camino inverso: son scripts simples, auditables, que corren localmente (los datos nunca salen de tu maquina) y que cualquier equipo técnico puede instalar, leer y modificar en minutos. No reemplazan una plataforma de cumplimiento formal, pero resuelven el primer paso, el diagnóstico, sin fricción.

## Licencia

MIT. Uso libre para fines educativos y prácticos.

## Autor

Mariano Silva - [linkedin.com/in/masilvav](https://www.linkedin.com/in/masilvav/)

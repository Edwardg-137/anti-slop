# anti-slop

[English](README.md) · [Licencia MIT](LICENSE)

anti-slop es un paquete de skills para Codex CLI que ayuda a crear y revisar imágenes, comprobar afirmaciones y desarrollar o revisar interfaces. Sirve para detectar cuándo una solución habitual está ocupando el lugar que corresponde al encargo o a la evidencia. La generación es un medio creativo y prevalecen las decisiones intencionales del encargo.

| Punto de entrada | Cuándo usarlo |
| --- | --- |
| `$anti-slop-images` | Para crear, editar, regenerar o revisar imágenes. Carga y combina `2d-art`, `animals`, `anthropomorphism`, `realism` y `sketch` según el caso. El foco de la v1 es el arte 2D. |
| `$anti-slop-answers` | Para verificar afirmaciones, corregir una respuesta o comprobar si sus conclusiones y citas tienen respaldo. Usa `research` para buscar fuentes, conciliar discrepancias y sintetizar la evidencia. |
| `$anti-slop-ui` | Para crear, revisar o modificar interfaces. Combina dirección visual, diseño adaptable, flujos, accesibilidad, sistemas de diseño, textos y movimiento. |

## Instalar en un proyecto

Usa tu copia existente o ejecuta `git clone <repository-url> anti-slop` con la URL Git de este repositorio. Desde la **raíz del proyecto de destino**, copia los tres directorios de skills en `.agents/skills`. Los ejemplos también copian la licencia y se detienen si alguna ruta del paquete ya existe.

PowerShell

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $source = 'C:\anti-slop' # Ruta a tu copia del repositorio
    $destination = '.agents/skills'
    $entries = 'anti-slop-images', 'anti-slop-answers', 'anti-slop-ui', 'anti-slop.LICENSE'
    foreach ($entry in $entries) {
        if (Test-Path -LiteralPath (Join-Path $destination $entry)) {
            throw "Ya existe $destination/$entry"
        }
    }
    New-Item -ItemType Directory -Path $destination -Force | Out-Null
    Copy-Item -LiteralPath "$source/skills/anti-slop-images", "$source/skills/anti-slop-answers", "$source/skills/anti-slop-ui" -Destination $destination -Recurse
    Copy-Item -LiteralPath "$source/LICENSE" -Destination "$destination/anti-slop.LICENSE"
}
```

Bash

```bash
(
    set -e
    source_dir="/ruta/a/anti-slop" # Ruta a tu copia del repositorio
    destination=".agents/skills"
    for entry in anti-slop-images anti-slop-answers anti-slop-ui anti-slop.LICENSE; do
        if [ -e "$destination/$entry" ] || [ -L "$destination/$entry" ]; then
            printf 'Ya existe %s\n' "$destination/$entry" >&2
            exit 1
        fi
    done
    mkdir -p "$destination"
    cp -R "$source_dir/skills/anti-slop-images" "$source_dir/skills/anti-slop-answers" "$source_dir/skills/anti-slop-ui" "$destination/"
    cp "$source_dir/LICENSE" "$destination/anti-slop.LICENSE"
)
```

Para instalar **a nivel de usuario**, usa `Join-Path $HOME '.agents/skills'` como destino en PowerShell o `"$HOME/.agents/skills"` en Bash. Elige un ámbito por proyecto para evitar entradas duplicadas. Puedes versionar la instalación en el repositorio de destino para compartirla con el equipo. Codex busca `.agents/skills` desde el directorio de trabajo hasta la raíz del repositorio. [Guía oficial de skills de Codex](https://learn.chatgpt.com/docs/build-skills)

## Usar y modificar

Inicia `codex` en el proyecto de destino y ejecuta `/skills` para comprobar que aparecen las tres entradas. Si falta una entrada recién instalada, reinicia Codex. Menciona la skill explícitamente para asegurarte de que se cargue. Codex también puede seleccionarla por contexto. Desde la versión 0.176.0 de la CLI, la lista inicial que recibe el modelo omite por defecto las descripciones, así que la selección por contexto puede variar. [Guía oficial de skills de Codex](https://learn.chatgpt.com/docs/build-skills)

```text
$anti-slop-images Revisa el peso y el gesto en este boceto de zorro. Señala dónde se entiende la postura y dónde se pierde.
$anti-slop-answers Comprueba si las fuentes sostienen la conclusión de este borrador.
$anti-slop-ui Revisa el formulario de inventario y corrige el reintento sin perder la cantidad escrita.
```

Edita las instrucciones en inglés bajo `skills/`. Mantén el nombre de cada carpeta igual al campo `name` de su `SKILL.md` y conserva las ramas junto a su punto de entrada. Para probar cambios, sincroniza las tres carpetas con la ubicación donde las instalaste después de revisar posibles ediciones locales. Conserva la licencia al redistribuir copias. [Especificación de Agent Skills](https://agentskills.io/specification)

[Guía de evaluación](evaluation/README.es.md) · [Casos repetibles en inglés](evaluation/cases.md) · [Investigación y referencias visuales](docs/references.md#español)

## Mapa de expansión

Consulta las ramas piloto de `images` y `answers`, la categoría `ui` y las fuentes y casos piloto de las próximas áreas. [Mapa de expansión de skills](docs/roadmap.es.md)

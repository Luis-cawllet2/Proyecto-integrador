# Proyecto Integrador Final – Sistema de Contraseñas (Ciberseguridad)

**Materia:** Fundamentos de Programación (AED-1285)
**Instituto:** Instituto Tecnológico de Mexicali – Tecnológico Nacional de México
**Semestre:** Agosto – Diciembre 2026

## Integrantes del equipo
- Luis Daniel Lopez Rivera
- [Nombre del compañero/a]

## Descripción del proyecto
Muchas personas usan contraseñas fáciles de adivinar. Este programa ayuda a crear contraseñas más seguras y simula cómo funciona un inicio de sesión:

- Valida que la contraseña cumpla los requisitos (mínimo 8 caracteres, una mayúscula y un número).
- Guarda la contraseña como un **hash** (SHA-256) en lugar de guardarla en texto normal.
- Simula un **login con 3 intentos**; si falla los 3, la cuenta se bloquea.

## Explicación de las funciones principales

### utilidades.py
| Función | Qué hace |
|---|---|
| `validar_contrasena(contrasena)` | Revisa los requisitos y regresa una lista con los errores encontrados. |
| `generar_hash(texto)` | Convierte el texto en un hash SHA-256 usando la librería `hashlib`. |
| `verificar_login(contrasena_ingresada, hash_guardado)` | Compara el hash de lo escrito con el hash guardado; regresa `True` o `False`. |

### main.py
Contiene el menú principal (con `while`), la creación de la contraseña (valida con `validar_contrasena` y guarda el hash con `generar_hash`) y el login con 3 intentos (usa `verificar_login`). La opción del menú se valida con `try/except`.

## Conceptos del curso que se aplican
- `input()` y `print()` con f-strings
- Estructuras selectivas: `if`, `elif`, `else` (menú y validaciones)
- Estructuras iterativas: `while` y `for`
- Estructura de datos: listas (lista de errores)
- Funciones con parámetros y retorno
- Librería: `hashlib`
- Manejo de errores: `try … except`

## Instrucciones para ejecutar
1. Instalar Python 3.12.
2. Descargar o clonar este repositorio.
3. Dejar `main.py` y `utilidades.py` en la misma carpeta.
4. Abrir la carpeta en VS Code y ejecutar:
   ```
   python main.py
   ```
5. Usar el menú: primero la opción 1 (crear contraseña) y después la opción 2 (iniciar sesión).

## Estructura del repositorio
```
proyecto-integrador-final/
├── README.md
├── main.py
├── utilidades.py
├── capturas/
├── diagramas/
│   ├── main.mermaid
│   └── utilerias.mermaid
└── prompts/
    └── prompts_utilizados.txt
```

## Video de la exposición
[Pegar aquí el enlace del video de YouTube (no listado) o Google Drive]

## Declaración de uso de IA
Declaro que he utilizado herramientas de IA para generar el esqueleto del código Junto a Claude Y Gemeni como apoyo de el esqueleto lo demas en marmaid y capturas dentro del codigo fue hecho por mi y mis compaeñeros
Promts Utilizados:
Necesito que me ayudes a hacer una libreria de utiliria para usar el mi proyecto del archivo Main y generar la libreria sin errores 

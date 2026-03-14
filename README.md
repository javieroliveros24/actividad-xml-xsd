# Validación de XML con XSD y Expresiones Regulares

**Módulo:** Lenguajes de Marcas y Sistemas de Gestión de Información  
**Actividad:** UD05 – Validación de XML con XSD y RegEx  
**Ponderación:** 13.5%

---

## Descripción

Este proyecto contiene un documento XML con datos de usuarios registrados en una aplicación web, junto con un esquema XSD que lo valida aplicando restricciones mediante expresiones regulares.

## Archivos

| Archivo | Descripción |
| `usuarios.xml` | Documento XML con 5 usuarios de ejemplo |
| `usuarios.xsd` | Esquema XSD con restricciones y expresiones regulares |
| `README.md` | Este documento explicativo |


## Estructura del XML

Cada `<usuario>` contiene los siguientes elementos:

```xml
<usuario id="U001">
    <nombreCompleto>...</nombreCompleto>
    <nombreUsuario>...</nombreUsuario>
    <email>...</email>
    <telefono>...</telefono>
    <codigoPostal>...</codigoPostal>
    <contrasena>...</contrasena>
</usuario>
```

El atributo `id` es obligatorio y sirve como identificador único.

---

## Expresiones Regulares utilizadas

### 1. `nombreUsuario`
**Patrón XSD:** `[a-z][a-z0-9_.]{2,19}`

**Explicación:**
- `[a-z]` → El primer carácter debe ser **obligatoriamente una letra minúscula**.
- `[a-z0-9_.]` → El resto de caracteres puede ser: minúsculas, dígitos, guión bajo (`_`) o punto (`.`).
- `{2,19}` → El sufijo tiene entre 2 y 19 caracteres (longitud total: 3–20 caracteres).

**Estándar de referencia:** Convenciones UNIX/Linux para nombres de usuario (también recogidas en RFC 5321 para la parte local de un email).

**Ejemplo válido:** `javieroliveros92`  
**Ejemplo inválido:** `JavierOliveros` (empieza con mayúscula)

---

### 2. `email`
**Patrón XSD:** `[a-zA-Z0-9._%+\-]+@[a-zA-Z0-9.\-]+\.[a-zA-Z]{2,6}`

**Explicación:**
- `[a-zA-Z0-9._%+\-]+` → Parte local: letras, dígitos y caracteres especiales permitidos (`.`, `_`, `%`, `+`, `-`). El `+` al final indica uno o más.
- `@` → Símbolo arroba obligatorio como separador.
- `[a-zA-Z0-9.\-]+` → Nombre del dominio (letras, dígitos, puntos y guiones).
- `\.` → Punto separador obligatorio antes del TLD.
- `[a-zA-Z]{2,6}` → Extensión del dominio (TLD): entre 2 y 6 letras (p.ej.: `com`, `es`, `org`, `info`).

**Estándar de referencia:** RFC 5321 y RFC 5322 (especificaciones de formato de correo electrónico de Internet).

**Ejemplo válido:** `javieroliveros@gmail.com`  
**Ejemplo inválido:** `javieroliveros@` (falta dominio)

---

### 3. `telefono`
**Patrón XSD:** `(\+34)?[6789][0-9]{8}`

**Explicación:**
- `(\+34)?` → Prefijo internacional de España (`+34`), **opcional**. El `?` indica 0 o 1 aparición.
- `[6789]` → El primer dígito nacional debe ser **6** (móvil), **7** (móvil/VoIP), **8** o **9** (geográfico). Son los únicos prefijos válidos en España.
- `[0-9]{8}` → Los 8 dígitos restantes (cualquier cifra del 0 al 9), completando los 9 dígitos nacionales.

**Estándar de referencia:** Plan Nacional de Numeración Telefónica de España (CNMC) y formato internacional E.164 (ITU-T).

**Ejemplo válido:** `+34612345678` o `612345678`  
**Ejemplo inválido:** `+34512345678` (prefijo 5 no válido en España)

---

### 4. `codigoPostal`
**Patrón XSD:** `(0[1-9]|[1-4][0-9]|5[0-2])[0-9]{3}`

**Explicación:**
- `(0[1-9]|[1-4][0-9]|5[0-2])` → Las **dos primeras cifras** identifican la provincia. Se permiten únicamente los valores del 01 al 52 (no existe provincia `00` ni del 53 en adelante):
  - `0[1-9]` → Provincias 01–09 (Álava, Albacete... hasta La Rioja)
  - `[1-4][0-9]` → Provincias 10–49
  - `5[0-2]` → Provincias 50–52 (Zaragoza, Ceuta y Melilla)
- `[0-9]{3}` → Los **3 últimos dígitos** del código postal (de 000 a 999).

**Estándar de referencia:** Sistema Postal Español (Correos de España) y Real Decreto 1829/1999.

**Ejemplo válido:** `41013` (Sevilla), `28001` (Madrid)  
**Ejemplo inválido:** `00100` (provincia 00 no existe), `53200` (provincia 53 no existe)

---

### 5. `contrasena`
**Patrón XSD:** `(?=.*[A-Z])(?=.*[a-z])(?=.*[0-9])(?=.*[@#$%^&*!\-_+=?])[A-Za-z0-9@#$%^&*!\-_+=?]{8,}`

**Explicación (lookaheads positivos):**
- `(?=.*[A-Z])` → **Lookahead:** debe existir al menos una letra **mayúscula** en cualquier posición.
- `(?=.*[a-z])` → **Lookahead:** debe existir al menos una letra **minúscula**.
- `(?=.*[0-9])` → **Lookahead:** debe existir al menos un **dígito**.
- `(?=.*[@#$%^&*!\-_+=?])` → **Lookahead:** debe existir al menos un **símbolo especial** del conjunto permitido.
- `[A-Za-z0-9@#$%^&*!\-_+=?]{8,}` → Los caracteres de la contraseña deben pertenecer a ese conjunto y tener **mínimo 8 caracteres**.

**Estándar de referencia:** NIST SP 800-63B (Digital Identity Guidelines) y OWASP Authentication Cheat Sheet. Ambos recomiendan un mínimo de 8 caracteres con combinación de tipos para garantizar entropía suficiente.

**Ejemplo válido:** `Javier@92xZ`  
**Ejemplo inválido:** `password123` (sin mayúscula ni símbolo)

---

## Herramientas utilizadas

- **VS Code** con la extensión *XML* de Red Hat para validar el XML contra el XSD.
- **[regex101.com](https://regex101.com)** para diseñar y probar cada expresión regular antes de incluirla en el XSD.

---

## Cómo validar en VS Code

1. Abre `usuarios.xml` en VS Code.
2. Asegúrate de que `usuarios.xsd` está en la **misma carpeta**.
3. Instala la extensión **XML** de Red Hat (`redhat.vscode-xml`).
4. VS Code validará automáticamente el XML al abrirlo. Los errores aparecen subrayados en rojo.
5. En la paleta de comandos (`Ctrl+Shift+P`) puedes ejecutar `XML: Validate current file`.

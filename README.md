# Password-checker

Herramienta web de un solo archivo que analiza la seguridad y la fortaleza de una contraseña mientras se escribe. Funciona en cualquier sistema operativo (Windows, macOS, Linux, Android, iOS) y no requiere instalación ni conexión.

**[Probar la herramienta en línea](https://laander47.github.io/Password-checker/)**

<a href="https://laander47.github.io/Password-checker/">
  <img width="1440" height="787" alt="Captura del verificador de contraseñas" src="https://github.com/user-attachments/assets/72bae469-c697-4125-b99a-34d2c7b3e996" />
</a>

## Cómo usarla

1. Descarga `PassCheck.html`.
2. Ábrelo con doble clic en tu navegador.

El análisis se hace íntegramente en tu dispositivo. La contraseña no se envía ni se guarda en ningún sitio (salvo la comprobación opcional de filtraciones, que se explica más abajo).

## Funcionalidades

### Análisis en tiempo real
- **Medidor de cinco niveles:** Muy débil, Débil, Aceptable, Fuerte y Excelente, con color según el nivel.
- **Entropía en bits** y **longitud** de la contraseña.
- **Sugerencia concreta** para mejorarla, según el problema principal detectado.
- **Patrones detectados:** muestra qué partes son predecibles, por ejemplo `palabra «Perro», año «2024»`.

### Detección de debilidades
- Palabras de diccionario y nombres comunes (español e inglés).
- Sustituciones típicas (`@` por `a`, `0` por `o`, `$` por `s`...) y mayúsculas previsibles.
- Contraseñas habituales (`123456`, `qwerty`, `password`...).
- Años y fechas numéricas (`1990`, `150388`).
- Secuencias (`abcd`, `1234`), repeticiones (`aaaa`) y recorridos de teclado (`asdfgh`).
- **Datos personales:** campo opcional donde escribes tu nombre, usuario o fecha de nacimiento. Si la contraseña los contiene, se avisa.

### Tiempo de descifrado
Estima cuánto tardaría en descifrarse en tres escenarios:

| Escenario | Velocidad supuesta |
|---|---|
| Ataque en línea | 100 intentos por segundo |
| Hash lento (tipo bcrypt) | 10 000 por segundo |
| GPU contra hash rápido | 10 000 millones por segundo |

El titular usa el peor caso (GPU).

### Lista de comprobaciones
- Al menos 12 caracteres.
- Mayúsculas y minúsculas.
- Números.
- Símbolos.
- Sin palabras, fechas ni secuencias predecibles.
- Sin datos personales (aparece solo si rellenas ese campo).

### Comprobación de filtraciones (Have I Been Pwned)
El botón **Comprobar en filtraciones** indica cuántas veces aparece la contraseña en brechas conocidas. Usa *k-anonymity*: solo se envían los 5 primeros caracteres del hash SHA-1, nunca la contraseña.

> Requiere conexión a internet y solo funciona al abrir el archivo descargado. Algunas versiones publicadas en línea bloquean las conexiones externas y mostrarán un aviso.

### Generador
- **Contraseña aleatoria:** longitud de 8 a 64 caracteres, con casillas para mayúsculas, números y símbolos. Evita caracteres confusos como `l`, `1`, `O` y `0`.
- **Frase pronunciable:** de 3 a 8 palabras, como `bufako-tesimu-lodari`, más fáciles de recordar.
- Usa `crypto.getRandomValues` (aleatoriedad segura del navegador).
- Indica los bits de aleatoriedad reales de lo generado.

### Otras utilidades
- Botón **Mostrar/Ocultar** la contraseña.
- Botón **Copiar** al portapapeles.
- **Modo claro u oscuro** automático según el sistema.
- Diseño adaptable a móvil y accesible (navegación con teclado, lectores de pantalla, respeto a "reducir movimiento").

## Limitaciones

- Los diccionarios son pequeños (unos cientos de entradas). Una palabra que no esté en la lista no se detecta, así que algunas contraseñas pueden salir mejor valoradas de lo que merecen.
- Es una estimación basada en heurísticas, no una garantía de seguridad. Para algo más riguroso, mira la librería [zxcvbn](https://github.com/dropbox/zxcvbn).

## Buenas prácticas

- Usa una contraseña distinta en cada servicio.
- Guárdalas en un gestor de contraseñas.
- Activa la verificación en dos pasos siempre que puedas.

## Estructura del código

Todo está en un único archivo HTML:

| Parte | Contenido |
|---|---|
| `<style>` | Apariencia, colores (variables CSS) y modo oscuro |
| HTML | Campos, medidor, comprobaciones y generador |
| `<script>` | Análisis (`analyze`), cálculo de tiempos (`fmt`), comprobaciones (`CH`), filtraciones y generador |

Para añadir contraseñas o palabras al diccionario, edita la variable `DICT` al inicio del script. Para añadir una regla nueva, añade una entrada al array `CH`.

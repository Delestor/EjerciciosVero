# Ejercicio: Formatear una línea de estado

## Conceptos previos

Antes de resolver el ejercicio, vamos a repasar tres conceptos importantes:

### 1. Eliminar espacios innecesarios con `trim()`

El método `trim()` devuelve un nuevo `String` sin los espacios en blanco que haya al principio y al final del texto.

```java
String texto = "   Hola mundo   ";
String textoLimpio = texto.trim();

System.out.println(textoLimpio);
// Imprime: Hola mundo
```

Ten en cuenta que `trim()` **no elimina los espacios que están entre palabras**:

```java
String nombre = "  Ana  Maria  ";
System.out.println(nombre.trim());
// Imprime: Ana  Maria
```

También es habitual guardar el resultado en una variable, porque los `String` no cambian por sí mismos:

```java
String entrada = "   claus-1   ";
String id = entrada.trim();

System.out.println(id);
// Imprime: claus-1
```

### 2. Convertir un texto a mayúsculas con `toUpperCase()`

El método `toUpperCase()` devuelve un nuevo `String` con todas las letras convertidas a mayúsculas.

```java
String texto = "hola mundo";
String textoMayusculas = texto.toUpperCase();

System.out.println(textoMayusculas);
// Imprime: HOLA MUNDO
```

También puedes usarlo directamente sobre un texto:

```java
System.out.println("claus-1".toUpperCase());
// Imprime: CLAUS-1
```

Como ocurre con `trim()`, el `String` original no se modifica. Para conservar el resultado, debes guardarlo en una variable:

```java
String id = "claus-1";
String idEnMayusculas = id.toUpperCase();

System.out.println(idEnMayusculas);
// Imprime: CLAUS-1
```

### 3. Trabajar con funciones

Hasta ahora, probablemente has escrito todo tu código dentro del método `main`. A partir de ahora, puedes organizar partes del programa en **funciones** o **métodos**, para que el código sea más claro y reutilizable.

Una función recibe datos de entrada mediante **parámetros**, realiza una tarea y puede devolver un resultado.

```java
public class Ejemplo {

    public static String saludar(String nombre) {
        return "Hola, " + nombre + "!";
    }

    public static void main(String[] args) {
        String mensaje = saludar("Claus");

        System.out.println(mensaje);
        // Imprime: Hola, Claus!
    }
}
```

En este ejemplo:

- `saludar` es el nombre de la función.
- `String nombre` es el parámetro de entrada.
- `return` devuelve el resultado al lugar desde donde se llamó a la función.
- `String` antes del nombre indica que la función devuelve un texto.

También puedes crear funciones que devuelvan números:

```java
public class Ejemplo {

    public static int duplicar(int numero) {
        return numero * 2;
    }

    public static void main(String[] args) {
        int resultado = duplicar(21);

        System.out.println(resultado);
        // Imprime: 42
    }
}
```

## Enunciado

Crea un método llamado `formatear_mensaje` que reciba tres parámetros:

1. Un identificador de tipo `String`.
2. Una descripción de la tarea de tipo `String`.
3. Un porcentaje de progreso de tipo `int`.

El método debe devolver un `String` con el siguiente formato:

```text
[IDENTIFICADOR] Descripción: porcentaje%
```

Por ejemplo, esta llamada:

```java
formatear_mensaje("claus-1", "Sorting letters", 42)
```

Debe devolver:

```text
[CLAUS-1] Sorting letters: 42%
```

### Reglas

- El identificador debe convertirse a mayúsculas.
- Los espacios innecesarios al principio y al final del identificador y de la descripción deben eliminarse.
- Si el porcentaje recibido es mayor que `100`, el método debe usar `100` como valor máximo.
- El método debe devolver el texto formateado; no debe imprimirlo directamente.

### Ejemplos

## Ejemplo 1:

```java
formatear_mensaje("claus-1", "Sorting letters", 42)
```

Resultado:

```text
[CLAUS-1] Sorting letters: 42%
```

## Ejemplo 2:

```java
formatear_mensaje("  claus-2  ", "  Downloading resources  ", 100)
```

Resultado:

```text
[CLAUS-2] Downloading resources: 100%
```

## Ejemplo 3:

```java
formatear_mensaje("claus-3", "Uploading files", 150)
```

Resultado:

```text
[CLAUS-3] Uploading files: 100%
```

### Estructura básica del método **formatear_mensaje**

```java
public static String formatear_mensaje(String id, String task, int progress) {
    // Tu código aquí
}
```

### Código de prueba

Puedes comprobar tu solución con este `main`:

```java
public class Main {

    public static String formatear_mensaje(String id, String task, int progress) {
        // Tu código aquí
    }

    public static void main(String[] args) {
        System.out.println(formatear_mensaje("claus-1", "Sorting letters", 42));
        System.out.println(formatear_mensaje("  claus-2  ", "  Downloading resources  ", 100));
        System.out.println(formatear_mensaje("claus-3", "Uploading files", 150));
    }
}
```

La salida esperada es:

```text
[CLAUS-1] Sorting letters: 42%
[CLAUS-2] Downloading resources: 100%
[CLAUS-3] Uploading files: 100%
```

# java-project-gitflow-martes

# Laboratorio: Implementación de Git Flow en GitHub Codespaces con un Proyecto Java

**Duración:** 40 minutos

**Objetivo:** Implementar el modelo de ramificación Git Flow utilizando GitHub Codespaces en línea para gestionar un proyecto Java, sin herramientas de escritorio.

## Parte 1: Crear el Repositorio en GitHub (5 minutos)

1. Inicia sesión en [GitHub](https://github.com/), con la cuenta de correo de la universidad preferentemente.
2. Crea un nuevo repositorio llamado `java-project-gitflow`.
3. Marca la casilla *Initialize this repository with a README*.
4. Escoger el template Java para la opción de `.gitignore`
5. Haz clic en *Create repository*.

Comando para verificar ramas disponibles:

```bash
git branch -a
```

## Parte 2: Crear y Configurar el Codespace (5 minutos)

1. Ve al repositorio `java-project-gitflow` en GitHub.
2. Haz clic en el botón *Code* y selecciona la pestaña *Codespaces*.
3. Haz clic en *Create Codespace on main*.
4. Espera a que se abra el entorno en línea basado en VS Code.

## Parte 3: Crear la Rama Develop (5 minutos)

Abre la terminal integrada (`Ctrl + ~`).

Crea la rama `develop` basada en `main`:

```bash
git checkout -b develop main
```

Sube la rama al repositorio remoto:

```bash
git push origin develop
```

Comando para verificar ramas:

```bash
git branch -a
```

Salida esperada:

```
* develop
  main
  remotes/origin/main
  remotes/origin/develop
```

## Parte 4: Crear una Funcionalidad (Feature) (10 minutos)

Asegúrate de estar en la rama `develop` y que el contenido local este actualizado:

```bash
git checkout develop
git pull origin develop
```

Crea la rama `feature/saludo-personalizado`:

```bash
git checkout -b feature/saludo-personalizado
```

Crea el archivo `Saludo.java`:

```java
public class Saludo {
    public String generarSaludo(String nombre) {
        return "¡Hola, " + nombre + "!";
    }
}
```

Crea el archivo `Main.java`:

```java
public class Main {
    public static void main(String[] args) {
        Saludo saludo = new Saludo();
        System.out.println(saludo.generarSaludo("Mundo"));
    }
}
```

Guarda, compila y prueba:

```bash
javac Main.java Saludo.java
java Main
```

Salida esperada:

```
¡Hola, Mundo!
```

Realiza el commit y sube los cambios:

```bash
git add .
git commit -m "Agregar saludo personalizado"
git push origin feature/saludo-personalizado
```

Crea un Pull Request (PR):

1. Ve al repositorio en GitHub.
2. Haz clic en *Pull Requests > New Pull Request*.
3. Selecciona `develop` como base y `feature/saludo-personalizado` como comparación.
4. Crea el PR y fusiónalo (Merge).
5. Elimina la rama después del merge.

Verificación de ramas tras el merge:

```bash
git branch -a
```

Salida esperada:

```
* develop
  main
  remotes/origin/main
  remotes/origin/develop
```

## Parte 5: Crear una Versión (Release) (10 minutos)

Cambia a la rama `develop` y asegúrate que el contenido local esté actualizado:

```bash
git checkout develop
git pull origin develop
```

Crea la rama `release/v1.0.0` desde `develop`:

```bash
git checkout -b release/v1.0.0
```

Realiza ajustes finales en `Main.java`, añade al final del método `main`:

```java
System.out.println("Versión 1.0.0 lista para producción.");
```

Commit y push:

```bash
git add .
git commit -m "Preparar versión 1.0.0"
git push origin release/v1.0.0
```

Pull Request (PR):

1. Fusión en `main` (producción).
2. Luego fusión en `develop` para sincronizar cambios.
3. Elimina la rama después del merge.

Comando para verificar ramas:

```bash
git branch -a
```

Salida esperada:

```
  develop
* main
  remotes/origin/main
  remotes/origin/develop
```

## Parte 6: Corrección Rápida (Hotfix) (5 minutos)

Cambia a `main` y asegúrate que el contenido local esté actualizado:

```bash
git checkout main
git pull origin main
```

Crea la rama `hotfix/arreglar-saludo` basada en `main`:

```bash
git checkout -b hotfix/arreglar-saludo
```

Corrige el error en `Saludo.java`:

```java
public String generarSaludo(String nombre) {
    if (nombre == null || nombre.isEmpty()) {
        return "¡Hola, Invitado!";
    }
    return "¡Hola, " + nombre + "!";
}
```

Guarda, commit y push:

```bash
git add .
git commit -m "Corregir error en saludo"
git push origin hotfix/arreglar-saludo
```

Pull Request (PR):

1. Fusión en `main`.
2. Fusión en `develop` para mantener ambas ramas sincronizadas.
3. Elimina la rama después del merge.

Comando para verificar ramas:

```bash
git branch -a
```

Salida esperada:

```
  develop
* main
  remotes/origin/main
  remotes/origin/develop
```

## Conclusión (5 minutos)

Revisa el historial completo:

```bash
git log --oneline --graph --decorate --all
```

Verifica etiquetas de versiones:

```bash
git tag
```

Ejecuta la versión final para confirmar que todo funciona:

```bash
javac Main.java Saludo.java
java Main
```

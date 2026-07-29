

# Loxiest

## ¿Qué es Loxiest

Un lenguaje dinámicamente tipado e interpretado, compilado y ejecutado en su propia máquina virtual.

Busca ser compatible con la implementación de Lox en C de Bob Nystrom. 

Esta implementación utiliza un recolector de basura de marcado y barrido. También admite nan-boxing como característica opcional. Si bien esto ha resultado en mejoras notables en arquitecturas x64, puede ser menos efectivo o incluso más lento en arquitecturas ARM64 como Apple Silicon.

## Instalación

Los binarios estables están disponibles en la página de [releases].

## Uso

### Ejecutar el REPL

```bash
./loxiest
```

### Ejecutar un archivo

```bash
./loxiest <filename>.lox
```

## Características

Loxiest incluye un desensamblador y una impresión de trazas de ejecución. Para habilitar estas características, sigue la guía de desarrollo y activa las características dentro del archivo `Cargo.toml` o en la línea de comandos para una ejecución única.

### Cargo.toml

edita la línea de características por defecto:

```toml
[features]
default = ["debug-trace-execution", "debug-print-code", "nan-boxing"]
```

### CLI

Para ejecutar una sola característica:

```bash
cargo run --release --features "debug-print-code" # or whatever feature
```

Para ejecutar todas las características:

```bash
cargo run --release --all-features
```

## Desarrollo

Para descargar y desarrollar en Loxiest, clona el repositorio y compílalo usando `Cargo`. Tanto Cargo como Rust se pueden instalar a través de [rustup].

Una vez descargado, navega al directorio raíz del proyecto y ejecuta:

```bash
cargo build --release
```

## Documentación

TODO. Algún día. Quizás. O lee el código.

## Notas

Los ejemplos de benchmark se copiaron del repositorio [craftinginterpreters] y están bajo la Licencia MIT.

## Licencia

Licencia MIT - Copyright (c) 2024 Abdulrazzaq Alhendi.

[releases]: https://github.com/aalhendi/loxiest/releases
[rustup]: https://rustup.rs/
[craftinginterpreters]: https://github.com/munificent/craftinginterpreters

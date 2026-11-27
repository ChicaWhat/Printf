# ft_printf

*Este proyecto ha sido creado como parte del currículo de 42 por carmegon.*

*This project has been created as part of the 42 curriculum by carmegon.*

---

## 🇪🇸 Español

---

### Descripción

ft_printf es un proyecto de 42 cuyo objetivo es reprogramar la función `printf` de la libc. El reto principal es aprender a usar **funciones variádicas** en C (`va_start`, `va_arg`, `va_end`), que permiten recibir un número variable de argumentos.

La función recorre la cadena de formato carácter a carácter: los caracteres normales se escriben tal cual y, al encontrar un `%`, se lee el especificador siguiente y se llama a la función que imprime ese tipo de dato. Al final devuelve el número total de caracteres impresos, igual que el `printf` original.

**Características principales:**
- Especificadores soportados: `%c`, `%s`, `%p`, `%d`, `%i`, `%u`, `%x`, `%X` y `%%`
- Una función por tipo de dato (`ft_print_char`, `ft_print_str`, `ft_print_nbr`, `ft_print_uns`, `ft_print_hex_top`, `ft_print_hex_bottom`, `ft_print_ptr`)
- Devuelve el número de caracteres impresos
- Se compila como librería estática `libftprintf.a`

---

### Instrucciones

**Requisitos del sistema:**
- Sistema operativo Linux o macOS
- Compilador `cc` (`gcc` o `clang`)
- `make`

**Compilación:**
```bash
git clone <url-del-repositorio>
cd Printf
make
```

**Uso en otro proyecto:**
```bash
cc -Wall -Wextra -Werror main.c libftprintf.a -o programa
./programa
```

El repositorio incluye un `main.c` de pruebas.

**Limpieza:**
```bash
make clean    # elimina objetos
make fclean   # elimina objetos y la librería
make re       # recompila desde cero
```

---

### Ejemplos de uso

```c
#include "ft_printf.h"

int	main(void)
{
	int	n;

	n = ft_printf("Hola %s, tienes %d años\n", "42", 3);
	ft_printf("Caracteres impresos: %i\n", n);
	ft_printf("Hex: %x / %X\n", 255, 255);        // ff / FF
	ft_printf("Puntero: %p\n", &n);
	ft_printf("Sin signo: %u, porcentaje: %%\n", 4294967295u);
	return (0);
}
```

---

### Recursos

**Documentación oficial:**
- `man 3 printf` — comportamiento de la función original
- `man 3 stdarg` — funciones variádicas (`va_start`, `va_arg`, `va_end`)

**Uso de Inteligencia Artificial:**
Este README se ha redactado con ayuda de IA (Claude, de Anthropic) a partir del código del proyecto.

---
---

## 🇬🇧 English

---

### Description

ft_printf is a 42 project whose goal is to recode the libc `printf` function. The main challenge is learning to use **variadic functions** in C (`va_start`, `va_arg`, `va_end`), which accept a variable number of arguments.

The function walks through the format string one character at a time: normal characters are written as they are and, when a `%` is found, the next specifier is read and the function that prints that data type is called. At the end it returns the total number of characters printed, just like the original `printf`.

**Main features:**
- Supported specifiers: `%c`, `%s`, `%p`, `%d`, `%i`, `%u`, `%x`, `%X` and `%%`
- One function per data type (`ft_print_char`, `ft_print_str`, `ft_print_nbr`, `ft_print_uns`, `ft_print_hex_top`, `ft_print_hex_bottom`, `ft_print_ptr`)
- Returns the number of characters printed
- Built as the static library `libftprintf.a`

---

### Instructions

**System requirements:**
- Linux or macOS operating system
- `cc` compiler (`gcc` or `clang`)
- `make`

**Build:**
```bash
git clone <repository-url>
cd Printf
make
```

**Using it in another project:**
```bash
cc -Wall -Wextra -Werror main.c libftprintf.a -o program
./program
```

The repository includes a test `main.c`.

**Cleanup:**
```bash
make clean    # removes object files
make fclean   # removes objects and the library
make re       # full recompile from scratch
```

---

### Usage examples

```c
#include "ft_printf.h"

int	main(void)
{
	int	n;

	n = ft_printf("Hello %s, you are %d years old\n", "42", 3);
	ft_printf("Characters printed: %i\n", n);
	ft_printf("Hex: %x / %X\n", 255, 255);        // ff / FF
	ft_printf("Pointer: %p\n", &n);
	ft_printf("Unsigned: %u, percent: %%\n", 4294967295u);
	return (0);
}
```

---

### Resources

**Official documentation:**
- `man 3 printf` — behaviour of the original function
- `man 3 stdarg` — variadic functions (`va_start`, `va_arg`, `va_end`)

**Use of Artificial Intelligence:**
This README was written with the help of AI (Claude by Anthropic), based on the project's code.

# TP3 - Modo protegido (x86, sin macros)

Ejemplo mínimo en NASM que:

- Pasa de modo real a modo protegido.
- Define 2 descriptores distintos en la GDT:
	- Código (base `0x00000000`).
	- Datos (base `0x00100000`, espacio lineal distinto al de código).
- Marca el segmento de datos como **solo lectura**.
- Intenta escribir en `DS:0` para provocar excepción.

## Archivo

- `boot_pm.asm`

## Compilar

```bash
nasm -f bin -l boot_pm.lst -o boot_pm.bin boot_pm.asm
```

## Ejecutar en QEMU + GDB

Terminal 1:

```bash
qemu-system-i386 -drive format=raw,file=boot_pm.bin -S -s -no-reboot -d int,cpu
```

Terminal 2:

```bash
gdb
```

Dentro de `gdb`:

```gdb
set disassembly-flavor intel
target remote :1234
set architecture i8086
b *0x7c00
c
```

Direcciones útiles de este build (según `boot_pm.lst`):

- `protected_mode_entry`: `0x7c1e`
- `write_test` (instrucción que debe fallar): `0x7c37`

Secuencia sugerida:

```gdb
b *0x7c1e
c
set architecture i386
info registers cs ds es fs gs ss
b *0x7c37
c
si
```

Si todo está correcto, al ejecutar el `mov dword [ds:0], 0x11223344` aparecerá la falla de protección y la VM terminará en reset/triple fault por no tener IDT/handler.

Luego:

```gdb
set architecture i386
info registers cs ds es fs gs ss
```

Deberías observar:

- `CS = 0x0008` (selector del descriptor de código, índice 1 en GDT).
- `DS/ES/FS/GS/SS = 0x0010` (selector del descriptor de datos, índice 2 en GDT).

## ¿Qué pasa al escribir en segmento de datos read-only?

El `mov dword [ds:0], 0x11223344` intenta escribir en un segmento de datos con atributo de solo lectura (`access = 0x90`), por lo que la CPU genera **#GP (General Protection Fault)**.

Como este ejemplo no instala IDT ni handler de excepción, lo esperado es:

1. #GP
2. Falla al despachar la excepción (sin handler válido)
3. Doble/triple fault
4. Reset de CPU (QEMU suele reiniciar o detenerse con `-no-reboot`)

Eso coincide con el teórico: en modo protegido, violaciones de permisos de segmento disparan excepciones de protección.

## ¿Por qué esos valores en registros de segmento?

En modo protegido los registros de segmento cargan **selectores**, no direcciones base directas.

Formato selector: `Index:TI:RPL`.

- `0x08 = 0000 1000b` → índice 1, TI=0 (GDT), RPL=0.
- `0x10 = 0001 0000b` → índice 2, TI=0 (GDT), RPL=0.

La base/límite/permisos se toman del descriptor apuntado por ese índice en la GDT.


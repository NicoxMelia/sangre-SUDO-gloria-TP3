---
title: TP N°3

---

# TP N°3
**Team Members:**
* Melia, Nicolás Osvaldo.
* Mottura, Baltasar.
* Tonini, Ciro Facundo.
---
## Desafío: UEFI y coreboot
> ¿Qué es UEFI? ¿cómo puedo usarlo? Mencionar además una función a la que podría llamar usando esa dinámica.  

### ¿Qué es?
Es la interfaz de firmware moderna que conecta el hardware de una computadora con su sistema operativo. Reemplaza al antiguo BIOS, ofreciendo un inicio más rápido, soporte para discos de gran capacidad (GPT) y funciones de seguridad avanzadas como el Secure Boot.
### ¿Cómo usarlo?
A nivel usuario: Accediendo a su menú de configuración (teclas F2/Del) para gestionar el hardware y el orden de arranque.

A nivel programador: Mediante el desarrollo de aplicaciones UEFI (archivos .efi) que se ejecutan directamente en el entorno de pre-arranque, permitiendo crear cargadores de sistema o herramientas de diagnóstico.
### Función de ejemplo: GetTime
Una función típica que se puede llamar bajo esta dinámica es GetTime.

* Propósito: Permite que el sistema operativo o una aplicación UEFI consulte la hora y fecha actuales directamente desde el reloj de tiempo real (RTC) del hardware.

* Contexto: Pertenece a los Runtime Services, lo que significa que sigue estando disponible incluso después de que el sistema operativo ha tomado el control del equipo.

> Mencionar casos de bugs de UEFI que puedan ser explotados.

### Casos de Bugs y Vulnerabilidades en UEFI
Las vulnerabilidades en UEFI son especialmente peligrosas porque permiten ejecutar código antes de que el sistema operativo se cargue, logrando persistencia casi invisible.

#### LogoFAIL 
Descubierto recientemente, este bug explota las librerías que UEFI usa para mostrar el logo del fabricante al encender la PC. Al reemplazar la imagen del logo por una maliciosa, se puede ejecutar código durante el arranque, saltándose el Secure Boot.

#### BlackLotus (Bootkit)
Es un malware que explota una vulnerabilidad conocida (CVE-2022-21894) para desactivar las protecciones de UEFI. Permite que atacantes instalen un "bootkit" que sobrevive incluso si formateás el disco rígido.

#### Buffer Overflows en Servicios de Red
Muchos firmwares UEFI incluyen stacks de red (como protocolos HTTP o PXE) para permitir el arranque desde internet. Errores de memoria en estos servicios permiten ataques remotos antes de que el antivirus del sistema operativo siquiera exista.

#### Vulnerabilidades en SMM (System Management Mode)
El SMM es un modo de operación de la CPU con privilegios altísimos. Bugs de "desbordamiento" en los manejadores de interrupciones de UEFI permiten a un atacante escalar privilegios y tomar control total del hardware.

> ¿Qué es Converged Security and Management Engine (CSME) y el Intel Management Engine BIOS Extension (Intel MEBx)?

---

### ¿Qué es Converged Security and Management Engine?

El CSME es un subsistema de seguridad y gestión integrado directamente en los chipsets modernos de Intel (a partir de la plataforma Intel 300 Series). Es esencialmente un microcontrolador independiente que opera de forma autónoma respecto a la CPU principal, con su propio firmware, memoria y sistema operativo interno (basado en MINIX 3).

#### Funciones:
* Arranque seguro del firmware: Verifica la integridad del BIOS/UEFI antes de que arranque el sistema operativo.

* Gestión de claves criptográficas: Almacena y protege claves usadas por tecnologías como Intel PTT (Platform Trust Technology), equivalente a un TPM por software.

* Intel AMT (Active Management Technology): Permite administración remota del equipo, incluso apagado o sin sistema operativo.

* Intel Boot Guard: Protege contra modificaciones maliciosas del firmware.

* DRM y protección de contenido: Soporta tecnologías como Intel Protected Audio Video Path (PAVP).

### ¿Qué es Intel Management Engine BIOS Extension?

El Intel MEBx es una interfaz de configuración del firmware (similar al BIOS Setup) que permite al usuario o administrador configurar las funciones del ME/CSME antes de que arranque el sistema operativo.

#### Funciones:

* Intel AMT: Activar/Desactivar la gestión remota, configurar red, TLS, acceso KVM (teclado/video/ratón remoto).

* Contraseña del ME: Establecer credenciales de acceso al subsistema (por defecto suele ser admin).

* Modo de operación del ME: Normal, Sin funciones de gestión, Deshabilitado temporalmente.

* Network Access State: Si AMT puede acceder a la red en ausencia del SO.

* Provisionamiento: Configurar el equipo para integrarse con un servidor de gestión empresarial (como Intel EMA o SCCM con AMT).

> ¿Qué es coreboot? ¿Qué productos lo incorporan? ¿Cuáles son las ventajas de su utilización?

#### ¿Qué es coreboot?
Es un proyecto de software libre y de código abierto diseñado para reemplazar el firmware propietario (BIOS/UEFI) de las computadoras. Su filosofía es realizar solo la inicialización mínima necesaria del hardware para luego ceder el control a un "payload" (como GRUB o SeaBIOS) que cargue el sistema operativo.

#### ¿Qué productos lo incorporan?
Aunque no es el estándar en PCs comerciales masivas, es fundamental en:

* **Chromebooks:** Casi todas las laptops de Google lo utilizan como base por su seguridad y rapidez.

* **Servidores y hardware especializado:** Empresas como System76, Purism (laptops Librem) y Star Labs lo integran de fábrica.

* **Hardware de red:** Muchos routers y firewalls de código abierto (como los de PC Engines).

#### Ventajas de su utilización
* **Velocidad extrema:** Al eliminar procesos innecesarios del firmware tradicional, reduce drásticamente el tiempo de arranque.

* **Seguridad y transparencia:** Al ser código abierto, la comunidad puede auditarlo en busca de "puertas traseras" o bugs, algo imposible en UEFI propietario.

* **Personalización:** Permite elegir exactamente qué funciones querés que tenga el arranque de tu máquina.

* **Longevidad:** Puede extender la vida útil de hardware antiguo al proporcionar soporte de firmware moderno que el fabricante original ya no ofrece.


## Desafio: Linker

> ¿Que es un linker? ¿que hace? 

Un linker (o enlazador) es una herramienta de desarrollo que toma uno o más archivos de objeto generados por el ensamblador o compilador y los combina para crear un único archivo ejecutable o una imagen binaria.
Sus funciones principales incluyen:
* **Combinar secciones:** Agrupa secciones similares de diferentes archivos (como el código en `.text` o los datos en `.data`) en un solo bloque coherente.
* **Resolución de símbolos:** Conecta las referencias a funciones o variables con sus direcciones de memoria reales.
* **Determinación de la estructura final:** Define la disposición exacta de los datos y el código dentro del archivo de salida, siguiendo las reglas establecidas en un script de linkeo.

> ¿Que es la dirección que aparece en el script del linker? ¿Porqué es necesaria ?

En el script del linker (archivo `.ld`), la dirección que aparece (comúnmente representada como `.` o el valor asignado antes de las secciones) es el contador de ubicación (location counter).
En el ejemplo del material, se establece específicamente en `0x7c00`.

**¿Por qué es necesaria?**
Esta dirección es fundamental por las siguientes razones:
* **Carga del BIOS:** En la arquitectura `x86`, el BIOS busca el sector de arranque y lo carga específicamente en la dirección de memoria física `0x7c00`.
* **Cálculo de direcciones relativas:** El linker necesita saber en qué parte de la memoria estará el programa para calcular correctamente las direcciones de memoria de las etiquetas y variables (como `msg` en el ejemplo).
* **Garantizar la ejecución:** Si el código se linkeara para una dirección distinta a donde realmente se carga, cualquier salto (`jmp`) o referencia a memoria fallaría, ya que el procesador buscaría los datos en el lugar equivocado.

![image](https://hackmd.io/_uploads/S1mKtAo6-g.png)
![image](https://hackmd.io/_uploads/S1YqtRsTZe.png)


## objdump vs hd

``` sh!
baltasar@baltasar-IdeaPad-5-14ITL05:~/Documents/protected-mode-sdc/01HelloWorld$ ls -l main.*
file main.img
-rwxrwxr-x 1 baltasar baltasar  512 Apr 26 14:27 main.img
-rw-rw-r-- 1 baltasar baltasar 2064 Apr 26 14:27 main.o
-rw-rw-r-- 1 baltasar baltasar  160 Apr 26 14:27 main.S
main.img: DOS/MBR boot sector
baltasar@baltasar-IdeaPad-5-14ITL05:~/Documents/protected-mode-sdc/01HelloWorld$ objdump -D -b binary -mi386 --adjust-vma=0x7c00 main.img | head -n 40

main.img:     file format binary


Disassembly of section .data:

00007c00 <.data>:
    7c00:       be 0f 7c b4 0e          mov    $0xeb47c0f,%esi
    7c05:       ac                      lods   %ds:(%esi),%al
    7c06:       08 c0                   or     %al,%al
    7c08:       74 04                   je     0x7c0e
    7c0a:       cd 10                   int    $0x10
    7c0c:       eb f7                   jmp    0x7c05
    7c0e:       f4                      hlt
    7c0f:       68 65 6c 6c 6f          push   $0x6f6c6c65
    7c14:       20 77 6f                and    %dh,0x6f(%edi)
    7c17:       72 6c                   jb     0x7c85
    7c19:       64 00 66 2e             add    %ah,%fs:0x2e(%esi)
    7c1d:       0f 1f 84 00 00 00 00    nopl   0x0(%eax,%eax,1)
    7c24:       00 
    7c25:       66 2e 0f 1f 84 00 00    nopw   %cs:0x0(%eax,%eax,1)
    7c2c:       00 00 00 
    7c2f:       66 2e 0f 1f 84 00 00    nopw   %cs:0x0(%eax,%eax,1)
    7c36:       00 00 00 
    7c39:       66 2e 0f 1f 84 00 00    nopw   %cs:0x0(%eax,%eax,1)
    7c40:       00 00 00 
    7c43:       66 2e 0f 1f 84 00 00    nopw   %cs:0x0(%eax,%eax,1)
    7c4a:       00 00 00 
    7c4d:       66 2e 0f 1f 84 00 00    nopw   %cs:0x0(%eax,%eax,1)
    7c54:       00 00 00 
    7c57:       66 2e 0f 1f 84 00 00    nopw   %cs:0x0(%eax,%eax,1)
    7c5e:       00 00 00 
    7c61:       66 2e 0f 1f 84 00 00    nopw   %cs:0x0(%eax,%eax,1)
    7c68:       00 00 00 
    7c6b:       66 2e 0f 1f 84 00 00    nopw   %cs:0x0(%eax,%eax,1)
    7c72:       00 00 00 
    7c75:       66 2e 0f 1f 84 00 00    nopw   %cs:0x0(%eax,%eax,1)
    7c7c:       00 00 00 
    7c7f:       66 2e 0f 1f 84 00 00    nopw   %cs:0x0(%eax,%eax,1)
    7c86:       00 00 00 
    
    
```
``` sh!
baltasar@baltasar-IdeaPad-5-14ITL05:~/Documents/protected-mode-sdc/01HelloWorld$ hd main.img | head -n 10
00000000  be 0f 7c b4 0e ac 08 c0  74 04 cd 10 eb f7 f4 68  |..|.....t......h|
00000010  65 6c 6c 6f 20 77 6f 72  6c 64 00 66 2e 0f 1f 84  |ello world.f....|
00000020  00 00 00 00 00 66 2e 0f  1f 84 00 00 00 00 00 66  |.....f.........f|
00000030  2e 0f 1f 84 00 00 00 00  00 66 2e 0f 1f 84 00 00  |.........f......|
00000040  00 00 00 66 2e 0f 1f 84  00 00 00 00 00 66 2e 0f  |...f.........f..|
00000050  1f 84 00 00 00 00 00 66  2e 0f 1f 84 00 00 00 00  |.......f........|
00000060  00 66 2e 0f 1f 84 00 00  00 00 00 66 2e 0f 1f 84  |.f.........f....|
00000070  00 00 00 00 00 66 2e 0f  1f 84 00 00 00 00 00 66  |.....f.........f|
00000080  2e 0f 1f 84 00 00 00 00  00 66 2e 0f 1f 84 00 00  |.........f......|
00000090  00 00 00 66 2e 0f 1f 84  00 00 00 00 00 66 2e 0f  |...f.........f..|
```

> Compare la salida de objdump con hd, verifique donde fue colocado el programa dentro de la imagen. 

**Comparación entre hd y objdump**

Al analizar el archivo binario plano (`main.img`), obtenemos dos perspectivas del mismo código dependiendo de la herramienta que utilicemos: la perspectiva de almacenamiento y la perspectiva de ejecución.

**La perspectiva de almacenamiento (Disco) con hd (hexdump):**
* El comando `hd` expone la estructura física y estática del archivo tal cual está guardado en el medio de almacenamiento. Nos muestra los bytes crudos a partir del offset físico `0x0000` (el inicio exacto del archivo). Al observar esta salida, podemos auditar la estructura final de nuestro sector de arranque:

* **Ubicación del programa:** Verificamos que el código ensamblado y los datos (como la cadena `"hello world"`) fueron colocados exactamente al principio del archivo (desde el offset `0x0000`).

* **Relleno espacial:** Se evidencia el espacio de relleno insertado por el linker para completar el tamaño sectorial.

* **Firma MBR:** Comprobamos que el archivo termina rigurosamente con los bytes mágicos `55 AA` ubicados en los offsets `0x01FE` y `0x01FF` (los bytes `511` y `512`), validándolo como un sector de arranque.

**La perspectiva de ejecución (Memoria RAM) con objdump:**
* Al utilizar objdump con la directiva `--adjust-vma=0x7c00`, abandonamos la visión del disco y simulamos la perspectiva del procesador en tiempo de ejecución. Nos muestra cómo la CPU interpretará esos mismos bytes una vez que la BIOS los cargue en la RAM.

* **Mapeo de memoria:** Gracias a `--adjust-vma=0x7c00`, alineamos la salida del desensamblador con el comportamiento real de la BIOS. El primer byte, que `hd` mostraba en el offset estático `0x0000` del archivo, `objdump` confirma que será el primer byte en ejecutarse en la dirección física de memoria `0x7c00`.

* **Resolución de direcciones:** Esta vista confirma por qué era necesario el script del linker. Al simular el desplazamiento en memoria, podemos constatar que cualquier referencia a memoria (saltos condicionales, llamadas a variables) calculará sus direcciones absolutas basándose en `0x7c00`, evitando así errores de segmentación al ejecutarse en bare metal.

Al comparar ambas salidas, verificamos que el programa fue colocado al inicio físico de la imagen (offset `0x0000`, visible con `hd`), pero está diseñado (linkeado) para ser cargado y ejecutado en la dirección de memoria virtual 0x7c00 (visible con `objdump`)

![image](https://hackmd.io/_uploads/r1KAO-np-x.png)
## Desafío Modo Protegido

### Código fuente (`boot_pm.asm`)

```nasm
org 0x7C00
bits 16

start:
    cli
    xor ax, ax
    mov ds, ax
    mov ss, ax
    mov sp, 0x7C00

    lgdt [gdt_descriptor]

    mov eax, cr0
    or eax, 0x1
    mov cr0, eax

    jmp 0x08:protected_mode_entry

bits 32
protected_mode_entry:
    mov ax, 0x10
    mov ds, ax
    mov es, ax
    mov fs, ax
    mov gs, ax
    mov ss, ax
    mov esp, 0x00090000

read_test:
    mov eax, [ds:0]

write_test:
    mov dword [ds:0], 0x11223344

halt:
    hlt
    jmp halt

align 8
gdt_start:
    dq 0x0000000000000000       ; descriptor nulo obligatorio

    ; Descriptor de CÓDIGO — base 0x00000000, límite 4 GB, exec/read, ring 0
    dw 0xFFFF                   ; limit[15:0]
    dw 0x0000                   ; base[15:0]
    db 0x00                     ; base[23:16]
    db 10011010b                ; P=1, DPL=0, S=1, Type=1010 (exec/read)
    db 11001111b                ; G=1, D/B=1, limit[19:16]=0xF
    db 0x00                     ; base[31:24]

    ; Descriptor de DATOS — base 0x00100000, límite 4 GB, solo lectura, ring 0
    dw 0xFFFF                   ; limit[15:0]
    dw 0x0000                   ; base[15:0]
    db 0x10                     ; base[23:16] = 0x10 → base = 0x00100000
    db 10010000b                ; P=1, DPL=0, S=1, Type=0000 (read-only data)
    db 11001111b                ; G=1, D/B=1, limit[19:16]=0xF
    db 0x00                     ; base[31:24]

gdt_end:

gdt_descriptor:
    dw gdt_end - gdt_start - 1
    dd gdt_start

times 510 - ($ - $$) db 0
dw 0xAA55
```

---

### ¿Cómo sería un programa que tenga dos descriptores de memoria diferentes, uno para cada segmento (código y datos) en espacios de memoria diferenciados?

El código anterior implementa esto. La GDT contiene tres entradas:

| Índice | Selector | Uso    | Base         | Límite       | Permisos        |
|--------|----------|--------|--------------|--------------|-----------------|
| 0      | —        | Nulo   | —            | —            | —               |
| 1      | `0x08`   | Código | `0x00000000` | `0xFFFFFFFF` | Ejecutar/Leer   |
| 2      | `0x10`   | Datos  | `0x00100000` | `0xFFFFFFFF` | Solo lectura    |

El espacio de código parte de la dirección física `0x00000000`, mientras que el espacio de datos parte de `0x00100000` (1 MB). Un acceso `DS:0` corresponde entonces a la dirección física `0x00100000 + 0 = 0x00100000`, completamente distinta de la base del segmento de código. Los descriptores se diferencian por sus bytes de base en la GDT y los registros de segmento se cargan con el selector correspondiente (`CS = 0x08`, `DS/ES/FS/GS/SS = 0x10`).

---

## ¿Qué pasa al escribir en segmento de datos read-only?

El `mov dword [ds:0], 0x11223344` intenta escribir en un segmento de datos con atributo de solo lectura (`access = 0x90`), por lo que la CPU genera **#GP (General Protection Fault)**.

Como este ejemplo no instala IDT ni handler de excepción, lo esperado es:

1. #GP
2. Falla al despachar la excepción (sin handler válido)
3. Doble/triple fault
4. Reset de CPU (QEMU suele reiniciar o detenerse con `-no-reboot`)

Eso coincide con el teórico: en modo protegido, violaciones de permisos de segmento disparan excepciones de protección.

**¿Qué debería suceder a continuación?**

Según el teórico, ante un `#GP` la CPU busca el controlador en la IDT (entrada 13). Como este programa no instala ninguna IDT ni ningún handler:

1. La CPU intenta despachar `#GP` → no hay handler válido → genera **`#DF` (Double Fault)**.
2. Tampoco hay handler para `#DF` → **Triple Fault**.
3. El Triple Fault provoca un **reset de CPU**. QEMU con la opción `-no-reboot` detiene la VM en lugar de reiniciar, lo que evidencia el fallo.

**Verificación con GDB:**

```
# Terminal 1
qemu-system-i386 -drive format=raw,file=boot_pm.bin -S -s -no-reboot -d int,cpu

# Terminal 2
gdb
  set disassembly-flavor intel
  target remote :1234
  set architecture i8086
  b *0x7c00
  c
  b *0x7c1e          ; protected_mode_entry (dirección aproximada, verificar con objdump)
  c
  set architecture i386
  info registers cs ds es fs gs ss
  b *0x7c37          ; instrucción write_test (dirección aproximada, verificar con objdump)
  c
  si                 ; ejecutar el mov — aquí dispara #GP y la VM se detiene/resetea
```

Al ejecutar el `si` sobre la instrucción de escritura, QEMU reporta la interrupción 13 (#GP) en su log `-d int` y la VM termina en triple fault. GDB pierde la conexión, confirmando el reset de CPU.

---

### En modo protegido, ¿con qué valor se cargan los registros de segmento? ¿Por qué?

En modo protegido los registros de segmento **no se cargan con direcciones base directas** (como ocurre en modo real). Se cargan con **selectores de 16 bits**.

En este programa:

| Registro        | Valor  | Decodificación                             |
|-----------------|--------|--------------------------------------------|
| `CS`            | `0x08` | `0000 1000b` → índice 1, TI=0 (GDT), RPL=0 |
| `DS/ES/FS/GS/SS`| `0x10` | `0001 0000b` → índice 2, TI=0 (GDT), RPL=0 |

**¿Por qué es así?**

Porque en modo protegido la CPU debe poder aplicar protección de memoria por segmento (límites, permisos, niveles de privilegio). El selector actúa como un índice hacia el descriptor en la GDT, que contiene la base, el límite y los atributos reales del segmento. La CPU carga internamente esos campos en la parte **oculta (caché)** del registro de segmento y los utiliza en cada acceso a memoria para:

- Calcular la dirección lineal: `base_descriptor + desplazamiento`.
- Verificar que el desplazamiento no supera el límite del segmento.
- Controlar que el tipo de acceso (lectura/escritura/ejecución) esté permitido por el descriptor.

De esta manera el modelo de segmentación de modo protegido separa lo que el programador especifica (el selector) de los atributos de protección real que solo el kernel (ring 0) puede definir en la GDT.


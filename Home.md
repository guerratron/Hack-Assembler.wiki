
> -----------------------------------------------------------------------------------------------------  
> [![HackAssembler logo](https://github.com/user-attachments/assets/783500d0-d0b7-494a-a5e8-967ca5ede91d "Página Github HackAssembler")](http://guerratron.github.io/HackAssembler "Página HackAssembler")  
> '**HackAssembler**' (Lua LÖVE Program) - Ensamblador de archivos ".asm" de tipo "HACK". Siguiendo un curso en https://www.nand2tetris.org/course.  
> Author:  Juan José Guerra Haba - <dinertron@gmail.com> - Julio, 2024  
> Web:     https://guerratron.github.io/ , https://grtron.es  
> License: Free BSD. & Open GPL v.3. Keep credit, please.  
> Idea Original: **[GuerraTron24](https://guerratron.github.io/)**  
> Versión: 1.0.0  
> Proyect:    Hack-Assembler Lua-Löve      Package: /               Entry-Point: main.lua  
> 
> ----------------------------------------------------------------------------------------------------  

# ![favicon.png](https://github.com/user-attachments/assets/783500d0-d0b7-494a-a5e8-967ca5ede91d) Hack-Assembler API v1.0 <span class="small">by [GuerraTron-24][authorEmail]</span>

## ⚙️ INFO:
Ensamblador en **lenguage máquina HACK-ASM**, tanto de forma *mnemónica* (simbólica) como *binaria*, es un Ensamblador de archivos **.asm** de tipo **HACK** con una interfaz <abbr title="Read-Eval-Print-Loop">mini-REPL</abbr>.

Esta app convierte código **HACK-ASM** a binario **HACK-BIN** (con formato de *texto plano*) para poder reproducirse en la máquina virtual **"Hack Computer"**.

Digamos que es el **contenedor** para el ensamblador, ya que además puede realizar otras tareas (y más que se integrarán en futuras versiones) como para considerarse una herramienta con **múltiples usos**.

La app permite parsear un archivo *'\*.asm'* (con mnemónicos Hack) y convertirlo a *'\*.hack'* (binario en texto) todo ello de forma visualmente atractiva.

También permite la comparación del binario optenido con un segundo archivo *'\*.hack'* mostrando los resultados en la zona de mensajes inferior.

Tiene otros añadidos como <del>información in-situ de cada **bit transformado**, visualización de la tabla de **mapeo de la memoria**, otras tablas informativas sobre los principales campos y operaciones permitidas en la **ALU**, .. además como extra</del> poder obtener un código *ASM* final mucho más limpio y puro donde se sustituyen valores de **variables y labels** por sus referencias directas en el mapa de memoria. 

<p class="alert big green"><i>"Espero que esta herramienta pueda servir de ayuda a otros programadores como lo ha sido para mí, para el parseo de archivos <b>asm pequeños va de lujo !</b>­"</i> <sub> by GuerraTron24</sub></p>

<p class="alert bigger orange">ATENCIÓN: Debido a la naturaleza <b>OOP</b> la app consume bastantes recursos del ordenador (RAM) para parsear y mostrar todos los datos visualmente, también en parte por la utilización de los text-area como campos duplicados de líneas de archivo. <br />
Pero es INCREÍBLEMENTE RÁPIDA en el análisis de archivos medianamente grandes, por ejemplo con el archivo Pong.asm (500 Kb, 28377 líneas) la visualización y comparación así como el guardado de archivos de salvado ha sido INSTANTÁNEA, pero el consumo del programa en memoria ha resultado en unos "12 Mb". 
<br />
Por eso, <b>Hay que tener precaución</b> al utilizarlo en dispositivos con muy pocos recursos.</p>


## 📋  ANTECEDENTES:
 HackAssembler: Este es el resultado del completí­simo curso [NAND2Tetris] donde terminas construyendo, de forma ideal, un *PC* partiendo de los elementos más básicos como son las puertas lógicas **Nand** hasta elementos más complicados como estructuras de registros y memorias, ALU, .. hasta llegar a un **<abbr title="Virtual Computer">mini-VC</abbr>** con todo el *hardware* simulado mediante *software*.

Precí­samente este ensamblador es la práctica del tema *'6. Assembler'* donde instan a construir tu propio ensamblador para lenguage máquina *ASM-HACK-BIN* escrito en un lenguage de tu elección.
En este caso he elegido el lenguage **LUA** (utilizando el *framework* **LÖVE**), aunque también he creado otra versión más visual en **javascript** (pero infinitamente más lenta).

<p class="alert green">Esta versión se ha basado en otra anterior orientada a navegadores web codificada en javascript "HackAssembler.js v1.0.1".</p>


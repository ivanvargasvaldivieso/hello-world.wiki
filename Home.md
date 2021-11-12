# Notas

<aside>
👇 List of dependencies, install before following this tutorial.

**$ sudo apt-get install autoconf automake autotools-dev curl device-tree-compiler libmpc-devlibmpfr-dev libgmp-dev gawk build-essential bison flex texinfo gperf libtool patchutilsbc zlib1g-dev**

</aside>

# How it works 🔎

For this tutorial we are going to use the riscv-tools from the lowRISC version, this is because the Lagarto core was tested using this version of riscv. In the future, we are going to update this tutorial for a newer version of the riscv-tools

# Compile Spike and the RISCV tools

For this version of RISCV, Spike simulator is contained in the same proyect of the riscv-tools but for the newer versions it is required to clone both the riscv-sim(spike) and the riscv-tools.

```jsx
~/Documentos$ 
**mkdir cic-riscv-training**

~/Documentos$ 
**cd cic-riscv-training**

~/Documentos/cic-riscv-training$ 
**git clone https://github.com/lowRISC/lowrisc-chip.git --branch=untether-v0.2**

~/Documentos/cic-riscv-training$ 
**cd lowrisc-chip/**

~/Documentos/cic-riscv-training$ 
**mkdir tools**

~/Documentos/cic-riscv-training$ 
**export RISCV=$PWD/tools**

~/Documentos/cic-riscv-training$ 
**cd lowrisc-chip/riscv-tools/**

~/Documentos/cic-riscv-training/lowrisc-chip$ 
**git submodule update --init riscv-tools/**
```

If we did it correctly we are going to observe something like this:

```jsx
Submodule 'riscv-tools' (https://github.com/lowRISC/riscv-tools.git) registered for path 'riscv-tools' 
Cloning into 'riscv-tools'... 
remote: Enumerating objects: 1470, done. 
remote: Total 1470 (delta 0), reused 0 (delta 0), pack-reused 1470 
Receiving objects: 100% (1470/1470), 328.39 KiB | 0 bytes/s, done. 
Resolving deltas: 100% (768/768), done. 
Submodule path 'riscv-tools': checked out 'e747f1500658ab7f765e3f697023753fa400431a'
```

Update the submodules inside the riscv-tools.

```jsx
~/Documentos/cic-riscv-training/lowrisc-chip$ 
**cd riscv-tools/**

~/Documentos/cic-riscv-training/lowrisc-chip/riscv-tools$  
**git submodule update --init –recursive**
```

Define the root where you want to install the tools and assign the addres to the variable RISCV, for example:

```jsx
~/Documentos/cic-riscv-training/lowrisc-chip/riscv-tools$  
**cd ../..** 
 
~/Documentos/cic-riscv-training$  
**mkdir tools** 

~/Documentos/cic-riscv-training$  
**export RISCV=$PWD/tools**
```

Compile the tools using the [build.sh](http://build.sh) script.

```jsx
~/Documentos/cic-riscv-training$  
**cd lowrisc-chip/riscv-tools/** 

~/Documentos/cic-riscv-training/lowrisc-chip/riscv-tools$  
**./build.sh --prefix=$RISCV**
```

Run spike to check the correct installation path and compilation.

```jsx
~/Documents/cic-riscv-training/lowrisc-chip/riscv-tools$  
**cd ../..** 
 
~/Documents/cic-riscv-training$  
**cd tools/** 

~/Documents/cic-riscv-training/tools$  
**./bin/spike**
```

We have to obtain the next output.

```jsx
usage: spike [host options] <target program> [target options] 
Host Options: 
  -p <n>             Simulate <n> processors [default 1] 
  -m <n>             Provide <n> MiB of target memory [default 4096] 
  -d                 Interactive debug mode 
  -g                 Track histogram of PCs 
  -l                 Generate a log of execution 
  -h                 Print this help message 
  --isa=<name>       RISC-V ISA string [default RV64IMAFDC] 
  --ic=<S>:<W>:<B>   Instantiate a cache model with S sets, 
  --dc=<S>:<W>:<B>     W ways, and B-byte blocks (with S and 
  --l2=<S>:<W>:<B>     B both powers of 2). 
  --extension=<name> Specify RoCC Extension 
  --extlib=<name>    Shared library to load
```

# Compile and execute a RISCV program with spike

The first step is to create a folder for our programs and add the RISCV compiler to the path of our system.

```jsx
~/Documents/cic-riscv-training$
**export PATH="$RISCV/bin:$PATH"**

~/Documents/cic-riscv-training$ 
**mkdir apps**
```

## Hello World

Write the program you want to execute, in this case hello world:

```jsx
~/Documents/cic-riscv-training$ 
**vim apps/hello.c**

```

```jsx
#include <stdio.h>
int main(void) { 
  printf("Helloworld!\n"); 
  return 0; 
}
```

Compile the program

```jsx
~/Documents/cic-riscv-training$ 
**riscv64-unknown-elf-gcc -o apps/hello.exe apps/hello.c**
```

Execute the program using spike and the proxy kernel.

```jsx
~/Documents/cic-riscv-training$ 
**spike pk apps/hello.exe** 

Helloworld!
```

## Example 2. A program which receibes a number and decides if it is positive or negative

The difference of this program and the hello world is that this program also receibes information from the keyboard.

```jsx
#include <stdio.h>
 
void main()
{
    int num;
 
    printf("Enter a number: \n");
    scanf("%d", &num);
    if (num > 0)
        printf("%d is a positive number \n", num);
    else if (num < 0)
        printf("%d is a negative number \n", num);
    else
        printf("0 is neither positive nor negative\n");
}
```

# Boot Linux in Spike

Compile BusyBox

```jsx
~/Documents/cic-riscv-training/tools$ **cd busybox-1.21.1/**
~/Documents/cic-riscv-training/tools/busybox-1.21.1$ **make**
```

Execute booting

```jsx
~/Documents/cic-riscv-training/tools/busybox-1.21.1$ **../bin/spike +disk=root.bin bbl vmlinux**
```

Apagar el sistema.

<aside>
💡 It is very important to turn off the system, otherwise, it won't boot again.

</aside>

```jsx
# **poweroff**  
The system is going down NOW! 
Sent SIGTERM to all processes 
Terminated 
Sent SIGKILL to all processes 
Requesting system poweroff 
[    5.090000] reboot: Power down
```

⚠ **Note**: If you modify any of the table's properties, you'll need to adjust the above formulas accordingly. 

# Compile and execute a RISCV program in bare metal

```jsx

```
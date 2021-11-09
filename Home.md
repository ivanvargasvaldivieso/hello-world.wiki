# Notas

<aside>
👇 List of dependencies, install before following this tutorial.

**$ sudo apt-get install autoconf automake autotools-dev curl device-tree-compiler libmpc-devlibmpfr-dev libgmp-dev gawk build-essential bison flex texinfo gperf libtool patchutilsbc zlib1g-dev**

</aside>

# How it works 🔎

For this tutorial we are going to use the riscv-tools from the lowRISC version, this is because the Lagarto core was tested using this version of riscv. In the future, we are going to update this tutorial for a newer version of the riscv-tools

## Compile Spike and the RISCV tools

For this version of RISCV, Spike simulator is contained in the same proyect of the riscv-tools but for the newer versions it is required to clone both the riscv-sim(spike) and the riscv-tools.

```jsx
~/Documentos$ mkdir cic-riscv-training
~/Documentos$ cd cic-riscv-training
~/Documentos/cic-riscv-training$ git clone https://github.com/lowRISC/lowrisc-chip.git --branch=untether-v0.2
~/Documentos/cic-riscv-training$ cd lowrisc-chip/
~/Documentos/cic-riscv-training$ mkdir tools
~/Documentos/cic-riscv-training$ export RISCV=$PWD/tools
~/Documentos/cic-riscv-training$ cd lowrisc-chip/riscv-tools/
~/Documentos/cic-riscv-training/lowrisc-chip$ git submodule update --init riscv-tools/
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

## **Final Grade**

This formula takes late policies into consideration. It also accounts for any tardiness that's been excused.

```jsx
`prop("Grade") - prop("Days Late") * prop("Late Penalty") * 100 * toNumber(not prop("Excused"))`
```

## **Class Grade**

This formula calculates points per assignment. The sum is your grade in the class.

```jsx
`prop("Final Grade") * prop("Weighting")`
```

⚠ **Note**: If you modify any of the table's properties, you'll need to adjust the above formulas accordingly.

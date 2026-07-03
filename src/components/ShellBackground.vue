<script setup lang="ts"></script>

<template>
  <tdiv id="background" class="noselect"></tdiv>
</template>

<style scoped>
#background {
  filter: blur(0.08rem);
  z-index: -999;
}
</style>

<script lang="ts">
export default {
  name: 'ShellBackground',
}

const lines = [
  'gcc -Wall -Wextra -o main -std=c90 main.c',
  'cmake .. -GNinja -DCMAKE_BUILD_TYPE=Debug',
  'go build',
  'cargo build',
  'g++ -ffreestanding -m32 -o main -fno-exceptions -fno-rtti main.cc',
  'fasm main.s',
  'llc -filetype=obj -o source.o a.bc',
  'sudo nixos-rebuild switch --flake /etc/nixos/ --show-trace',
  'nvim hello.c',
]

function shuffle(array: string[]) {
  for (let i = array.length - 1; i > 0; i--) {
    const j: number = Math.floor(Math.random() * (i + 1))
    const line_i = array[i]!
    const line_j = array[j]!
    array[j] = line_i
    array[i] = line_j
  }
}

function appendLines() {
  const uniqueLines = [...lines]
  shuffle(uniqueLines)
  if (Math.random() < 0.1) {
    uniqueLines.unshift('# this message is kinda rare')
  }
  uniqueLines.push('# hello, I am aceinetx!')

  const background = document.querySelector('#background')
  if (background == null) return

  uniqueLines.forEach((line, index) => {
    setTimeout(
      () => {
        const p = document.createElement('p')
        p.textContent = `linux :: ~ > ${line}`
        background.appendChild(p)
      },
      (500 + Math.floor(Math.random() % 2000)) * index,
    )
  })
}

document.addEventListener('DOMContentLoaded', function () {
  appendLines()
})
</script>

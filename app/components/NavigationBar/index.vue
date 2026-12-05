<template>
  <header class="z-50 sticky top-0 w-full bg-card border-b border-rule">
    <div class="h-16 w-full max-w-335 mx-auto flex items-center justify-between px-6">
      <div class="flex items-center gap-3">
        <span class="inline-block h-4.5 w-4.5 bg-accent" />
        <span class="font-mono text-ink text-[13px]">ROSALINO@FLORES:~$</span>
        <span class="hidden xs:inline-block font-mono text-muted text-xs">~/portfolio</span>
      </div>

      <div class="flex items-center gap-4 md:gap-8">
        <nav class="hidden md:flex items-center">
          <ul class="flex items-center gap-6 text-muted text-[13px] font-medium font-mono uppercase">
            <li>
              <a href="#projects" class="text-muted hover:text-ink transition-color duration-200 ease-in-out">Projects</a>
            </li>
            <li>
              <a href="#skills" class="text-muted hover:text-ink transition-color duration-200 ease-in-out">Skills</a>
            </li>
            <li>
              <a href="#contact" class="text-muted hover:text-ink transition-color duration-200 ease-in-out">Contact</a>
            </li>
          </ul>
        </nav>

        <button 
          type="button" 
          class="h-9.5 w-9.5 grid place-items-center text-ink border border-rule hover:border-accent rounded-lg cursor-pointer transition-colors"
          aria-label="Switch to light mode"
          @click="toggleDarkMode"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="icon icon-tabler icons-tabler-outline icon-tabler-sun">
            <path stroke="none" d="M0 0h24v24H0z" fill="none" />
            <path d="M8 12a4 4 0 1 0 8 0a4 4 0 1 0 -8 0" />
            <path d="M3 12h1m8 -9v1m8 8h1m-9 8v1m-6.4 -15.4l.7 .7m12.1 -.7l-.7 .7m0 11.4l.7 .7m-12.1 -.7l-.7 .7" />
          </svg>
        </button>

        <button 
          type="button" 
          class="h-9.5 w-9.5 grid md:hidden place-items-center text-ink border border-rule hover:border-accent rounded-lg cursor-pointer transition-colors"
          @click="toggle"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="icon icon-tabler icons-tabler-outline icon-tabler-menu-2">
            <path stroke="none" d="M0 0h24v24H0z" fill="none" />
            <path d="M4 6l16 0" />
            <path d="M4 12l16 0" />
            <path d="M4 18l16 0" />
          </svg>
        </button>
      </div>

      <!-- Overlay -->
      <Teleport to="body">
        <Transition name="fade">
          <div 
            v-if="isShown" 
            class="z-10 fixed inset-0" 
            @click="() => isShown = false"
          />
        </Transition>
      </Teleport>

      <Transition name="slide">
        <div 
          v-if="isShown"
          class="z-20 block md:hidden absolute top-16 inset-x-0 px-6 py-4 bg-card border-y border-rule"
        >
          <nav>
            <ul class="flex flex-col items-start gap-6 text-muted text-[13px] font-medium font-mono uppercase">
              <li>
                <a href="#projects" class="text-muted hover:text-ink transition-color duration-200 ease-in-out">Projects</a>
              </li>
              <li>
                <a href="#skills" class="text-muted hover:text-ink transition-color duration-200 ease-in-out">Skills</a>
              </li>
              <li>
                <a href="#contact" class="text-muted hover:text-ink transition-color duration-200 ease-in-out">Contact</a>
              </li>
            </ul>
          </nav>
        </div>
      </Transition>

      <!-- <div class="flex items-center gap-2 rounded-full border border-ink px-4 py-2 font-mono">
        <span class="inline-block w-2 h-2 rounded-full bg-accent" />
        <span class="uppercase text-ink text-xs">
          Open to roles & contracts
        </span>
      </div> -->
    </div>
  </header>
</template>

<script setup lang="ts">
const colorMode = useColorMode()
const isShown = ref(false)

const toggle = () => {
  isShown.value = !isShown.value
}

const toggleDarkMode = () => {
  colorMode.preference = colorMode.value === 'dark' ? 'light' : 'dark'
}
</script>

<style scoped>
.fade-enter-active, .fade-leave-active { transition: opacity 0.2s; }
.fade-enter-from, .fade-leave-to { opacity: 0; }
.slide-enter-active, .slide-leave-active { transition: transform 0.25s, opacity 0.25s; }
.slide-enter-from, .slide-leave-to { transform: translateY(-8px); opacity: 0; }
</style>

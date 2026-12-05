<template>
  <section class="relative py-24 h-full overflow-hidden">
    <div class="z-0 absolute inset-0 bg-grid mask-fade" />
    <HeroAccentGlow class="z-10 absolute top-0 left-[80%] -translate-x-1/2 -translate-y-1/2 w-[clamp(280px,70vw,840px)] h-auto" />

    <div class="relative z-10 max-w-335 w-full mx-auto px-6">
      <div class="flex items-center justify-between">
        <span class="uppercase text-[13px] text-accent font-medium">A - About</span>
        <span class="uppercase text-xs text-muted tracking-wide">Last commit &centerdot; 2 days ago</span>
      </div>

      <h1 class="my-12 text-hero-heading leading-[92%] tracking-[-4%]">
        <span class="font-medium text-ink">I build software</span> <br>
        <span class="text-accent">you can rely on.</span>
      </h1>

      <div class="flex flex-col lg:flex-row items-start justify-between gap-12">
        <p class="text-ink text-lg lg:text-xl w-full md:w-130 font-inter leading-[150%] tracking-[-0.5%]">
          Software engineer based in Cebu, Philippines. I build APIs, web apps and mobile apps,
          from the database to the interface. Seven years of shipping production software,
          including open-source work.
        </p>

        <HeroCodeCard />
      </div>
    </div>
  </section>
</template>

<template>
  <svg
    class="accent-glow"
    viewBox="0 0 840 840"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
    aria-hidden="true"
  >
    <g class="glow" opacity="0.1" filter="url(#accent-glow-blur)">
      <circle cx="420" cy="420" r="260" fill="#3DDC97" />
    </g>
    <defs>
      <filter
        id="accent-glow-blur"
        x="0"
        y="0"
        width="840"
        height="840"
        filterUnits="userSpaceOnUse"
        color-interpolation-filters="sRGB"
      >
        <feFlood flood-opacity="0" result="BackgroundImageFix" />
        <feBlend mode="normal" in="SourceGraphic" in2="BackgroundImageFix" result="shape" />
        <feGaussianBlur stdDeviation="80" result="effect1_foregroundBlur" />
      </filter>
    </defs>
  </svg>
</template>

<style scoped>
.accent-glow {
  width: 840px;
  max-width: 100%;
  height: auto;
  pointer-events: none;
}

.glow {
  transform-box: fill-box;
  transform-origin: center;
  animation: pulse 6s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 0.1; transform: scale(1); }
  50%      { opacity: 0.3; transform: scale(1.1); }
}

@media (prefers-reduced-motion: reduce) {
  .glow { animation: none; }
}
</style>
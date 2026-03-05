<template>
  <div class="slidev-layout three-cols-header">
    <div class="col-header">
      <slot /><!-- default slot for header -->
      <slot name="header" />
    </div>
    <div class="grid grid-cols-3 gap-6 mt-6">
      <div class="col-left">
        <slot name="left" />
      </div>
      <div class="col-middle">
        <slot name="middle" />
      </div>
      <div class="col-right">
        <slot name="right" />
      </div>
    </div>
  </div>
</template>

<style scoped>
.slidev-layout.three-cols-header {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
}
</style>
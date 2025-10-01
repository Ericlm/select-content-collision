<script setup lang="ts">
import { useForwardProps, type SelectContentProps } from 'reka-ui'
import { Select } from 'reka-ui/namespaced'

const props = defineProps<SelectContentProps>()

const forwarded = useForwardProps(props)
</script>

<template>
  <Select.Portal>
    <Select.Content
      ref="content"
      v-bind="forwarded"
      class="bg-pink-500"
    >
      <Select.ScrollUpButton />

      <Select.Viewport
        class="w-full"
      >
        <slot />
      </Select.Viewport>

      <Select.ScrollDownButton />
    </Select.Content>
  </Select.Portal>
</template>

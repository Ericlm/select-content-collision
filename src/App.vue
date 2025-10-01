<script setup lang="ts">
import { SelectRoot, SelectTrigger } from 'reka-ui';
import SelectContent from './SelectContent.vue';

</script>

<template>
  <div class="flex flex-col gap-y-8">
    <SelectRoot>
      <SelectTrigger>
        Trigger popper
      </SelectTrigger>

      <SelectContent position="popper">
        Lorem ipsum dolor sit amet consectetur adipisicing elit. Nisi, quo.
      </SelectContent>
    </SelectRoot>

    <SelectRoot>
      <SelectTrigger>
        Trigger item aligned
      </SelectTrigger>

      <SelectContent position="item-aligned">
        Lorem ipsum dolor sit amet consectetur adipisicing elit. Nisi, quo.
      </SelectContent>
    </SelectRoot>
  </div>
</template>

<style scoped></style>

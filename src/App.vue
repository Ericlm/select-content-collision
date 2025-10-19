<script setup lang="ts">
import { SelectItem, SelectRoot, SelectTrigger } from 'reka-ui';
import SelectContent from './SelectContent.vue';

</script>

<template>
  <div class="flex flex-col gap-y-8">
    <SelectRoot default-open>
      <SelectTrigger class="bg-blue-500 self-center">
        Trigger centered
      </SelectTrigger>

      <SelectContent position="popper">
        <SelectItem  value="12">
          Small text
        </SelectItem>
      </SelectContent>
    </SelectRoot>

    <SelectRoot default-open>
      <SelectTrigger class="bg-green-500">
        Trigger wide
      </SelectTrigger>

      <SelectContent position="popper">
        <SelectItem  value="10">
          Lorem ipsum dolor sit amet consectetur adipisicing elit. Nisi, quo.
        </SelectItem>
      </SelectContent>
    </SelectRoot>

    <SelectRoot default-open>
      <SelectTrigger class="bg-purple-300">
        Trigger wide but with collision padding set to 0
      </SelectTrigger>

      <SelectContent position="popper" :collision-padding="0">
        <SelectItem value="8">
          Lorem ipsum dolor sit amet consectetur adipisicing elit. Nisi, quo.
        </SelectItem>
      </SelectContent>
    </SelectRoot>
  </div>
</template>

<style scoped></style>

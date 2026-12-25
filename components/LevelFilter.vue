<script setup lang="ts">
import { computed, inject, watch, Ref } from '@nuxtjs/composition-api';
import type { Filters, FilterOptions } from '~/types';

const filters: Ref<Filters> = inject('filters')!;
const filterOptions: Ref<FilterOptions> = inject('filterOptions')!;

const currentLevelFilterOptions = computed(() => (
  filters.value.useInternalLevel
    ? filterOptions.value.internalLevels
    : filterOptions.value.levels
));

// Sync Level Filter
watch(() => filters.value.minLevelValue, () => {
  if (filters.value.syncLevelValue) {
    filters.value.maxLevelValue = filters.value.minLevelValue;
  }
});
watch(() => filters.value.maxLevelValue, () => {
  if (filters.value.syncLevelValue) {
    filters.value.minLevelValue = filters.value.maxLevelValue;
  }
});
watch(() => filters.value.syncLevelValue, () => {
  if (filters.value.syncLevelValue) {
    const levelValue = filters.value.minLevelValue ?? filters.value.maxLevelValue;
    filters.value.minLevelValue = levelValue;
    filters.value.maxLevelValue = levelValue;
  }
}, { immediate: true });
</script>

<template>
  <v-col
    v-if="filterOptions.levels != null"
    cols="12"
    md="6"
    class="d-flex align-end"
  >
    <div class="d-flex flex-grow-1 align-end" style="min-width: 0;">
      <v-select
        v-model="filters.minLevelValue"
        :items="currentLevelFilterOptions"
        prepend-icon="mdi-numeric-9-plus-box-multiple-outline"
        :label="filters.useInternalLevel ? $t('term.minInternalLevel') : $t('term.minLevel')"
        :placeholder="currentLevelFilterOptions?.at(0)?.text ?? '?'"
        persistent-placeholder
        clearable
      />
    </div>
    <div class="d-flex flex-grow-0 align-center px-2 align-self-stretch">
      <v-btn
        icon
        :color="!filters.syncLevelValue ? null : 'accent'"
        @click="
          filters.syncLevelValue = !filters.syncLevelValue || null;
          $gtag('event', 'LevelFilterSyncToggled', { gameCode, eventSource: 'SheetFilter' });
        "
      >
        <v-icon size="2.0em">
          {{ !filters.syncLevelValue ? 'mdi-link-off' : 'mdi-link' }}
        </v-icon>
      </v-btn>
    </div>
    <div class="d-flex flex-grow-1 align-end" style="min-width: 0;">
      <v-select
        v-model="filters.maxLevelValue"
        :items="currentLevelFilterOptions"
        :label="filters.useInternalLevel ? $t('term.maxInternalLevel') : $t('term.maxLevel')"
        :placeholder="currentLevelFilterOptions?.at(-1)?.text ?? '?'"
        persistent-placeholder
        clearable
      />
    </div>
    <div
      v-if="filterOptions.internalLevels != null && filterOptions.internalLevels.length !== 0"
      class="d-flex flex-grow-0 align-center pl-4 align-self-stretch"
    >
      <v-tooltip top>
        <template #activator="{ on }">
          <v-btn
            icon
            :color="!filters.useInternalLevel ? null : 'accent'"
            @click="
              filters.useInternalLevel = !filters.useInternalLevel || null;
              // eslint-disable-next-line max-len
              $gtag('event', 'InternalLevelFilterToggled', { gameCode, eventSource: 'SheetFilter' });
            "
            v-on="on"
          >
            <v-icon size="2.4em">
              <!-- eslint-disable-next-line max-len -->
              {{ !filters.useInternalLevel ? 'mdi-closed-caption-outline' : 'mdi-closed-caption' }}
            </v-icon>
          </v-btn>
        </template>
        <span v-text="$t('sfc.SheetFilter.useInternalLevel')" />
      </v-tooltip>
    </div>
  </v-col>
</template>

<script setup lang="ts">
import type { PropType } from 'vue';
import { computed, inject, watch, Ref } from '@nuxtjs/composition-api';
import useGtag from '~/composables/useGtag';
import useGameInfo from '~/composables/useGameInfo';
import type { Filters, FilterOptions } from '~/types';

const props = defineProps({
  minLevelValue: { type: Number as PropType<number | null>, default: null },
  maxLevelValue: { type: Number as PropType<number | null>, default: null },
  syncLevelValue: { type: Boolean as PropType<boolean | null>, default: null },
});
// eslint-disable-next-line no-spaced-func, func-call-spacing
const emit = defineEmits<{
  (event: 'update:minLevelValue', value: number | null): void;
  (event: 'update:maxLevelValue', value: number | null): void;
  (event: 'update:syncLevelValue', value: boolean | null): void;
}>();

const gtag = useGtag();
const { gameCode } = useGameInfo();

const filters: Ref<Filters> = inject('filters')!;
const filterOptions: Ref<FilterOptions> = inject('filterOptions')!;

const currentLevelFilterOptions = computed(() => (
  filters.value.useInternalLevel
    ? filterOptions.value.internalLevels
    : filterOptions.value.levels
));

// Sync Level Filter
watch(() => props.minLevelValue, () => {
  if (props.syncLevelValue) {
    emit('update:maxLevelValue', props.minLevelValue);
  }
});
watch(() => props.maxLevelValue, () => {
  if (props.syncLevelValue) {
    emit('update:minLevelValue', props.maxLevelValue);
  }
});
watch(() => props.syncLevelValue, () => {
  if (props.syncLevelValue) {
    const levelValue = props.minLevelValue ?? props.maxLevelValue;
    emit('update:minLevelValue', levelValue);
    emit('update:maxLevelValue', levelValue);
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
        :value="props.minLevelValue"
        prepend-icon="mdi-numeric-9-plus-box-multiple-outline"
        :items="currentLevelFilterOptions"
        :label="filters.useInternalLevel ? $t('term.minInternalLevel') : $t('term.minLevel')"
        :placeholder="currentLevelFilterOptions?.at(0)?.text ?? '?'"
        persistent-placeholder
        @input="emit('update:minLevelValue', $event)"
      />
    </div>
    <div class="d-flex flex-grow-0 align-center px-2 align-self-stretch">
      <v-btn
        icon
        :color="!syncLevelValue ? null : 'accent'"
        @click="
          emit('update:syncLevelValue', !syncLevelValue || null);
          gtag('event', 'LevelFilterSyncToggled', { gameCode, eventSource: 'SheetFilter' });
        "
      >
        <v-icon size="2.0em">
          {{ !syncLevelValue ? 'mdi-link-off' : 'mdi-link' }}
        </v-icon>
      </v-btn>
    </div>
    <div class="d-flex flex-grow-1 align-end" style="min-width: 0;">
      <v-select
        :value="props.maxLevelValue"
        :items="currentLevelFilterOptions"
        :label="filters.useInternalLevel ? $t('term.maxInternalLevel') : $t('term.maxLevel')"
        :placeholder="currentLevelFilterOptions?.at(-1)?.text ?? '?'"
        persistent-placeholder
        clearable
        @input="emit('update:maxLevelValue', $event)"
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
              gtag('event', 'InternalLevelFilterToggled', { gameCode, eventSource: 'SheetFilter' });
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

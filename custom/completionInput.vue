<template>
  <div
    class="af-text-complete-input flex gap-2 w-full px-2.5 text-sm leading-5 bg-surface text-text border border-border-control rounded-default shadow-control transition-colors"
    :class="[
      column.type === 'text' ? 'min-h-14.5 py-2' : 'py-1.5',
      isFocused
        ? 'ring-[3px] ring-ring border-primary'
        : 'hover:border-border-control-hover',
    ]"
    @focusin="isFocused = true"
    @focusout="isFocused = false"
  >
    <SuggestionInput
      ref="suggestionInputRef"
      class="flex-1 min-w-0 border-0!"
      v-model="currentValue"
      :type="column.type"
      :completionRequest="complete"
      :debounceTime="meta.debounceTime"
      @completion-approved="handleCompletionApproved"
    />
    <!-- the actions take one line of text so the field keeps the height of AFCL Input -->
    <div class="af-text-complete-actions flex items-center h-5 shrink-0">
      <Tooltip v-if="isUntouched || (!currentValue.trim() && !isFocused)">
        <Button
          variant="ghost"
          size="sm"
          iconOnly
          class="w-5 h-5"
          @click.stop="handleFocus"
          @mousedown.prevent
        >
          <IconSparkles />
        </Button>
        <template #tooltip>
          {{ $t('Start completion') }}
        </template>
      </Tooltip>

      <Spinner v-else-if="isLoading" class="w-4 h-4" />
      <Tooltip v-else-if="isFocused">
        <Button
          variant="ghost"
          size="sm"
          class="h-5 px-0.5"
          @click.stop="approveCompletion"
          @mousedown.prevent
        >
          <kbd class="inline-flex items-center h-[18px] px-[5px] rounded-sm border border-border-control bg-surface text-text-muted font-mono text-[11px] font-normal leading-none">
            {{ buttonText }}
          </kbd>
        </Button>
        <template #tooltip>
          {{ $t(tooltipText) }}
        </template>
      </Tooltip>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, watch, Ref, computed, defineAsyncComponent } from 'vue';
import { callAdminForthApi } from '@/utils';
import { AdminForthColumnCommon } from '@/types/Common';
import { Button, Spinner, Tooltip } from '@/afcl';
import { IconSparkles } from '@iconify-prerendered/vue-lucide';


const SuggestionInput = defineAsyncComponent(async () => {
  const { default: SuggestionInput } = await import('vue-suggestion-input');
  await import('vue-suggestion-input/dist/style.css');
  return SuggestionInput;
});

const props = defineProps<{
  column: AdminForthColumnCommon,
  record: any,
  meta: any,
}>();

const emit = defineEmits([
  'update:value',
]);
const approveCompletionValue:string='Tab';
const approveNextWordValue:string='Ctrl →'
const isLoading = ref<boolean>(false);
const isUntouched = ref<boolean>(true);
const isFocused = ref<boolean>(false);
const currentValue: Ref<string> = ref('');
const suggestionInputRef = ref<InstanceType<typeof SuggestionInput> | null>(null);
const buttonText = ref<string>(approveCompletionValue);

const tooltipText = computed(() => 
  buttonText.value === approveCompletionValue ? 'Approve completion' : 'Approve next word'
);

function handleCompletionApproved(type: 'all' | 'word') {
  if(buttonText.value === approveCompletionValue && type === 'all') {
    buttonText.value = approveNextWordValue;
  } else if (buttonText.value === approveNextWordValue && type === 'word') {
    buttonText.value = approveCompletionValue;
  }
}

onMounted(() => {
  const value = props.record[props.column.name] || '';
  currentValue.value = value;
  if (value.trim()) {
    isUntouched.value = false;
  }
});

watch(() => currentValue.value, (value) => {
  emit('update:value', value);
});

watch(() => props.record, (value) => {
  const val = value[props.column.name] || '';
  currentValue.value = val;
  if (val.trim()) {
    isUntouched.value = false;
  }
});

async function complete(textBeforeCursor: string) {
  isLoading.value = true;
  isUntouched.value = false;
  const res = await callAdminForthApi({
      path: `/plugin/${props.meta.pluginInstanceId}/doComplete`,
      method: 'POST',
      body: {
        record: {...props.record, [props.column.name]: textBeforeCursor},
      },
  });

  isLoading.value = false;
  
  return res.completion;
}

const approveCompletion = async () => {
  if (suggestionInputRef.value) {
    if( buttonText.value === approveCompletionValue) {
      await suggestionInputRef.value.approveCompletion('all');
    } else {
      await suggestionInputRef.value.approveCompletion('word');
    }
  }
  buttonText.value === approveCompletionValue ? buttonText.value = approveNextWordValue : buttonText.value = approveCompletionValue;
}

function handleFocus() {
  if (suggestionInputRef.value) {
    const editor = suggestionInputRef.value.$el.querySelector('.ql-editor');
    if (editor) {
      editor.focus();
    }
  }
}

</script>

<style>
@reference "@/index.css";

/* Quill sets its own font and line height, the field uses the ones of AFCL Input */
.af-text-complete-input .ql-container {
  font: inherit;
}

.af-text-complete-input .ql-editor {
  line-height: inherit;
}

.af-text-complete-input .ql-editor.ql-blank::before {
  @apply text-text-faint;
}

.af-text-complete-input .ql-container .ql-editor [completer] {
  @apply not-italic text-text-faint;
}
</style>

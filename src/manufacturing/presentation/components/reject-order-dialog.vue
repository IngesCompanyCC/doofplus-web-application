<script setup>
import {computed, ref, watch} from "vue";
import {useI18n} from "vue-i18n";
import {useToast} from "primevue/usetoast";
import useManufacturingStore from "../../application/manufacturing.store.js";

/**
 * Dialog that rejects a planned production order with its reason (US57).
 * The confirm button stays disabled until a reason is written; an error of the platform is shown in the dialog
 * and the order keeps its status.
 */
const visible = defineModel('visible', { type: Boolean, default: false });
const props = defineProps({
  /** Production order to reject. */
  order: { type: Object, default: null }
});
const emit = defineEmits(['rejected']);

const { t } = useI18n();
const toast = useToast();
const store = useManufacturingStore();

const reason = ref('');
/** Whether the request to the platform is running. */
const sending = ref(false);
/** Message of the platform when the rejection failed. */
const failure = ref('');
const canConfirm = computed(() => !!reason.value.trim() && !sending.value);

/** Starts with an empty reason each time the dialog opens. */
watch(visible, open => {
  if (!open) return;
  reason.value = '';
  failure.value = '';
});

/** Rejects the order and closes the dialog, or shows why the platform refused it. */
const confirm = () => {
  if (!props.order || !canConfirm.value) return;
  sending.value = true;
  failure.value = '';
  store.rejectOrder(props.order.id, reason.value)
    .then(message => {
      if (message === null) {
        toast.add({ severity: 'success', summary: t('manufacturing.orders.reject-done', { code: props.order.code }), life: 2500 });
        emit('rejected', props.order.code);
        visible.value = false;
      } else {
        failure.value = message || t('manufacturing.orders.reject-error');
      }
    })
    .finally(() => sending.value = false);
};
</script>

<template>
  <pv-dialog v-model:visible="visible" modal :header="t('manufacturing.orders.reject-title', { code: order?.code ?? '' })"
             :style="{ width: '520px' }" :breakpoints="{ '640px': 'calc(100vw - 32px)' }"
             aria-describedby="reject-order-text">
    <form class="flex flex-column gap-3 pt-1" novalidate @submit.prevent="confirm">
      <p id="reject-order-text" class="muted">{{ t('manufacturing.orders.reject-text') }}</p>
      <div class="field">
        <label for="reject-order-reason">{{ t('manufacturing.orders.rejection-reason') }} *</label>
        <pv-textarea id="reject-order-reason" v-model="reason" rows="3" fluid aria-required="true"
                     :aria-invalid="!!failure" :aria-describedby="failure ? 'reject-order-error' : undefined"/>
      </div>
      <div v-if="failure" id="reject-order-error" class="alert" role="alert">
        <i class="pi pi-exclamation-triangle" aria-hidden="true"></i>
        <span>{{ failure }}</span>
      </div>
      <div class="actions">
        <pv-button type="button" :label="t('shell.cancel')" severity="secondary" outlined @click="visible = false"/>
        <pv-button type="submit" :label="t('manufacturing.orders.reject-confirm')" severity="danger"
                   :disabled="!canConfirm" :loading="sending"/>
      </div>
    </form>
  </pv-dialog>
</template>

<style scoped>
.field {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.field label {
  font-weight: 600;
}

.actions {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-top: 8px;
}
</style>

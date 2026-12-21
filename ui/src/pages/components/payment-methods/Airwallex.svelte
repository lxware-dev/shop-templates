<script lang="ts">
  import type { PaymentInitiateResponse } from '@halo-dev/api-client';
  import i18n from '../../../i18n';

  let { paymentResponse }: { paymentResponse: PaymentInitiateResponse } = $props();

  let responseType = $derived(paymentResponse.payload?.responseType);
  let airwallex = $derived(paymentResponse.payload?.payload?.airwallex);
</script>

{#if airwallex}
  {#if responseType === 'REDIRECT_URL'}
    <div class="shop-redirect-container">
      <a href={airwallex.checkoutUrl} target="_blank" class="shop-redirect-link">
        {$i18n.t('paymentMethods.redirectToProvider', {
          provider: $i18n.t('common.providers.airwallex'),
        })}
      </a>
      <p class="shop-redirect-tip">{$i18n.t('common.redirectTip')}</p>
    </div>
  {:else}
    <div>{$i18n.t('paymentMethods.airwallexUnavailable')}</div>
  {/if}
{:else}
  <div>{$i18n.t('paymentMethods.airwallexUnavailable')}</div>
{/if}

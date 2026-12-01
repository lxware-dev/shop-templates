<svelte:options
  customElement={{
    tag: 'shop-buy-box',
    shadow: 'none',
    props: {
      id: { reflect: true, type: 'Number', attribute: 'id' },
      csrfToken: { reflect: true, type: 'String', attribute: 'csrftoken' },
    },
  }}
/>

<script lang="ts">
  import {
    type ProductResponse,
    type ProductVariantResponse,
    type SpecDefinitionPayload,
    type SpecValuePayload,
    type SubscriptionProductResponse,
    ProductResponseProductTypeEnum,
  } from '@halo-dev/api-client';
  import { createQuery, QueryClient } from '@tanstack/svelte-query';
  import ky from 'ky';
  import MingcuteAddLine from '~icons/mingcute/add-line?raw';
  import MingcuteMinimizeLine from '~icons/mingcute/minimize-line?raw';
  import { formatPrice } from '../utils/price';
  import { fade } from 'svelte/transition';
  import SpecButton from './SpecButton.svelte';
  import SubscriptionBuyBox from './SubscriptionBuyBox.svelte';
  import i18n from '../i18n';

  let { id, csrfToken }: { id: number; csrfToken: string } = $props();

  // 自定义元素仅在浏览器端渲染，window 必然存在
  const currentUrl = window.location.href;

  const queryClient = new QueryClient();

  const productQuery = createQuery(
    () => ({
      queryKey: ['shop:product', id],
      queryFn: async () => {
        return await ky
          .get<ProductResponse>(
            `/apis/uc.api.ecommerce.halo.run/v1alpha1/products/${id}?includeVariants=true`
          )
          .json();
      },
    }),
    () => queryClient
  );

  const isSubscription = $derived(
    productQuery.data?.productType === ProductResponseProductTypeEnum.Subscription
  );

  const subscriptionQuery = createQuery(
    () => ({
      queryKey: ['shop:subscription-product', id],
      queryFn: async () => {
        return await ky
          .get<SubscriptionProductResponse>(
            `/apis/uc.api.ecommerce.halo.run/v1alpha1/subscription-products/${id}`
          )
          .json();
      },
      enabled: isSubscription,
    }),
    () => queryClient
  );

  interface ContactInformation {
    label: string;
    type: 'LINK' | 'IMAGE';
    icon?: string;
    linkLabel?: string;
    linkUrl?: string;
    image?: string;
    imageHref?: string;
    help?: string;
  }

  const shopConfigQuery = createQuery(
    () => ({
      queryKey: ['shop:config'],
      queryFn: async () => {
        return await ky
          .get<{
            inquiryRedirectUrl?: string;
            contacts?: ContactInformation[];
          }>('/apis/uc.api.ecommerce.halo.run/v1alpha1/ecommerceconfigs/shop')
          .json();
      },
    }),
    () => queryClient
  );

  // `defaultValue` was added to the UC product response later than this
  // component. Keep it optional so a bundle built from this source still
  // works against an older Halo backend (where it is simply absent).
  type SpecDefinitionWithDefault = SpecDefinitionPayload & {
    defaultValue?: string;
  };

  let variants = $derived(productQuery.data?.productVariants || []);
  let hasPriceRange = $derived(
    (productQuery.data?.minPrice ?? 0) !== (productQuery.data?.maxPrice ?? 0)
  );
  let specDefinitions = $derived(
    ((productQuery.data?.specDefinition || []) as SpecDefinitionWithDefault[]).filter(
      (spec) => spec.usedForSku
    )
  );

  let isExternal = $derived(
    productQuery.data?.productType === ProductResponseProductTypeEnum.External
  );
  let externalLinkUrl = $derived(productQuery.data?.externalLinkUrl);
  let hasExternalLink = $derived(!!externalLinkUrl && externalLinkUrl.length > 0);
  let externalLinkButtonText = $derived(productQuery.data?.externalLinkButtonText);

  const fillFromVariant = (variant: ProductVariantResponse | undefined): Record<string, string> => {
    const initial: Record<string, string> = {};
    if (!variant) {
      return initial;
    }
    specDefinitions.forEach((spec) => {
      const specValue = variant.specValues?.find((sv: SpecValuePayload) => sv.name === spec.name);
      if (specValue && spec.name && specValue.value) {
        initial[spec.name] = specValue.value;
      }
    });
    return initial;
  };

  // Defaults configured in the console, resolved against the current values
  // so stale or unknown values are ignored instead of breaking the buy box.
  const getConfiguredDefaults = (): Record<string, string> => {
    const defaults: Record<string, string> = {};
    specDefinitions.forEach((spec) => {
      const defaultValue = spec.defaultValue?.trim();
      if (!spec.name || !defaultValue) {
        return;
      }
      const matched = spec.values?.find((item) => item.value?.trim() === defaultValue);
      if (matched?.value) {
        defaults[spec.name] = matched.value;
      }
    });
    return defaults;
  };

  const findVariantMatching = (
    selection: Record<string, string>
  ): ProductVariantResponse | undefined => {
    const entries = Object.entries(selection);
    if (entries.length === 0) {
      return undefined;
    }
    return variants.find((variant: ProductVariantResponse) =>
      entries.every(([name, value]) => {
        const sv = variant.specValues?.find((item: SpecValuePayload) => item.name === name);
        return sv?.value === value;
      })
    );
  };

  const getInitialSelectedSpecs = (): Record<string, string> => {
    if (specDefinitions.length === 0 || !variants?.length) {
      return {};
    }

    // With configured defaults, preselect them and complete the remaining
    // selectors from the matching variant so the buy box opens fully resolved.
    const configuredDefaults = getConfiguredDefaults();
    if (Object.keys(configuredDefaults).length > 0) {
      const defaultVariant = findVariantMatching(configuredDefaults);
      if (defaultVariant) {
        return fillFromVariant(defaultVariant);
      }
    }

    // No usable defaults (including against older backends that do not send
    // `defaultValue`): keep the legacy first-available-variant behavior.
    const firstAvailableVariant =
      variants.find((variant: ProductVariantResponse) => variant.stock && variant.stock > 0) ||
      variants[0];
    return fillFromVariant(firstAvailableVariant);
  };

  let selectedSpecs = $state<Record<string, string>>({});
  let quantity = $state(1);

  $effect(() => {
    if (variants.length) {
      const initial = getInitialSelectedSpecs();
      if (Object.keys(initial).length > 0) {
        selectedSpecs = initial;
      }
    }
  });

  let selectedVariant = $derived(
    variants.find((variant: ProductVariantResponse) => {
      return specDefinitions.every((spec: SpecDefinitionPayload) => {
        const specValue = variant.specValues?.find((sv: SpecValuePayload) => sv.name === spec.name);
        return specValue && spec.name && specValue.value === selectedSpecs?.[spec.name];
      });
    })
  );

  let isSelectedVariantAvailable = $derived.by(() => {
    if (!selectedVariant) {
      return false;
    }
    if (!selectedVariant.trackInventory) {
      return true;
    }
    return !!selectedVariant.stock;
  });

  let isInquiry = $derived(selectedVariant?.pricingType === 'INQUIRY');

  let contactSalesUrl = $derived(shopConfigQuery.data?.inquiryRedirectUrl || null);
  let contacts = $derived(shopConfigQuery.data?.contacts || []);

  function isSpecValueAvailable(specName?: string, specValue?: string): boolean {
    if (!specName || !specValue) {
      return false;
    }

    const tempSelected = { ...selectedSpecs, [specName]: specValue };

    const hasAvailableVariant = variants.some((variant: ProductVariantResponse) => {
      const matches = Object.entries(tempSelected).every(([name, value]) => {
        const sv = variant.specValues?.find((s: SpecValuePayload) => s.name === name);
        return sv && sv.value === value;
      });

      if (!matches) {
        return false;
      }

      if (!variant.trackInventory) {
        return true;
      }

      return !!variant.stock;
    });

    return hasAvailableVariant;
  }

  function selectSpec(specName?: string, specValue?: string) {
    if (!specName || !specValue) {
      return;
    }

    if (selectedSpecs[specName] === specValue) {
      selectedSpecs = {};
      return;
    }

    selectedSpecs = { ...selectedSpecs, [specName]: specValue };
  }

  let maxQuantity = $derived.by(() => {
    if (!selectedVariant) {
      return 1;
    }
    const limits: number[] = [];
    if (selectedVariant.trackInventory) {
      limits.push(selectedVariant.stock || 0);
    }
    if (selectedVariant.maxPerOrder && selectedVariant.maxPerOrder > 0) {
      limits.push(selectedVariant.maxPerOrder);
    }
    return limits.length > 0 ? Math.min(...limits) : Number.POSITIVE_INFINITY;
  });

  let maxPerOrderLimit = $derived(
    selectedVariant?.maxPerOrder && selectedVariant.maxPerOrder > 0
      ? selectedVariant.maxPerOrder
      : undefined
  );

  let canIncreaseQuantity = $derived.by(() => {
    if (!selectedVariant) {
      return false;
    }
    return quantity < maxQuantity;
  });

  let canDecreaseQuantity = $derived.by(() => {
    return quantity > 1;
  });

  function increaseQuantity() {
    if (canIncreaseQuantity) {
      quantity++;
    }
  }

  function decreaseQuantity() {
    if (canDecreaseQuantity) {
      quantity--;
    }
  }

  function handleQuantityInput(event: Event) {
    const next = Number((event.currentTarget as HTMLInputElement).value);
    if (Number.isNaN(next)) {
      return;
    }
    quantity = Math.min(Math.max(1, next), maxQuantity);
  }

  $effect(() => {
    if (quantity > maxQuantity) {
      quantity = Math.max(1, maxQuantity);
    } else if (quantity < 1) {
      quantity = 1;
    }
  });

  function handleContactSales() {
    if (contactSalesUrl) {
      window.open(contactSalesUrl, '_blank');
    }
  }
</script>

{#if productQuery.isLoading}
  {$i18n.t('common.loading')}
{:else if productQuery.isError}
  {$i18n.t('buyBox.loadFailed', { message: productQuery.error.message })}
{:else if isSubscription}
  {#if subscriptionQuery.isLoading}
    {$i18n.t('common.loading')}
  {:else if subscriptionQuery.isError}
    {$i18n.t('buyBox.loadFailed', { message: subscriptionQuery.error.message })}
  {:else if subscriptionQuery.data}
    <SubscriptionBuyBox
      {csrfToken}
      plans={subscriptionQuery.data.plans ?? []}
      subscriptions={subscriptionQuery.data.subscriptions ?? []}
      singleSubscription={subscriptionQuery.data.singleSubscription ?? true}
    />
  {/if}
{:else}
  <div class="buy-box" transition:fade={{ duration: 200 }}>
    {#if isExternal}
      <div class="buy-box__external-hint">
        {$i18n.t('buyBox.externalRedirectHint')}
      </div>

      <div class="buy-box__actions">
        {#if hasExternalLink}
          <a
            class="shop-btn shop-btn-primary shop-btn-lg"
            href={externalLinkUrl}
            target="_blank"
            rel="noopener noreferrer"
          >
            {externalLinkButtonText || $i18n.t('buyBox.externalBuyNow')}
          </a>
        {:else}
          <button
            class="shop-btn shop-btn-primary shop-btn-lg"
            type="button"
            disabled
            aria-disabled="true"
          >
            {externalLinkButtonText || $i18n.t('buyBox.externalBuyNow')}
          </button>
        {/if}
      </div>
    {:else}
      {#each specDefinitions as spec}
        <div class="buy-box__spec">
          <div class="buy-box__spec-label">{spec.name}</div>
          <div class="buy-box__spec-options">
            {#each spec.values as specValueObj}
              {@const value = specValueObj.value}
              {@const imageUrl = specValueObj.imageUrl}
              {@const isSelected = !!spec.name && selectedSpecs[spec.name] === value}
              {@const isAvailable = isSpecValueAvailable(spec.name, value)}

              <SpecButton
                {isSelected}
                {isAvailable}
                {imageUrl}
                {value}
                onclick={() => selectSpec(spec.name, value)}
              ></SpecButton>
            {/each}
          </div>
        </div>
      {/each}

      {#if isInquiry}
        {#if contactSalesUrl}
          <div class="buy-box__external-hint">
            {$i18n.t('buyBox.contactSales')}
          </div>
          <div class="buy-box__actions">
            <button class="shop-btn shop-btn-primary shop-btn-lg" onclick={handleContactSales}>
              {$i18n.t('buyBox.contactSales')}
            </button>
          </div>
        {:else if contacts.length > 0}
          <div class="buy-box__contacts">
            {#each contacts as contact}
              <div class="buy-box__contact-item">
                <span class="buy-box__contact-label">
                  {#if contact.icon}
                    <iconify-icon icon={contact.icon}></iconify-icon>
                  {/if}
                  {contact.label}
                </span>
                <div class="buy-box__contact-content">
                  {#if contact.type === 'LINK' && contact.linkUrl}
                    <a
                      class="buy-box__contact-link"
                      href={contact.linkUrl}
                      target="_blank"
                      rel="noopener noreferrer"
                    >
                      {contact.linkLabel || contact.linkUrl}
                    </a>
                  {:else if contact.type === 'IMAGE' && contact.image}
                    {#if contact.imageHref}
                      <a href={contact.imageHref} target="_blank" rel="noopener noreferrer">
                        <img
                          class="buy-box__contact-image"
                          src={contact.image}
                          alt={contact.label}
                        />
                      </a>
                    {:else}
                      <img class="buy-box__contact-image" src={contact.image} alt={contact.label} />
                    {/if}
                  {/if}
                  {#if contact.help}
                    <span class="buy-box__contact-help">{contact.help}</span>
                  {/if}
                </div>
              </div>
            {/each}
          </div>
        {:else}
          <div class="buy-box__external-hint">
            {$i18n.t('buyBox.contactSales')}
          </div>
          <div class="buy-box__actions">
            <button class="shop-btn shop-btn-primary shop-btn-lg" disabled>
              {$i18n.t('buyBox.contactSales')}
            </button>
          </div>
        {/if}
      {:else}
        <div class="buy-box__price">
          <div class="buy-box__price-label">{$i18n.t('buyBox.price')}</div>
          <div class="buy-box__price-value">
            {#if selectedVariant}
              {formatPrice(selectedVariant.price || 0)}
            {:else if variants.length > 0}
              {#if hasPriceRange}
                {[
                  formatPrice(productQuery.data?.minPrice || 0),
                  formatPrice(productQuery.data?.maxPrice || 0),
                ].join(' - ')}
              {:else}
                {formatPrice(productQuery.data?.minPrice || 0)}
              {/if}
            {:else}
              {formatPrice(0)}
            {/if}
            {#if selectedVariant?.originalPrice}
              <del>{formatPrice(selectedVariant.originalPrice)}</del>
            {/if}
          </div>
        </div>

        {#if selectedVariant && selectedVariant.trackInventory}
          <div class="buy-box__stock">
            <span class="buy-box__stock-value">
              {$i18n.t('buyBox.stock', { count: selectedVariant.stock || 0 })}
            </span>
          </div>
        {/if}

        <div class="buy-box__quantity">
          <span class="buy-box__quantity-label">{$i18n.t('buyBox.quantity')}</span>
          <div class="shop-quantity">
            <button
              class="shop-quantity__btn"
              onclick={decreaseQuantity}
              disabled={!canDecreaseQuantity}
            >
              {@html MingcuteMinimizeLine}
            </button>
            <input
              type="number"
              class="shop-quantity__input"
              value={quantity}
              min="1"
              max={Number.isFinite(maxQuantity) ? maxQuantity : undefined}
              oninput={handleQuantityInput}
            />
            <button
              class="shop-quantity__btn"
              onclick={increaseQuantity}
              disabled={!canIncreaseQuantity}
            >
              {@html MingcuteAddLine}
            </button>
          </div>
          {#if maxPerOrderLimit}
            <span class="buy-box__limit-hint">
              {$i18n.t('buyBox.perOrderLimit', { count: maxPerOrderLimit })}
            </span>
          {/if}
        </div>

        <div class="buy-box__actions">
          <form action={`/shop/cart?redirect_uri=${encodeURIComponent(currentUrl)}`} method="post">
            <input type="hidden" name="_csrf" value={csrfToken} />
            <input type="hidden" name="productVariantId" value={selectedVariant?.id} />
            <input type="hidden" name="quantity" value={quantity} />
            <button
              class="shop-btn shop-btn-primary shop-btn-lg"
              type="submit"
              disabled={!isSelectedVariantAvailable}
            >
              {$i18n.t('buyBox.addToCart')}
            </button>
          </form>
          <form
            action={`/shop/checkout/prepare?redirect_uri=${encodeURIComponent(currentUrl)}`}
            method="post"
          >
            <input type="hidden" name="_csrf" value={csrfToken} />
            <input type="hidden" name="source" value="BUY_NOW" />
            <input type="hidden" name="items[0].productVariantId" value={selectedVariant?.id} />
            <input type="hidden" name="items[0].quantity" value={quantity} />
            <button
              class="shop-btn shop-btn-secondary shop-btn-lg"
              type="submit"
              disabled={!isSelectedVariantAvailable}
            >
              {$i18n.t('buyBox.buyNow')}
            </button>
          </form>
        </div>
      {/if}
    {/if}
  </div>
{/if}

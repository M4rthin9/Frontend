<script lang="ts">
  import ArrowRight from '@lucide/svelte/icons/arrow-right';
  import { t, tc } from '../../lib/i18n/i18n.svelte';
  import { PRICE_CHILD_5_8, PRICE_PER_PERSON } from '../../lib/store/booking.svelte';
  import EntryGuide from '../status/EntryGuide.svelte';

  const shortcuts = $derived([
    { id: 'reservation-overview', label: t('ctChDates') },
    { id: 'home-status', label: t('btnStatus') },
    { id: 'home-visit-video', label: t('visVideoWatch') },
    { id: 'home-steps', label: t('ctChSteps') },
    { id: 'home-table', label: t('price') },
    { id: 'home-faq', label: t('ctChFaq') },
    { id: 'home-story', label: t('guideStory') },
  ]);

  function jump(id: string): void {
    document.getElementById(id)?.scrollIntoView({
      behavior: window.matchMedia('(prefers-reduced-motion: reduce)').matches ? 'auto' : 'smooth',
      block: 'start',
    });
  }
</script>

<section id="home-guide" data-chapter="guideLabel" class="guide" aria-labelledby="guide-title">
  <div class="guide-inner">
    <div class="guide-heading">
      <div>
        <p class="ct-label">{t('guideLabel')}</p>
        <h2 id="guide-title">{t('guideTitle')}</h2>
        <p class="guide-sub">{t('guideSub')}</p>
      </div>
      <nav aria-label={t('guideLabel')} class="shortcuts">
        {#each shortcuts as shortcut (shortcut.id)}
          <button type="button" onclick={() => jump(shortcut.id)}
            >{shortcut.label}<ArrowRight size={14} aria-hidden="true" /></button
          >
        {/each}
      </nav>
    </div>

    <div class="essentials">
      <article>
        <h3>{t('guidePrepareTitle')}</h3>
        <p>{t('guidePrepareDesc')}</p>
      </article>
      <article>
        <h3>{t('guideArrivalTitle')}</h3>
        <p>{t('guideArrivalDesc')}</p>
      </article>
      <article>
        <h3>{t('price')}</h3>
        <dl>
          {#each ['homePriceAdult', 'homePricePrisoner', 'homePriceChild58', 'homePriceChildU5'] as key (key)}
            <div>
              <dt>{t(key)}</dt>
              <dd>{key === 'homePriceChildU5' ? t('homePriceFree') : tc('homePriceBaht', { n: key === 'homePriceChild58' ? PRICE_CHILD_5_8 : PRICE_PER_PERSON })}</dd>
            </div>
          {/each}
        </dl>
      </article>
    </div>
    <div style="margin-top:24px"><EntryGuide /></div>
  </div>
</section>

<style>
  .guide {
    padding: clamp(3rem, 6vw, 5.5rem) 1.5rem;
    background: var(--app-bg-subtle);
    border-bottom: 1px solid var(--app-border-subtle);
  }
  .guide-inner {
    max-width: 72rem;
    margin: auto;
  }
  .guide-heading {
    display: flex;
    justify-content: space-between;
    align-items: end;
    gap: 2rem;
    flex-wrap: wrap;
  }
  h2 {
    margin-top: 1rem;
    font-size: clamp(1.8rem, 3.2vw, 2.8rem);
    line-height: 1.25;
    font-weight: 500;
    letter-spacing: -0.025em;
    text-wrap: balance;
  }
  .guide-sub {
    margin-top: 1rem;
    max-width: 42rem;
    color: var(--ct-ink-2);
    line-height: 1.7;
  }
  .shortcuts {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
  }
  .shortcuts button {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    min-height: 44px;
    padding: 0.55rem 0.9rem;
    border: 1px solid var(--app-border-subtle);
    border-radius: 99px;
    background: var(--surface);
    font-size: 0.85rem;
    cursor: pointer;
  }
  .essentials {
    display: grid;
    grid-template-columns: 1fr 1fr 1.15fr;
    margin-top: 2rem;
    padding-block: 1.6rem;
    border-block: 1px solid var(--app-border-subtle);
  }
  article { padding-inline: clamp(1rem, 2.5vw, 2.25rem); }
  article:first-child { padding-left: 0; }
  article:last-child { padding-right: 0; }
  article + article { border-left: 1px solid var(--app-border-subtle); }
  article h3, h2 { font-family: var(--font-display); }
  article h3 { font-size: 1.35rem; font-weight: 600; }
  article p, dl { margin-top: 0.75rem; color: var(--ct-ink-2); line-height: 1.65; }
  dl > div { display: flex; justify-content: space-between; align-items: baseline; gap: 1rem; padding-block: 0.25rem; }
  dd { white-space: nowrap; color: var(--app-text); font-weight: 500; }
  button:focus-visible {
    outline: 2px solid var(--ct-orange-ink);
    outline-offset: 4px;
  }
  @media (hover: hover) {
    .shortcuts button:hover {
      border-color: var(--ct-orange-ink);
      background: var(--app-bg-subtle);
    }
  }
  @media (max-width: 767px) {
    .guide { padding-inline: 1.25rem; }
    .essentials { grid-template-columns: 1fr; padding-block: 0; }
    article { padding: 1.25rem 0; }
    article + article { border: 0; border-top: 1px solid var(--app-border-subtle); }
  }
  :global(.home-book > section[id]) {
    scroll-margin-top: 5rem;
  }
</style>

<script lang="ts">
  import { onMount } from 'svelte';
  import { fade } from 'svelte/transition';
  import { router, navigate } from './lib/router.svelte';
  import { i18n, t } from './lib/i18n/i18n.svelte';
  import { ui } from './lib/store/ui.svelte';
  import DevBanner from './components/layout/DevBanner.svelte';
  import LangSwitcher from './components/layout/LangSwitcher.svelte';
  import Footer from './components/layout/Footer.svelte';
  import Toast from './components/ui/Toast.svelte';
  import Modal from './components/ui/Modal.svelte';
  import ChatWidget from './components/chat/ChatWidget.svelte';
  import LineFab from './components/layout/LineFab.svelte';
  import BackToTop from './components/layout/BackToTop.svelte';
  import CookieConsent from './components/consent/CookieConsent.svelte';
  import HomePage from './pages/HomePage.svelte';
  import BookingPage from './pages/BookingPage.svelte';
  import { tableBooking } from './lib/store/booking.svelte';
  import StatusPage from './pages/StatusPage.svelte';
  import TableOpeningCountdown from './components/booking/TableOpeningCountdown.svelte';

  const titles: Record<string, () => string> = {
    home: () => t('appName'),
    booking: () => t('bookingTitle'),
    'table-booking': () => t('tableBookingTitle'),
    status: () => t('btnStatus'),
  };

  let previousRoute = $state(router.route);

  onMount(() => {
    ui.initDarkMode();
    void ui.loadPublicSettings();
    const clock = window.setInterval(() => ui.tick(), 1000);
    const refresh = window.setInterval(() => {
      if (document.visibilityState === 'visible') void ui.loadPublicSettings();
    }, 60000);
    const onVisible = () => {
      if (document.visibilityState === 'visible') void ui.loadPublicSettings();
    };
    document.addEventListener('visibilitychange', onVisible);
    return () => {
      window.clearInterval(clock);
      window.clearInterval(refresh);
      document.removeEventListener('visibilitychange', onVisible);
    };
  });

  $effect(() => {
    document.documentElement.lang = i18n.lang;
  });

  $effect(() => {
    if (router.route !== previousRoute) {
      window.scrollTo(0, 0);
      previousRoute = router.route;
    }
  });
</script>

<svelte:head>
  <title>{titles[router.route]()}</title>
</svelte:head>

<div class="flex min-h-screen flex-col bg-background">
  <DevBanner />

  {#if router.route === 'home'}
    <header class="border-b border-[#a99568] bg-surface">
      <div class="mx-auto flex max-w-7xl items-center justify-between gap-3 px-4 py-3 sm:px-8">
        <div class="flex min-w-0 items-center gap-2.5">
          <img src="/cida-logo-64.webp" alt="" width="32" height="32" />
          <span class="min-w-0 font-display text-sm font-semibold leading-snug sm:text-lg">{t('appName')}</span>
        </div>
        <div class="shrink-0"><LangSwitcher /></div>
      </div>
    </header>
  {:else}
    <div class="fixed right-4 top-4 z-50"><LangSwitcher /></div>
  {/if}

  <main class="flex-1">
    {#key router.route}
      <div
        in:fade={{
          duration:
            typeof window !== 'undefined' &&
            window.matchMedia('(prefers-reduced-motion: reduce)').matches
              ? 0
              : 150,
        }}
      >
        {#if router.route === 'home'}
          <HomePage />
        {:else if router.route === 'booking'}
          <BookingPage />
        {:else if router.route === 'table-booking'}
          <!-- Same page, driven by the no-prisoner store. -->
          {#if ui.publicSettingsLoaded && ui.tableBookingOpen}
            <BookingPage store={tableBooking} />
          {:else if !ui.publicSettingsLoaded}
            <p class="p-8 text-center" role="status">{t('tblSettingsLoading')}</p>
          {/if}
        {:else}
          <StatusPage />
        {/if}
      </div>
    {/key}
  </main>

  <div class="ct-black">
    <Footer />
  </div>
  <LineFab />
  <BackToTop />
  <ChatWidget />
  <Toast />
  <CookieConsent />

  {#if router.route === 'table-booking' && ui.publicSettingsLoaded && !ui.tableBookingOpen}
    <Modal
      open
      dismissable={false}
      title={ui.tableBookingScheduled ? t('tblCountdownTitle') : t('tblClosedTitle')}
    >
      <div class="text-center">
        <div
          class="mx-auto mb-4 flex h-14 w-14 items-center justify-center rounded-full bg-amber-50 text-3xl"
        >
          ⏸
        </div>
        {#if ui.tableBookingScheduled}
          <TableOpeningCountdown />
        {:else}
          <p class="text-sm leading-relaxed text-text-secondary">{t('tblClosedText')}</p>
        {/if}
        <button
          type="button"
          class="mt-6 w-full rounded-xl bg-[var(--primary)] px-6 py-3 text-sm font-bold text-white shadow-md transition-colors duration-200 hover:bg-[var(--primary-dark)]"
          onclick={() => navigate('home')}
        >
          {t('tblComingSoonOk')}
        </button>
      </div>
    </Modal>
  {/if}
</div>

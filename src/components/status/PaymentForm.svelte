<script lang="ts">
  import { onMount } from 'svelte';
  import { t, tc } from '../../lib/i18n/i18n.svelte';
  import { uploadSlip, updateSlipAndStatus, getPaymentQr } from '../../lib/api/endpoints';
  import type { PublicReservation, SlipVerifyResult } from '../../lib/api/types';
  import CreditCard from '@lucide/svelte/icons/credit-card';
  import QrCode from '@lucide/svelte/icons/qr-code';
  import Upload from '@lucide/svelte/icons/upload';
  import Globe from '@lucide/svelte/icons/globe';
  import ChevronDown from '@lucide/svelte/icons/chevron-down';
  import { CROSS_BORDER_GROUPS } from '../../lib/utils/crossBorderBanks';

  let {
    booking,
    onpaid = () => {},
    onsubmitted = () => {},
    onpending = () => {},
    oncancel = () => {},
  }: {
    booking: PublicReservation;
    onpaid?: () => void;
    onsubmitted?: () => void;
    onpending?: () => void;
    oncancel?: () => void;
  } = $props();

  let ownerDocument = $state('');
  let slipFile = $state<File | null>(null);
  let previewUrl = $state('');
  let alertMsg = $state('');
  let alertType = $state<'err' | 'success'>('err');
  let progress = $state(0);
  let progressVisible = $state(false);
  let dragOver = $state(false);
  let submitting = $state(false);
  let fileInput = $state<HTMLInputElement | null>(null);
  let qrSrc = $state('');
  let qrCardSvg = $state('');
  let qrError = $state(false);
  let verifyResult = $state<SlipVerifyResult | null>(null);

  const visitorCount = $derived(parseInt(String(booking.visitorCount)) || 1);
  // Server-computed head count: relatives + every prisoner at the table
  // (a Superadmin can seat a second one, e.g. father and son).
  const totalPersons = $derived(parseInt(String(booking.totalPersons)) || visitorCount + 1);
  const total = $derived(parseInt(String(booking.total)) || totalPersons * 1000);

  // What a visitor may pick. Phone cameras routinely produce 8-15MB files, and
  // rejecting those outright just left people unable to pay.
  const SLIP_MAX_FILE_BYTES = 15 * 1024 * 1024;
  // What may actually be *stored*: a D1 cell caps at 2,000,000 bytes, so
  // whatever is chosen above is re-encoded to fit under this before upload.
  const SLIP_MAX_BASE64 = 2 * 1024 * 1024 - 1024;
  // Longest edge we send. The server downsamples to 1600px before scanning the
  // QR anyway, so nothing is lost — and normalising here is what stops a
  // 12MP photo (which can still be a *small* file) from reaching the decoder
  // at full resolution.
  const SLIP_MAX_EDGE = 1600;

  // Fetch the per-booking bill-payment QR (rendered server-side, Pillar 1).
  // The worker mints this booking's stable ref1 on first request; nothing is
  // generated or persisted client-side anymore.
  onMount(async () => {
    try {
      const qr = await getPaymentQr(booking.ref);
      qrSrc = qr.qrDataUrl;
      qrCardSvg = qr.qrCardSvg ?? '';
    } catch (err) {
      console.error('Failed to load PromptPay QR:', err);
      qrError = true;
    }
  });

  function readAsDataURL(file: File): Promise<string> {
    return new Promise((resolve, reject) => {
      const reader = new FileReader();
      reader.onload = () => resolve(String(reader.result));
      reader.onerror = () => reject(new Error('read failed'));
      reader.readAsDataURL(file);
    });
  }

  function loadImage(src: string): Promise<HTMLImageElement> {
    return new Promise((resolve, reject) => {
      const img = new Image();
      img.onload = () => resolve(img);
      img.onerror = () => reject(new Error('image load failed'));
      img.src = src;
    });
  }

  function renderToDataUrl(img: HTMLImageElement, edge: number, quality: number): string | null {
    const w0 = img.naturalWidth || edge;
    const h0 = img.naturalHeight || Math.round(edge * 0.75);
    const scale = Math.min(1, edge / Math.max(w0, h0));
    const w = Math.max(1, Math.round(w0 * scale));
    const h = Math.max(1, Math.round(h0 * scale));
    const canvas = document.createElement('canvas');
    canvas.width = w;
    canvas.height = h;
    const ctx = canvas.getContext('2d');
    if (!ctx) return null;
    ctx.drawImage(img, 0, 0, w, h);
    return canvas.toDataURL('image/jpeg', quality);
  }

  /**
   * Turn whatever the visitor picked into something that fits a D1 cell.
   *
   * The old version only re-encoded when the *encoded size* was too big, so a
   * heavily-compressed 12MP photo — small file, enormous pixel count — went up
   * untouched and blew up the decoder on the server. Pixel count is what
   * matters, so it is checked first; the size loop then guarantees the result
   * is storable.
   */
  async function toUploadableDataUrl(file: File): Promise<string> {
    const dataUrl = await readAsDataURL(file);
    let img: HTMLImageElement;
    try {
      img = await loadImage(dataUrl);
    } catch {
      // Unreadable by the canvas (some HEIC files): send as-is and let the
      // server's own size check decide.
      return dataUrl;
    }

    const longestEdge = Math.max(img.naturalWidth || 0, img.naturalHeight || 0);
    if (longestEdge > 0 && longestEdge <= SLIP_MAX_EDGE && dataUrl.length <= SLIP_MAX_BASE64) {
      return dataUrl;
    }

    // Shrink by quality first, then by dimension — a 15MB camera photo needs
    // both before it fits.
    for (const edge of [SLIP_MAX_EDGE, 1200, 900]) {
      let quality = 0.85;
      while (quality >= 0.35) {
        const out = renderToDataUrl(img, edge, quality);
        if (!out) return dataUrl;
        if (out.length <= SLIP_MAX_BASE64) return out;
        quality -= 0.1;
      }
    }
    return dataUrl;
  }

  function showAlert(type: 'err' | 'success', msg: string): void {
    alertType = type;
    alertMsg = msg;
  }

  function clearAlert(): void {
    alertMsg = '';
  }

  function processFile(file: File): void {
    if (file.size > SLIP_MAX_FILE_BYTES) {
      showAlert('err', t('fileTooBig'));
      return;
    }
    const mime = (file.type || '').toLowerCase();
    if (!mime.startsWith('image/')) {
      showAlert('err', t('fileTypeInvalid'));
      return;
    }
    slipFile = file;
    verifyResult = null;
    clearAlert();
    void readAsDataURL(file).then((url) => {
      previewUrl = url;
    });
  }

  function mismatchFields(result: SlipVerifyResult | null): string {
    const labels: Record<string, string> = {
      amount: t('slipMismatchAmount'),
      ref1: t('slipMismatchRefs'),
      ref2: t('slipMismatchRefs'),
      biller: t('slipMismatchBiller'),
    };
    return (result?.mismatch ?? []).map((f) => labels[f] || f).join(', ');
  }

  function verifyNotice(result: SlipVerifyResult | null): string {
    if (!result) return '';
    if (result.status === 'ok') return t('slipVerifyOk');
    if (result.status === 'slip_verify') return t('slipVerifyReview');
    if (result.status === 'mismatch')
      return tc('slipVerifyMismatch', { fields: mismatchFields(result) });
    if (result.status === 'duplicate') return t('slipVerifyDuplicate');
    return t('slipVerifyUnreadable');
  }

  // Tag-62 fields the worker read back off the slip's payment QR (bill number
  // + store label) — shown under the verify badge as extra confirmation.
  const slipQrRefs = $derived.by(() => {
    const ad = verifyResult?.detail?.additionalData as Record<string, unknown> | undefined;
    if (!ad) return '';
    const parts: string[] = [];
    if (ad.billNumber) parts.push(`${t('slipQrBillNumber')}: ${String(ad.billNumber)}`);
    if (ad.storeLabel) parts.push(`${t('slipQrStoreLabel')}: ${String(ad.storeLabel)}`);
    return parts.join(' · ');
  });

  function onFileChange(event: Event & { currentTarget: HTMLInputElement }): void {
    const file = event.currentTarget.files?.[0];
    if (file) processFile(file);
    event.currentTarget.value = '';
  }

  function onDrop(event: DragEvent): void {
    event.preventDefault();
    dragOver = false;
    const file = event.dataTransfer?.files?.[0];
    if (file) processFile(file);
  }

  function onDragOver(event: DragEvent): void {
    event.preventDefault();
    dragOver = true;
  }

  function onDragLeave(event: DragEvent): void {
    event.preventDefault();
    dragOver = false;
  }

  async function submit(): Promise<void> {
    if (!slipFile) {
      showAlert('err', t('slipRequired'));
      return;
    }
    submitting = true;
    progressVisible = true;
    progress = 15;

    try {
      const base64Data = await toUploadableDataUrl(slipFile);
      const mimeType = base64Data.slice(base64Data.indexOf(':') + 1, base64Data.indexOf(';'));

      progress = 30;
      const { url, verify, pendingVerification } = await uploadSlip({
        ref: booking.ref,
        fileName: slipFile.name,
        mimeType,
        base64Data,
        ...(booking.visManaged ? { visitorId: ownerDocument } : {}),
      });
      onsubmitted();
      progress = 70;
      if (pendingVerification) { progress = 100; onpending(); return; }

      if (verify) {
        verifyResult = verify;
        const v = verify;
        if (v.status === 'mismatch' || v.status === 'unreadable' || v.status === 'duplicate') {
          showAlert('err', `${verifyNotice(v)}\n${t('slipVerifyBlocked')}`);
          progressVisible = false;
          return;
        }
      }

      await updateSlipAndStatus({
        ref: booking.ref,
        status: 'ชำระแล้ว',
        slipImage: url,
      });
      progress = 100;
      onpaid();
    } catch (err) {
      console.error('Payment submit error:', err);
      progressVisible = false;
      showAlert(
        'err',
        tc('uploadSlipFail', { msg: err instanceof Error ? err.message : t('retryBtn') }),
      );
    } finally {
      submitting = false;
    }
  }
</script>

<div>
  {#if booking.visManaged}<label class="mt-2 grid gap-1 text-sm">เลขบัตรประชาชนหรือหนังสือเดินทางของผู้จองหลัก
    <input type="password" class="rounded border px-3 py-2" maxlength="64" autocomplete="off" bind:value={ownerDocument} />
  </label>{/if}
  <div class="section-title flex items-center gap-2" style="margin-top:0.5rem">
    <CreditCard class="h-5 w-5 text-[var(--accent)]" />{t('paymentTitle')}
  </div>

  <section class="mb-4 rounded-xl border border-current/20 bg-background-subtle p-4 text-sm leading-relaxed text-text-primary" aria-labelledby="payment-terms-title">
    <h3 id="payment-terms-title" class="mb-1 font-semibold">{t('cafePaymentTermsTitle')}</h3>
    <p>{t('cafePaymentTermsText')}</p>
    {#if !(booking.bookingType === 'table' || booking.ref.startsWith('TBL-'))}
      <p class="mt-1">{t('cafePaymentTermsFood')}</p>
    {/if}
  </section>
  <div class="pay-bank-card border-t-2 border-[var(--accent)]">
    <div class="promptpay-tag flex items-center justify-center gap-2">
      <QrCode class="h-4 w-4" />{t('promptpayTag')}
    </div>

    <div class="qr-card-box">
      {#if qrCardSvg}
        {@html qrCardSvg}
        <div class="qr-card-hint">{t('qrCardHint')}</div>
      {:else}
        <div class="qr-frame">
          {#if qrSrc}
            <img src={qrSrc} alt={t('promptpayTag')} />
          {:else}
            <div class="qr-pending">
              {#if qrError}
                ⚠️
              {:else}
                <span class="spinner"></span>
              {/if}
            </div>
          {/if}
        </div>
      {/if}
    </div>

    <div class="bank-name">{t('bankName')}</div>
    <div class="account-name">{t('accountName')}</div>

    <div class="pay-amount-box">
      {t('amountDueShort')} <strong>{total.toLocaleString()} {t('textPaymentForm1')}</strong>
      <br />
      <span class="pay-per-person">{tc('perPerson', { n: totalPersons })}</span>
    </div>

    <div class="pay-ref-note">{tc('refOnTransfer', { ref: booking.ref })}</div>

    <!-- Cross-border: foreign bank apps can scan the same QR. Collapsed by default
         so the slip upload stays right under the QR for most payers. -->
    <details class="cross-border">
      <summary class="cross-border-head">
        <Globe class="h-4 w-4 text-[var(--accent)]" />
        <span class="cross-border-title">{t('crossBorderTitle')}</span>
        <ChevronDown class="cross-border-chevron h-4 w-4" aria-hidden="true" />
      </summary>
      <p class="cross-border-hint">{t('crossBorderHint')}</p>
      <div class="cross-border-flags" aria-hidden="true">
        {#each CROSS_BORDER_GROUPS as g (g.code)}
          <span class="flag-chip" title={t(g.nameKey)}>
            <img
              src={g.flag}
              alt={t(g.nameKey)}
              width="20"
              height="14"
              loading="lazy"
              class="flag-img"
            />
            <span class="flag-code">{g.code}</span>
          </span>
        {/each}
      </div>
      <div class="cross-border-groups">
        {#each CROSS_BORDER_GROUPS as g (g.code)}
          <details class="cross-group">
            <summary class="cross-group-summary">
              <img src={g.flag} alt="" width="20" height="14" loading="lazy" class="flag-img" />
              <span>{t(g.nameKey)}</span>
              <span class="cross-count">{g.banks.length}</span>
            </summary>
            <div class="cross-banks">
              {#each g.banks as b (b.name)}
                <span class="bank-chip">
                  <img
                    src={b.logo}
                    alt=""
                    width="20"
                    height="20"
                    loading="lazy"
                    class="bank-logo"
                    onerror={(e) => {
                      const img = e.currentTarget as HTMLImageElement;
                      img.style.display = 'none';
                    }}
                  />
                  {t(`bankLabel${b.logo.split('/').pop()?.replace('.png', '')}`)}
                </span>
              {/each}
            </div>
          </details>
        {/each}
      </div>
      <p class="cross-border-footnote">{t('crossBorderFootnote')}</p>
    </details>
  </div>

  <div class="upload-card">
    <div class="section-title flex items-center gap-2" style="margin-top:0">
      <Upload class="h-5 w-5 text-[var(--accent)]" />{t('uploadSlipTitle')}
    </div>

    {#if !booking.ref.toUpperCase().startsWith('TBL-')}
      <div class="upload-note whitespace-pre-line">{t('uploadSlipNote')}</div>
    {/if}

    <div
      class="upload-area {dragOver ? 'drag-over' : ''}"
      role="button"
      tabindex="0"
      aria-label={t('uploadPrompt')}
      ondragover={onDragOver}
      ondragleave={onDragLeave}
      ondrop={onDrop}
      onkeydown={(e) => {
        if (e.key === 'Enter' || e.key === ' ') {
          e.preventDefault();
          fileInput?.click();
        }
      }}
    >
      <input type="file" accept="image/*" bind:this={fileInput} onchange={onFileChange} />
      {#if previewUrl}
        <img
          src={previewUrl}
          class="preview-img"
          alt={t('textPaymentForm2')}
          style="display:block"
        />
      {:else}
        <div class="upload-icon">📄</div>
        <p>{t('uploadPrompt')}</p>
        <p class="hint">{t('uploadHint')}</p>
      {/if}
      {#if slipFile}
        <div style="font-size:12px;color:var(--text-secondary);text-align:center;line-height:1.7">
          <strong>✓ {tc('fileSelected', { name: slipFile.name })}</strong><br />
          <span style="font-size:11px"
            >{tc('sizeKB', { size: (slipFile.size / 1024).toFixed(1) })}</span
          >
        </div>
      {/if}
    </div>

    {#if progressVisible}
      <div class="upload-progress" style="display:block">
        <div class="upload-progress-bar" style="width:{progress}%"></div>
      </div>
    {/if}

    {#if verifyResult}
      <div class="slip-verify-badge {verifyResult.status}">
        {verifyNotice(verifyResult)}
      </div>
      {#if slipQrRefs}
        <div class="slip-qr-refs">{slipQrRefs}</div>
      {/if}
    {/if}

    {#if alertMsg}
      <div class="alert-strip {alertType}">
        <span class="whitespace-pre-line">{alertMsg}</span>
      </div>
    {/if}
  </div>

  <div style="display:flex;gap:10px;margin-bottom:1rem">
    <button
      type="button"
      class="btn-secondary"
      style="flex:0.4"
      onclick={() => {
        if (fileInput) fileInput.value = '';
        slipFile = null;
        previewUrl = '';
        verifyResult = null;
        clearAlert();
        oncancel();
      }}
    >
      ← {t('payCancel')}
    </button>
    <button
      type="button"
      class="btn-primary"
      style="flex:1"
      disabled={submitting}
      onclick={() => void submit()}
    >
      ✅ {t('confirmPay')}
    </button>
  </div>
</div>

<style>
  .qr-pending {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 100%;
    height: 100%;
  }

  .qr-card-box {
    margin: 1rem auto 1.25rem;
    max-width: 300px;
  }

  .qr-card-box :global(svg) {
    display: block;
    width: 100%;
    height: auto;
    border-radius: var(--radius-md);
    box-shadow: var(--shadow-md);
  }

  .qr-card-hint {
    margin-top: 0.5rem;
    font-size: 0.8125rem;
    color: var(--app-text-secondary);
  }

  .slip-qr-refs {
    margin-top: 6px;
    padding: 6px 12px;
    border-radius: 8px;
    font-size: 12px;
    line-height: 1.6;
    background: rgba(46, 160, 67, 0.08);
    color: var(--app-text-secondary);
  }

  .slip-verify-badge {
    margin-top: 12px;
    padding: 8px 12px;
    border-radius: 8px;
    font-size: 13px;
    line-height: 1.6;
  }

  .slip-verify-badge.ok {
    background: rgba(46, 160, 67, 0.12);
    color: var(--success-text);
    border: 1px solid rgba(46, 160, 67, 0.4);
  }

  .slip-verify-badge.slip_verify {
    background: rgba(219, 171, 9, 0.12);
    color: var(--warning-text);
    border: 1px solid rgba(219, 171, 9, 0.4);
  }

  .slip-verify-badge.mismatch,
  .slip-verify-badge.unreadable,
  .slip-verify-badge.duplicate {
    background: rgba(248, 81, 73, 0.12);
    color: var(--error-text);
    border: 1px solid rgba(248, 81, 73, 0.4);
  }

  .cross-border {
    margin-top: 1.25rem;
    padding: 1rem;
    border: 1px solid var(--app-border-subtle);
    border-radius: var(--radius-md);
    background: var(--app-bg-subtle);
  }

  .cross-border-head {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    font-weight: 700;
    font-size: 0.875rem;
    color: var(--app-text);
    cursor: pointer;
    list-style: none;
    /* Comfortable tap target on phones. */
    min-height: 1.75rem;
  }

  .cross-border-head::-webkit-details-marker {
    display: none;
  }

  .cross-border-head:focus-visible {
    outline: 2px solid var(--ct-orange);
    outline-offset: 4px;
    border-radius: 4px;
  }

  :global(.cross-border-chevron) {
    margin-left: auto;
    color: var(--app-text-tertiary);
    transition: transform 200ms ease;
  }

  .cross-border[open] :global(.cross-border-chevron) {
    transform: rotate(180deg);
  }

  @media (prefers-reduced-motion: reduce) {
    :global(.cross-border-chevron) {
      transition: none;
    }
  }

  .cross-border-hint {
    margin: 0.75rem 0 0.75rem;
    font-size: 0.8125rem;
    line-height: 1.6;
    color: var(--app-text-secondary);
  }

  .cross-border-flags {
    display: flex;
    flex-wrap: wrap;
    gap: 0.375rem;
    margin-bottom: 0.75rem;
  }

  .flag-chip {
    display: inline-flex;
    align-items: center;
    gap: 0.375rem;
    padding: 0.2rem 0.5rem;
    border: 1px solid var(--app-border-strong);
    border-radius: 9999px;
    background: var(--surface);
    font-size: 0.6875rem;
    font-weight: 600;
    color: var(--app-text-secondary);
  }

  .flag-img {
    display: block;
    width: 20px;
    height: 14px;
    object-fit: cover;
    border-radius: 2px;
    border: 1px solid rgba(0, 0, 0, 0.06);
  }

  .flag-code {
    letter-spacing: 0.03em;
  }

  .cross-border-groups {
    display: grid;
    gap: 0.5rem;
  }

  .cross-group {
    border: 1px solid var(--app-border-subtle);
    border-radius: 0.5rem;
    background: var(--surface);
    overflow: hidden;
  }

  .cross-group-summary {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.6rem 0.75rem;
    cursor: pointer;
    list-style: none;
    font-size: 0.8125rem;
    font-weight: 600;
    color: var(--app-text);
  }

  .cross-group-summary::-webkit-details-marker {
    display: none;
  }

  .cross-group[open] .cross-group-summary {
    border-bottom: 1px solid var(--app-border-subtle);
    background: var(--app-bg-subtle);
  }

  .cross-count {
    margin-left: auto;
    font-size: 0.6875rem;
    font-weight: 700;
    color: var(--app-text-tertiary);
    background: var(--app-bg-muted);
    padding: 0.15rem 0.45rem;
    border-radius: 9999px;
  }

  .cross-banks {
    display: flex;
    flex-wrap: wrap;
    gap: 0.375rem;
    padding: 0.6rem 0.75rem;
  }

  .bank-chip {
    display: inline-flex;
    align-items: center;
    gap: 0.375rem;
    padding: 0.3rem 0.55rem;
    border: 1px solid var(--app-border-subtle);
    border-radius: 9999px;
    background: var(--app-bg-subtle);
    font-size: 0.75rem;
    font-weight: 500;
    color: var(--app-text-secondary);
    line-height: 1;
  }

  .bank-logo {
    display: block;
    width: 20px;
    height: 20px;
    object-fit: contain;
    border-radius: 9999px;
    background: #fff;
    border: 1px solid rgba(0, 0, 0, 0.06);
  }

  .cross-border-footnote {
    margin: 0.75rem 0 0;
    font-size: 0.6875rem;
    line-height: 1.6;
    color: var(--app-text-tertiary);
    font-style: italic;
  }
</style>

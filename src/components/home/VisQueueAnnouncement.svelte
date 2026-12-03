<script lang="ts">
  import { t } from '../../lib/i18n/i18n.svelte';
  import { navigate } from '../../lib/router.svelte';
</script>

<section
  id="vis-queue-announcement"
  lang="th"
  aria-labelledby="vis-queue-title"
  class="border-b border-border-subtle bg-[var(--ct-paper)] px-4 py-10 sm:px-6 sm:py-14"
>
  <div class="mx-auto max-w-6xl">
    <p class="ct-label">
      เริ่มใช้ <time datetime="2026-12-01T00:00:00+07:00">1 ธันวาคม 2569 เวลา 00:00 น.</time>
    </p>
    <h2 id="vis-queue-title" class="mt-2 text-3xl font-semibold text-[var(--ct-ink)]">
      ระบบคิวจองเยี่ยม VIS ใหม่
    </h2>
    <p class="mt-3 max-w-3xl leading-relaxed text-[var(--ct-ink-2)]">
      เลือกวันที่เปิดรับคิวแล้วเก็บเลข VIS ไว้ตรวจสอบสถานะ เมื่อขึ้นว่ารอชำระเงิน
      ให้ชำระและส่งสลิปภายใน 12 ชั่วโมง และไม่เกิน 07:30 น. ของวันเยี่ยม ตามกำหนดที่ถึงก่อน
      หากหมดเวลาชำระ สามารถใช้เลข VIS เดิมเลือกวันใหม่ได้
    </p>
    <button type="button" class="ct-btn ct-btn-ink mt-6" onclick={() => navigate('status')}>
      {t('checkStatus')}
    </button>
  </div>
</section>

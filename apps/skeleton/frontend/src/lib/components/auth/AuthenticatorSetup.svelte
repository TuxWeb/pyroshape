<script lang="ts">
  import { toCanvas } from 'qrcode';

  let { provisioningUri }: { provisioningUri: string } = $props();
  let canvas = $state<HTMLCanvasElement>();
  let qrUnavailable = $state(false);

  $effect(() => {
    if (!canvas) return;
    qrUnavailable = false;
    let active = true;

    toCanvas(canvas, provisioningUri, { width: 224 }).catch(() => {
      if (active) qrUnavailable = true;
    });

    return () => {
      active = false;
    };
  });
</script>

<div class="grid gap-3 text-sm">
  {#if qrUnavailable}
    <p role="alert" class="text-destructive">Unable to render the QR code. Go back and start setup again.</p>
  {:else}
    <p class="text-muted-foreground">Scan this QR code in your authenticator app.</p>
  {/if}
  <div hidden={qrUnavailable} role="img" aria-label="Authenticator setup QR code">
    <canvas bind:this={canvas} aria-hidden="true" class="max-w-full rounded-md border border-border bg-white"></canvas>
  </div>
</div>

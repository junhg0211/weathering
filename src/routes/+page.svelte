<script>
  let busy = $state(false);
  let dragging = $state(false);
  let error = $state('');

  async function weather(file) {
    if (!file || busy) return;

    busy = true;
    error = '';
    const source = URL.createObjectURL(file);

    try {
      const image = new Image();
      image.src = source;
      await image.decode();

      const canvas = document.createElement('canvas');
      canvas.width = image.naturalWidth;
      canvas.height = image.naturalHeight;
      const context = canvas.getContext('2d');

      if (!context) throw new Error('Canvas is unavailable');

      context.fillStyle = '#ffffff';
      context.fillRect(0, 0, canvas.width, canvas.height);
      context.drawImage(image, 0, 0);

      const jpeg = await new Promise((resolve) => canvas.toBlob(resolve, 'image/jpeg', 0.05));
      if (jpeg?.type !== 'image/jpeg') throw new Error('JPEG encoding failed');

      const url = URL.createObjectURL(jpeg);
      const link = document.createElement('a');
      link.href = url;
      link.download = file.name.replace(/\.[^.]+$/, '') + '-풍파.jpg';
      document.body.append(link);
      link.click();
      link.remove();
      setTimeout(() => URL.revokeObjectURL(url), 30_000);
    } catch {
      error = '이미지를 변환할 수 없어요. 다른 이미지로 다시 시도해 주세요.';
    } finally {
      URL.revokeObjectURL(source);
      busy = false;
    }
  }

  function select(event) {
    const input = event.currentTarget;
    const file = input.files?.[0];
    input.value = '';
    void weather(file);
  }

  function drop(event) {
    event.preventDefault();
    dragging = false;
    void weather(event.dataTransfer?.files[0]);
  }

  function paste(event) {
    const image = Array.from(event.clipboardData?.items ?? []).find(
      (item) => item.kind === 'file' && item.type.startsWith('image/')
    );
    const file = image?.getAsFile();
    if (!file) return;

    event.preventDefault();
    void weather(file);
  }
</script>

<svelte:window onpaste={paste} />

<svelte:head>
  <title>풍파</title>
</svelte:head>

<main>
  <div class="upload">
    <label
      class:dragging
      ondragover={(event) => {
        event.preventDefault();
        dragging = !busy;
      }}
      ondragleave={() => (dragging = false)}
      ondrop={drop}
    >
      <input type="file" accept="image/*" disabled={busy} onchange={select} />
      <span aria-hidden="true">↑</span>
      <span aria-live="polite">{busy ? '변환 중…' : '이미지 선택 · 드롭 · 붙여넣기'}</span>
    </label>
    {#if error}<p role="alert">{error}</p>{/if}
  </div>
</main>

<style>
  :global(body) {
    margin: 0;
    background: #faf9f6;
    color: #282722;
    font-family: system-ui, sans-serif;
  }

  main {
    box-sizing: border-box;
    min-height: 100svh;
    display: grid;
    place-items: center;
    padding: 24px;
  }

  .upload {
    position: relative;
    width: min(100%, 26rem);
  }

  label {
    position: relative;
    display: grid;
    place-content: center;
    justify-items: center;
    gap: 12px;
    min-height: 11rem;
    border: 1px dashed #98958b;
    border-radius: 8px;
    cursor: pointer;
  }

  label:hover,
  label.dragging {
    background: #eeece6;
  }

  label:focus-within {
    outline: 2px solid currentColor;
    outline-offset: 4px;
  }

  input {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    opacity: 0;
    cursor: inherit;
    pointer-events: none;
  }

  span[aria-hidden] {
    font-size: 1.5rem;
    line-height: 1;
  }

  p {
    position: absolute;
    inset-inline: 0;
    margin: 12px 0 0;
    color: #8b3029;
    font-size: 0.875rem;
    text-align: center;
  }
</style>

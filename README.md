
 <!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Carta para WhatsApp</title>
  <style>
    body { font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial; margin: 20px; background:#f7fafc; color:#0f172a; }
    .card { max-width:800px; margin:0 auto; background:white; border-radius:12px; padding:22px; box-shadow:0 6px 18px rgba(15,23,42,0.08); }
    h1 { margin:0 0 10px; font-size:20px; }
    label { display:block; margin-top:12px; font-weight:600; font-size:13px; }
    input[type="text"], textarea { width:100%; padding:10px; border-radius:8px; border:1px solid #e6e9ef; box-sizing:border-box; font-size:14px; }
    textarea { min-height:160px; resize:vertical; }
    .row { display:flex; gap:10px; margin-top:12px; }
    button { background:#16a34a; color:white; border:none; padding:10px 14px; border-radius:8px; cursor:pointer; font-weight:600; }
    button.secondary { background:#0ea5e9; }
    button.ghost { background:transparent; color:#0f172a; border:1px solid #e6e9ef; }
    .preview { white-space:pre-wrap; background:#f1f5f9; padding:14px; border-radius:8px; margin-top:12px; border:1px dashed #e6e9ef; }
    .small { font-size:13px; color:#475569; margin-top:8px; }
  </style>
</head>
<body>
  <div class="card">
    <h1>Generador de carta para WhatsApp</h1>
    <div class="small">Escribe tu carta — luego elige "Enviar por WhatsApp" o copia el texto para pegarlo directamente en la app.</div>

    <label>Para (nombre del destinatario)</label>
    <input id="toName" type="text" placeholder="Ej. Ana" value="Ana" />

    <label>Asunto (opcional)</label>
    <input id="subject" type="text" placeholder="Ej. Invitación" value="Invitación" />

    <label>Fecha</label>
    <input id="date" type="text" placeholder="Ej. 20 de septiembre de 2025" value="20 de septiembre de 2025" />

    <label>Cuerpo de la carta</label>
    <textarea id="body">Hola *{{to}}*,%0A%0AQuería invitarte a la reunión del próximo viernes. Será a las 6:00 p.m. en la oficina central.%0A%0APor favor confírmame tu asistencia.%0A%0ASaludos cordiales,%0A_David_</textarea>

    <div class="row">
      <button id="btnPreview" class="ghost">Actualizar vista previa</button>
      <button id="btnCopy" class="secondary">Copiar al portapapeles</button>
      <button id="btnWhatsApp">Enviar por WhatsApp</button>
      <button id="btnDownload" class="ghost">Descargar .txt</button>
    </div>

    <div class="small" style="margin-top:14px;">
      Vista previa (texto que se enviará). Recuerda que WhatsApp interpreta *negrita*, _cursiva_, ~tachado~ y `monoespacio`.
    </div>
    <div id="preview" class="preview" contenteditable="false"></div>

    <div class="small" style="margin-top:12px;">
      Uso rápido: abre el archivo en tu navegador y pulsa "Enviar por WhatsApp". Si usas móvil el enlace abrirá la app; en PC abrirá WhatsApp Web.
    </div>
  </div>

<script>
  // Helpers
  function encodeForUrl(text) {
    // Queremos preservar los marcadores de formato de WhatsApp; encodeURIComponent es suficiente.
    return encodeURIComponent(text);
  }

  function buildMessage() {
    // Tomar valores y construir el texto final (con saltos de línea)
    const to = document.getElementById('toName').value || '';
    const subject = document.getElementById('subject').value || '';
    const date = document.getElementById('date').value || '';
    // El cuerpo permite que el usuario use *negrita*, _cursiva_, ~tachado~ y `monoespacio`
    let bodyRaw = document.getElementById('body').value || '';

    // Reemplaza marcador {{to}} por nombre (si existe)
    bodyRaw = bodyRaw.replace(/\{\{to\}\}/g, to);

    // Construir carta legible (no alteramos los marcadores)
    let full = '';
    if (subject.trim()) full += subject + '\n';
    if (date.trim()) full += date + '\n\n';
    full += bodyRaw.replace(/%0A/g, '\n'); // si user pegó %0A (plantilla), convertir a salto
    return full;
  }

  function updatePreview() {
    const text = buildMessage();
    const previewEl = document.getElementById('preview');
    previewEl.textContent = text;
  }

  document.getElementById('btnPreview').addEventListener('click', updatePreview);

  document.getElementById('btnCopy').addEventListener('click', async () => {
    const text = buildMessage();
    try {
      await navigator.clipboard.writeText(text);
      alert('Texto copiado al portapapeles. Pégalo en WhatsApp.');
    } catch (err) {
      alert('No se pudo copiar automáticamente. Selecciona y copia manualmente la vista previa.');
    }
  });

  document.getElementById('btnWhatsApp').addEventListener('click', () => {
    const text = buildMessage();
    const encoded = encodeForUrl(text);
    // Detectar si estamos en desktop o móvil para elegir web o api endpoint
    const isMobile = /Android|iPhone|iPad|iPod|Windows Phone/i.test(navigator.userAgent);
    const base = isMobile ? 'https://api.whatsapp.com/send?text=' : 'https://web.whatsapp.com/send?text=';
    const url = base + encoded;
    window.open(url, '_blank');
  });

  document.getElementById('btnDownload').addEventListener('click', () => {
    const text = buildMessage();
    const blob = new Blob([text], { type: 'text/plain;charset=utf-8' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'carta_whatsapp.txt';
    document.body.appendChild(a);
    a.click();
    a.remove();
    URL.revokeObjectURL(url);
  });

  // Inicializar preview con ejemplo
  updatePreview();
</script>
</body>
</html>

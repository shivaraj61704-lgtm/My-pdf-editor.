 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pro PDF Editor</title>

<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf-lib/1.17.1/pdf-lib.min.js"></script>

<style>
:root {
  --blue:#1769e0;
  --dark:#102747;
  --bg:#f3f6fb;
  --border:#dce4ef;
}
* {box-sizing:border-box}
body {
  margin:0;
  font-family:Arial,sans-serif;
  background:var(--bg);
  color:#17253b;
}
header {
  background:linear-gradient(120deg,#102747,#1769e0);
  color:white;
  padding:17px 22px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:12px;
  flex-wrap:wrap;
}
header h2 {margin:0;font-size:21px}
header small {opacity:.8}
button,.upload-label {
  border:0;
  background:var(--blue);
  color:white;
  padding:10px 14px;
  border-radius:8px;
  cursor:pointer;
  font-weight:600;
  font-size:13px;
}
button:hover,.upload-label:hover {opacity:.88}
button.secondary {background:#e8eef7;color:#17365f}
button.danger {background:#d83d4b}
button.dark {background:#263c59}
input,select,textarea {
  width:100%;
  padding:9px;
  border:1px solid var(--border);
  border-radius:7px;
  margin:5px 0 10px;
  font-size:14px;
  background:white;
}
input[type="range"] {padding:0}
input[type="color"] {height:38px;padding:3px}
input[type="file"] {display:none}
label {font-size:12px;font-weight:700;color:#41536c}
.app {
  display:grid;
  grid-template-columns:290px 1fr;
  min-height:calc(100vh - 65px);
}
.sidebar {
  background:white;
  border-right:1px solid var(--border);
  padding:16px;
  overflow:auto;
}
.section {
  border-bottom:1px solid var(--border);
  padding-bottom:15px;
  margin-bottom:15px;
}
.section h3 {font-size:14px;margin:0 0 12px;color:#17365f}
.row {display:flex;gap:7px}
.row>* {flex:1;min-width:0}
.workspace {padding:18px;overflow:auto}
.toolbar {
  display:flex;
  flex-wrap:wrap;
  gap:8px;
  align-items:center;
  margin-bottom:15px;
  background:white;
  border:1px solid var(--border);
  border-radius:10px;
  padding:10px;
}
#pages {
  display:flex;
  flex-direction:column;
  align-items:center;
  gap:22px;
}
.page-wrap {
  position:relative;
  background:white;
  box-shadow:0 5px 25px #10274720;
  overflow:hidden;
  max-width:100%;
}
.page-wrap canvas {
  display:block;
  max-width:100%;
  height:auto;
}
.overlay-layer {
  position:absolute;
  inset:0;
  overflow:hidden;
}
.edit-object {
  position:absolute;
  min-width:25px;
  min-height:20px;
  cursor:move;
  touch-action:none;
  user-select:none;
  border:1px dashed transparent;
}
.edit-object.selected {border:1px dashed #1769e0}
.edit-object img {
  width:100%;
  height:100%;
  display:block;
  pointer-events:none;
  object-fit:fill;
}
.edit-object .object-text {
  width:100%;
  height:100%;
  white-space:pre-wrap;
  overflow:hidden;
  pointer-events:none;
}
.resize-handle {
  width:12px;
  height:12px;
  background:#1769e0;
  border:2px solid white;
  border-radius:50%;
  position:absolute;
  right:-6px;
  bottom:-6px;
  cursor:nwse-resize;
}
.empty {
  background:white;
  padding:60px 20px;
  text-align:center;
  border:2px dashed #b9c8dc;
  border-radius:15px;
  color:#60738e;
  max-width:650px;
  margin:50px auto;
}
.status {font-size:12px;color:#60738e;margin-top:8px}
.small {font-size:11px;color:#718198}
@media(max-width:800px) {
  .app {grid-template-columns:1fr}
  .sidebar {border-right:0;border-bottom:1px solid var(--border)}
  .workspace {padding:10px}
}
</style>
</head>

<body>

<header>
  <div>
    <h2>✦ PRO PDF EDITOR</h2>
    <small>Professional document editing workspace</small>
  </div>
  <label class="upload-label" for="pdfInput">＋ Open PDF</label>
  <input type="file" id="pdfInput" accept="application/pdf">
</header>

<div class="app">

<aside class="sidebar">

  <div class="section">
    <h3>📄 Document</h3>
    <label>Open PDF</label>
    <input type="file" id="pdfInput2" accept="application/pdf">
    <div class="row">
      <button class="secondary" onclick="addBlankPage()">＋ Blank page</button>
      <button class="danger" onclick="removeCurrentPage()">Remove page</button>
    </div>
    <p class="small" id="pageInfo">No document opened</p>
  </div>

  <div class="section">
    <h3>🖼 Insert Photo</h3>
    <label>Choose photo</label>
    <input type="file" id="imageInput" accept="image/png,image/jpeg">
    <button class="secondary" style="width:100%" onclick="document.getElementById('imageInput').click()">＋ Insert photo</button>
    <p class="small">Drag the photo to move it. Use the blue corner handle to resize.</p>
  </div>

  <div class="section">
    <h3>✍ Add Text</h3>
    <label>Text content</label>
    <textarea id="textContent" rows="3" placeholder="Enter your text"></textarea>
    <label>Text size</label>
    <input id="textSize" type="number" value="24" min="6" max="150">
    <label>Text colour</label>
    <input id="textColor" type="color" value="#17253b">
    <button style="width:100%" onclick="addText()">＋ Add text</button>
  </div>

  <div class="section">
    <h3>💧 Watermark Studio</h3>

    <label>Watermark text</label>
    <input id="watermarkText" value="MR MATHCOOL">

    <label>Font size</label>
    <input id="watermarkSize" type="range" min="15" max="130" value="65">
    <div class="small">Size: <span id="watermarkSizeValue">65</span> px</div>

    <label>Opacity</label>
    <input id="watermarkOpacity" type="range" min="5" max="100" value="22">
    <div class="small">Opacity: <span id="watermarkOpacityValue">22</span>%</div>

    <label>Rotation</label>
    <input id="watermarkRotation" type="range" min="-90" max="90" value="-35">
    <div class="small">Rotation: <span id="watermarkRotationValue">-35</span>°</div>

    <label>Watermark colour</label>
    <input id="watermarkColor" type="color" value="#1769e0">

    <label>Position</label>
    <select id="watermarkPosition">
      <option value="center">Center</option>
      <option value="top">Top</option>
      <option value="bottom">Bottom</option>
      <option value="left">Left</option>
      <option value="right">Right</option>
    </select>

    <label>Watermark style</label>
    <select id="watermarkStyle">
      <option value="single">Single watermark</option>
      <option value="repeat">Repeated pattern</option>
    </select>

    <button style="width:100%;margin-top:8px" onclick="addWatermark()">＋ Apply watermark</button>
    <button class="secondary" style="width:100%;margin-top:7px" onclick="updateSelectedWatermark()">Update selected watermark</button>
  </div>

  <div class="section">
    <h3>🎯 Selected Object</h3>
    <label>Width (%)</label>
    <input type="number" id="objectWidth" min="1" max="100" value="30">
    <label>Height (%)</label>
    <input type="number" id="objectHeight" min="1" max="100" value="15">
    <button class="secondary" style="width:100%" onclick="applyObjectSize()">Apply size</button>
    <button class="danger" style="width:100%;margin-top:7px" onclick="deleteSelected()">Delete selected object</button>
    <p class="small">Select an object on the page to edit its size or delete it.</p>
  </div>

</aside>

<main class="workspace">

  <div class="toolbar">
    <button class="secondary" onclick="previousPage()">← Previous</button>
    <span id="pageNumber">Page 0 / 0</span>
    <button class="secondary" onclick="nextPage()">Next →</button>
    <button class="secondary" onclick="zoomOut()">− Zoom</button>
    <button class="secondary" onclick="zoomIn()">＋ Zoom</button>
    <button onclick="downloadPDF()">⬇ Download PDF</button>
  </div>

  <div id="pages">
    <div class="empty">
      <h2>Welcome to Pro PDF Editor</h2>
      <p>Open a PDF to start editing.</p>
      <label class="upload-label" for="pdfInput">Choose PDF file</label>
    </div>
  </div>

  <p class="status" id="status">Ready.</p>
</main>
</div>

<script>
pdfjsLib.GlobalWorkerOptions.workerSrc =
'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';

const { PDFDocument, rgb, degrees, StandardFonts } = PDFLib;

let originalBytes = null;
let pdfDocument = null;
let currentPage = 1;
let zoom = 1;
let pageObjects = {};
let selectedObject = null;
let dragState = null;

const pagesContainer = document.getElementById("pages");

function setStatus(message) {
  document.getElementById("status").textContent = message;
}

function pageList() {
  return Object.keys(pageObjects).map(Number).sort((a,b)=>a-b);
}

function ensurePage(page) {
  if (!pageObjects[page]) pageObjects[page] = [];
  return pageObjects[page];
}

function loadFile(file) {
  if (!file) return;
  const reader = new FileReader();
  reader.onload = async function() {
    try {
      originalBytes = new Uint8Array(reader.result);
      pdfDocument = await pdfjsLib.getDocument({data: originalBytes}).promise;
      currentPage = 1;
      pageObjects = {};
      selectedObject = null;
      await renderAllPages();
      setStatus("PDF opened successfully.");
    } catch(e) {
      console.error(e);
      setStatus("Could not open this PDF. Try another PDF file.");
    }
  };
  reader.readAsArrayBuffer(file);
}

document.getElementById("pdfInput").addEventListener("change", e => loadFile(e.target.files[0]));
document.getElementById("pdfInput2").addEventListener("change", e => loadFile(e.target.files[0]));

async function renderAllPages() {
  if (!pdfDocument) return;

  pagesContainer.innerHTML = "";

  for (let pageNo = 1; pageNo <= pdfDocument.numPages; pageNo++) {
    const page = await pdfDocument.getPage(pageNo);
    const viewport = page.getViewport({scale: zoom});
    const canvas = document.createElement("canvas");
    const context = canvas.getContext("2d");

    canvas.width = viewport.width;
    canvas.height = viewport.height;
    canvas.style.width = viewport.width + "px";
    canvas.style.height = viewport.height + "px";

    const wrapper = document.createElement("div");
    wrapper.className = "page-wrap";
    wrapper.dataset.page = pageNo;
    wrapper.style.width = viewport.width + "px";
    wrapper.style.height = viewport.height + "px";

    const layer = document.createElement("div");
    layer.className = "overlay-layer";

    wrapper.appendChild(canvas);
    wrapper.appendChild(layer);
    pagesContainer.appendChild(wrapper);

    await page.render({canvasContext:context, viewport}).promise;
    renderObjects(pageNo, layer, viewport);
  }

  updatePageInfo();
}

function renderObjects(pageNo, layer, viewport) {
  layer.innerHTML = "";
  const objects = ensurePage(pageNo);

  objects.forEach(obj => {
    const el = document.createElement("div");
    el.className = "edit-object";
    el.dataset.id = obj.id;

    el.style.left = (obj.x * viewport.width) + "px";
    el.style.top = (obj.y * viewport.height) + "px";
    el.style.width = (obj.w * viewport.width) + "px";
    el.style.height = (obj.h * viewport.height) + "px";

    if (obj.type === "image") {
      const img = document.createElement("img");
      img.src = obj.data;
      el.appendChild(img);
    } else {
      const text = document.createElement("div");
      text.className = "object-text";
      text.textContent = obj.text;
      text.style.color = obj.color;
      text.style.fontSize = (obj.fontSize * zoom) + "px";
      text.style.fontWeight = obj.bold ? "bold" : "normal";
      text.style.opacity = obj.opacity ?? 1;
      text.style.transform = `rotate(${obj.rotation || 0}deg)`;
      text.style.transformOrigin = "center";
      el.appendChild(text);
    }

    if (selectedObject && selectedObject.id === obj.id && selectedObject.page === pageNo) {
      el.classList.add("selected");
      const handle = document.createElement("div");
      handle.className = "resize-handle";
      el.appendChild(handle);
    }

    el.addEventListener("pointerdown", e => startObjectDrag(e, obj, pageNo, el));
    layer.appendChild(el);
  });
}

function startObjectDrag(e, obj, pageNo, el) {
  e.preventDefault();
  e.stopPropagation();

  selectedObject = {id:obj.id, page:pageNo};

  const wrapper = el.closest(".page-wrap");
  const rect = wrapper.getBoundingClientRect();
  const isResize = e.target.classList.contains("resize-handle");

  dragState = {
    obj, pageNo, wrapper,
    startX:e.clientX,
    startY:e.clientY,
    startObjX:obj.x,
    startObjY:obj.y,
    startW:obj.w,
    startH:obj.h,
    pageWidth:rect.width,
    pageHeight:rect.height,
    isResize
  };

  el.setPointerCapture(e.pointerId);
  renderCurrentSelection();
}

function renderCurrentSelection() {
  const wrapper = document.querySelector(`.page-wrap[data-page="${currentPage}"]`);
  if (wrapper) renderObjects(currentPage, wrapper.querySelector(".overlay-layer"), {
    width:wrapper.clientWidth, height:wrapper.clientHeight
  });
}

document.addEventListener("pointermove", e => {
  if (!dragState) return;

  const d = dragState;
  const dx = (e.clientX - d.startX) / d.pageWidth;
  const dy = (e.clientY - d.startY) / d.pageHeight;

  if (d.isResize) {
    d.obj.w = Math.max(.04, Math.min(.95, d.startW + dx));
    d.obj.h = Math.max(.03, Math.min(.95, d.startH + dy));
  } else {
    d.obj.x = Math.max(0, Math.min(1-d.obj.w, d.startObjX + dx));
    d.obj.y = Math.max(0, Math.min(1-d.obj.h, d.startObjY + dy));
  }

  const wrapper = document.querySelector(`.page-wrap[data-page="${d.pageNo}"]`);
  if (wrapper) {
    renderObjects(d.pageNo, wrapper.querySelector(".overlay-layer"), {
      width:wrapper.clientWidth, height:wrapper.clientHeight
    });
  }
});

document.addEventListener("pointerup", () => {
  if (dragState) {
    dragState = null;
    setStatus("Object position updated.");
  }
});

function addObject(obj) {
  if (!pdfDocument) {
    alert("Open a PDF first.");
    return;
  }
  const item = {
    id: crypto.randomUUID ? crypto.randomUUID() : String(Date.now()+Math.random()),
    x:.25, y:.25, w:.35, h:.15,
    ...obj
  };
  ensurePage(currentPage).push(item);
  selectedObject = {id:item.id, page:currentPage};
  renderAllPages();
}

document.getElementById("imageInput").addEventListener("change", e => {
  const file = e.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = () => {
    const image = new Image();
    image.onload = () => {
      const ratio = image.height / image.width;
      const width = .35;
      addObject({
        type:"image",
        data:reader.result,
        w:width,
        h:Math.min(.6,width*ratio)
      });
      setStatus("Photo inserted. Drag it to move.");
    };
    image.src = reader.result;
  };
  reader.readAsDataURL(file);
  e.target.value = "";
});

function addText() {
  const text = document.getElementById("textContent").value.trim();
  if (!text) return alert("Enter some text first.");
  const size = Math.max(6, Number(document.getElementById("textSize").value) || 24);
  addObject({
    type:"text",
    text,
    fontSize:size,
    color:document.getElementById("textColor").value,
    w:.55,
    h:.14
  });
}

function addWatermark() {
  const text = document.getElementById("watermarkText").value.trim();
  if (!text) return alert("Enter watermark text.");

  const size = Number(document.getElementById("watermarkSize").value);
  const opacity = Number(document.getElementById("watermarkOpacity").value) / 100;
  const rotation = Number(document.getElementById("watermarkRotation").value);
  const color = document.getElementById("watermarkColor").value;
  const position = document.getElementById("watermarkPosition").value;
  const style = document.getElementById("watermarkStyle").value;

  let x=.15, y=.42, w=.7, h=.16;

  if (position==="top") y=.08;
  if (position==="bottom") y=.78;
  if (position==="left") {x=.02;y=.42;w=.65;}
  if (position==="right") {x=.33;y=.42;w=.65;}

  if (style==="single") {
    addObject({
      type:"text", text, fontSize:size, color, opacity,
      rotation, bold:true, x,y,w,h, isWatermark:true
    });
  } else {
    for (let row=0;row<3;row++) {
      for (let col=0;col<2;col++) {
        addObject({
          type:"text", text, fontSize:size*.65, color, opacity,
          rotation, bold:true,
          x:.05+col*.48, y:.12+row*.3, w:.45, h:.12,
          isWatermark:true
        });
      }
    }
  }
  setStatus("Watermark applied. You can drag and resize it.");
}

function updateSelectedWatermark() {
  if (!selectedObject) return alert("Select a watermark first.");
  const obj = ensurePage(selectedObject.page).find(o=>o.id===selectedObject.id);
  if (!obj || !obj.isWatermark) return alert("Select a watermark object.");

  obj.text = document.getElementById("watermarkText").value;
  obj.fontSize = Number(document.getElementById("watermarkSize").value);
  obj.opacity = Number(document.getElementById("watermarkOpacity").value)/100;
  obj.rotation = Number(document.getElementById("watermarkRotation").value);
  obj.color = document.getElementById("watermarkColor").value;
  renderAllPages();
}

["watermarkSize","watermarkOpacity","watermarkRotation"].forEach(id => {
  document.getElementById(id).addEventListener("input", e => {
    const output = id+"Value";
    document.getElementById(output).textContent = e.target.value;
  });
});

function deleteSelected() {
  if (!selectedObject) return alert("Select an object first.");
  pageObjects[selectedObject.page] = ensurePage(selectedObject.page)
    .filter(o=>o.id!==selectedObject.id);
  selectedObject = null;
  renderAllPages();
  setStatus("Object deleted.");
}

function applyObjectSize() {
  if (!selectedObject) return alert("Select an object first.");
  const obj = ensurePage(selectedObject.page).find(o=>o.id===selectedObject.id);
  if (!obj) return;

  obj.w = Math.max(.01, Math.min(1, Number(document.getElementById("objectWidth").value)/100));
  obj.h = Math.max(.01, Math.min(1, Number(document.getElementById("objectHeight").value)/100));
  renderAllPages();
}

function updatePageInfo() {
  document.getElementById("pageNumber").textContent =
    `Page ${currentPage} / ${pdfDocument.numPages}`;
  document.getElementById("pageInfo").textContent =
    `${pdfDocument.numPages} pages loaded`;
}

function previousPage() {
  if (!pdfDocument || currentPage<=1) return;
  currentPage--;
  scrollToPage(currentPage);
  updatePageInfo();
}

function nextPage() {
  if (!pdfDocument || currentPage>=pdfDocument.numPages) return;
  currentPage++;
  scrollToPage(currentPage);
  updatePageInfo();
}

function scrollToPage(n) {
  const el = document.querySelector(`.page-wrap[data-page="${n}"]`);
  if (el) el.scrollIntoView({behavior:"smooth",block:"start"});
}

function zoomIn() {
  if (!pdfDocument) return;
  zoom = Math.min(2.5,zoom+.15);
  renderAllPages();
}

function zoomOut() {
  if (!pdfDocument) return;
  zoom = Math.max(.4,zoom-.15);
  renderAllPages();
}

async function addBlankPage() {
  if (!pdfDocument) return alert("Open a PDF first.");
  const bytes = await PDFDocument.load(originalBytes);
  const first = bytes.getPages()[0];
  const size = first ? first.getSize() : {width:595,height:842};
  const newDoc = await PDFDocument.create();
  const copied = await newDoc.copyPages(bytes, bytes.getPages().map((_,i)=>i));
  copied.forEach(p=>newDoc.addPage(p));
  newDoc.addPage([size.width,size.height]);
  originalBytes = await newDoc.save();
  pdfDocument = await pdfjsLib.getDocument({data:originalBytes}).promise;
  currentPage = pdfDocument.numPages;
  renderAllPages();
  setStatus("Blank page added.");
}

async function removeCurrentPage() {
  if (!pdfDocument) return;
  if (pdfDocument.numPages<=1) return alert("A PDF must have at least one page.");
  const bytes = await PDFDocument.load(originalBytes);
  const newDoc = await PDFDocument.create();
  const indices = bytes.getPages().map((_,i)=>i).filter(i=>i!==currentPage-1);
  const copied = await newDoc.copyPages(bytes,indices);
  copied.forEach(p=>newDoc.addPage(p));
  originalBytes = await newDoc.save();
  pdfDocument = await pdfjsLib.getDocument({data:originalBytes}).promise;
  pageObjects = {};
  currentPage = Math.min(currentPage,pdfDocument.numPages);
  await renderAllPages();
  setStatus("Page removed.");
}

function hexToRgb(hex) {
  const v = hex.replace("#","");
  return rgb(
    parseInt(v.substring(0,2),16)/255,
    parseInt(v.substring(2,4),16)/255,
    parseInt(v.substring(4,6),16)/255
  );
}

async function downloadPDF() {
  if (!pdfDocument || !originalBytes) return alert("Open a PDF first.");

  try {
    setStatus("Preparing PDF...");
    const source = await PDFDocument.load(originalBytes);
    const output = await PDFDocument.create();
    const embeddedPages = await output.copyPages(source,source.getPages().map((_,i)=>i));
    embeddedPages.forEach(page=>output.addPage(page));

    const font = await output.embedFont(StandardFonts.Helvetica);
    const boldFont = await output.embedFont(StandardFonts.HelveticaBold);

    for (let i=0;i<output.getPageCount();i++) {
      const page = output.getPage(i);
      const {width,height} = page.getSize();
      const objects = ensurePage(i+1);

      for (const obj of objects) {
        const x = obj.x*width;
        const y = height-(obj.y*height)-(obj.h*height);
        const w = obj.w*width;
        const h = obj.h*height;

        if (obj.type==="text") {
          const fontSize = obj.fontSize || 24;
          const lines = String(obj.text).split("\n");
          const color = hexToRgb(obj.color || "#17253b");

          lines.forEach((line,index)=>{
            page.drawText(line,{
              x, y:y+h-(fontSize*1.2*(index+1))+fontSize*.2,
              size:fontSize,
              font:obj.bold ? boldFont : font,
              color,
              opacity:obj.opacity ?? 1,
              rotate:degrees(obj.rotation || 0)
            });
          });
        }

        if (obj.type==="image") {
          const dataUrl = obj.data;
          const base64 = dataUrl.split(",")[1];
          const binary = Uint8Array.from(atob(base64),c=>c.charCodeAt(0));
          let image;
          if (dataUrl.startsWith("data:image/png")) image = await output.embedPng(binary);
          else image = await output.embedJpg(binary);

          page.drawImage(image,{
            x,y,width:w,height:h
          });
        }
      }
    }

    const saved = await output.save();
    const blob = new Blob([saved],{type:"application/pdf"});
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = "edited-document.pdf";
    a.click();
    URL.revokeObjectURL(url);
    setStatus("Your edited PDF has been downloaded.");
  } catch(e) {
    console.error(e);
    setStatus("Export failed. Check the PDF and inserted images.");
    alert("PDF export failed. Please try again.");
  }
}
</script>
</body>
</html>

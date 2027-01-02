 [Uploading PRO_PDF_Studio_with_removal_tools.html…]()
<!doctype html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>PRO PDF Studio</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script><script src="https://cdnjs.cloudflare.com/ajax/libs/pdf-lib/1.17.1/pdf-lib.min.js"></script><script src="https://cdn.jsdelivr.net/npm/pptxgenjs@3.12.0/dist/pptxgen.bundle.js"></script>
<style>
:root{--b:#1769e0;--n:#102744;--bg:#f2f5fa;--line:#dce4ee}*{box-sizing:border-box}body{margin:0;background:var(--bg);font:14px Arial;color:#17283e}header{background:linear-gradient(110deg,#102744,#1769e0);color:white;padding:14px 18px;display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}.brand{font-weight:800;font-size:19px}.brand small{display:block;font-size:11px;font-weight:400;margin-top:4px}button,.pick{border:0;border-radius:7px;padding:9px 12px;background:var(--b);color:white;font-weight:700;font-size:12px;cursor:pointer}button.light,.pick.light{background:#e8eef7;color:#203b5c}button.red{background:#d64759}button:disabled{opacity:.4}input,select,textarea{width:100%;padding:8px;border:1px solid var(--line);border-radius:7px;font:13px Arial;background:white}input[type=color]{height:35px;padding:3px}input[type=file]{display:none}label{display:block;font-size:11px;font-weight:bold;color:#52647b;margin:8px 0 4px}.app{display:grid;grid-template-columns:270px 1fr;min-height:calc(100vh - 60px)}aside{background:white;border-right:1px solid var(--line);padding:13px;max-height:calc(100vh - 60px);overflow:auto}.panel{border-bottom:1px solid var(--line);padding-bottom:13px;margin-bottom:13px}.panel h3{font-size:13px;color:#18385e;margin:3px 0 9px}.row{display:flex;gap:6px}.row>*{flex:1;min-width:0}.grid{display:grid;grid-template-columns:1fr 1fr;gap:7px}main{padding:12px;min-width:0;overflow:auto}.toolbar{display:flex;gap:6px;align-items:center;flex-wrap:wrap;padding:9px;background:white;border:1px solid var(--line);border-radius:9px;margin-bottom:12px}.spacer{flex:1}.muted{font-size:11px;color:#65758b;line-height:1.45}#stage{display:flex;flex-direction:column;align-items:center;gap:20px;padding:10px;min-height:70vh}.page{position:relative;background:white;box-shadow:0 5px 24px #142b471c;line-height:0;max-width:100%}.page canvas{display:block;max-width:100%;height:auto}.overlay{position:absolute;inset:0;overflow:hidden;line-height:normal}.obj{position:absolute;border:1px solid transparent;cursor:move;user-select:none;touch-action:none}.obj.selected{border:1px dashed #1769e0}.obj img{width:100%;height:100%;object-fit:fill;display:block;pointer-events:none}.txt{width:100%;height:100%;white-space:pre-wrap;overflow:hidden;line-height:1.15;pointer-events:none}.handle{position:absolute;right:-6px;bottom:-6px;width:12px;height:12px;border-radius:50%;background:#1769e0;border:2px solid white;cursor:nwse-resize}.empty{max-width:620px;margin:55px auto;background:white;border:2px dashed #b9c9dc;border-radius:14px;padding:45px 20px;text-align:center;color:#64758c;line-height:1.5}.thumbs{display:flex;gap:5px;overflow:auto;margin-top:8px}.thumb{padding:7px 10px;border:1px solid var(--line);border-radius:6px;cursor:pointer;font-size:11px;white-space:nowrap}.thumb.active{border:2px solid var(--b);background:#edf4ff}#status{font-size:11px;color:#65758b;padding:8px}@media(max-width:850px){.app{grid-template-columns:1fr}aside{max-height:none;border-right:0;border-bottom:1px solid var(--line)}main{padding:8px}}
</style></head><body>
<header><div class="brand">✦ PRO PDF STUDIO<small>Professional browser-based PDF editor · optimized image history</small></div><label class="pick" for="pdfFile" style="margin:0">Open PDF</label><input id="pdfFile" type="file" accept="application/pdf"></header>
<div class="app"><aside>
<section class="panel"><h3>📄 Pages</h3><div class="row"><button class="light" id="addPage">＋ Blank</button><button class="light" id="duplicate">Duplicate</button></div><div class="row" style="margin-top:6px"><button class="light" id="up">Move up</button><button class="light" id="down">Move down</button><button class="red" id="remove">Delete</button></div><div class="thumbs" id="thumbs"></div><p class="muted" id="info">Open a PDF to begin.</p><label class="pick light" for="merge" style="display:block;text-align:center">Merge another PDF</label><input id="merge" type="file" accept="application/pdf"></section>
<section class="panel"><h3>🖼 Images / signature</h3><label class="pick light" for="image" style="display:block;text-align:center">Insert image</label><input id="image" type="file" accept="image/png,image/jpeg"><p class="muted">Drag an object to move it. Drag its blue corner to resize.</p></section>
<section class="panel"><h3>🏷️ Logo placement</h3>
<label class="pick light" for="logoFile" style="display:block;text-align:center">Select logo photo</label>
<input id="logoFile" type="file" accept="image/png,image/jpeg,image/webp,.png,.jpg,.jpeg,.webp">
<p class="muted" id="logoInfo">1. Select a PNG/JPG. 2. Add it to page 1. 3. Move and resize it. 4. Copy its placement to all pages.</p>
<div class="grid"><div><label>Logo width % (starting size)</label><input id="logoWidth" type="number" min="3" max="40" value="16"></div>
<div><label>Margin %</label><input id="logoMargin" type="number" min="0" max="20" value="4"></div></div>
<button id="addLogoFirst" style="width:100%;margin-top:7px">Add / reset logo on page 1</button>
<button id="applyLogo" class="light" style="width:100%;margin-top:7px">Copy page 1 placement to all pages</button>
<p class="muted">The logo keeps its original proportions. Its position and size are fitted within each page, including pages with different dimensions.</p>
</section>
<section class="panel"><h3>✍ Text</h3>
<label>Text</label><textarea id="text" rows="3" placeholder="Enter text"></textarea>
<div class="grid"><div><label>Font size</label><input id="size" type="number" value="24" min="5" max="160"></div><div><label>Text colour</label><input id="color" type="color" value="#17283e"></div></div>
<div class="grid"><div><label>Font</label><select id="font"><option value="Helvetica">Helvetica</option><option value="TimesRoman">Times</option><option value="Courier">Courier</option></select></div><div><label>Style</label><select id="bold"><option value="no">Normal</option><option value="yes">Bold</option></select></div></div>
<div class="grid"><div><label>Background colour</label><input id="textBgColor" type="color" value="#fff2a8"></div><div style="display:flex;align-items:end"><label style="display:flex;align-items:center;gap:6px;margin:8px 0"><input id="textBgEnabled" type="checkbox" style="width:auto"> Enable background</label></div></div>
<button id="addText" style="width:100%;margin-top:7px">＋ Add text on page 1</button>
<button id="applyTextAll" class="light" style="width:100%;margin-top:7px">Copy page 1 text placement to all pages</button>
<p class="muted" id="textInfo">Add text on page 1, move and resize it, then copy the same text and styling to every page. Background colour is optional.</p>
</section>
<section class="panel"><h3>💧 Advanced watermark</h3><label>Watermark text</label><input id="wmText" value="MR MATHCOOL"><div class="grid"><div><label>Font size</label><input id="wmSize" type="number" value="58"></div><div><label>Opacity %</label><input id="wmOpacity" type="number" value="22" min="1" max="100"></div><div><label>Rotation °</label><input id="wmRotate" type="number" value="-35"></div><div><label>Colour</label><input id="wmColor" type="color" value="#1769e0"></div></div><label>Pattern</label><select id="wmPattern"><option value="single">Single large watermark</option><option value="repeat">Repeated diagonal pattern</option></select><label>Apply to</label><select id="wmScope"><option value="all">All pages</option><option value="current">Current page</option></select><button id="watermark" style="width:100%;margin-top:8px">Apply watermark</button>
<div class="row" style="margin-top:7px"><button class="light" id="removeWatermarks">Remove added watermarks</button><button class="light" id="removeTextObjects">Remove added text</button></div>
<label>Removal scope</label><select id="removeScope"><option value="current">Current page</option><option value="all">All pages</option></select>
<p class="muted">These buttons remove watermarks/text added inside this editor. For text or watermarks already embedded in the original PDF, use the cover-area tool below. It visually hides the selected area; it does not erase the original PDF data.</p>
<button class="light" id="addCover" style="width:100%;margin-top:5px">＋ Add cover area (hide existing text/watermark)</button>
</section>
<section class="panel"><h3>🎯 Selected object</h3><div class="grid"><div><label>Width %</label><input id="objW" type="number" value="35"></div><div><label>Height %</label><input id="objH" type="number" value="15"></div></div><button class="light" id="applySize" style="width:100%">Apply size</button><div class="row" style="margin-top:6px"><button class="light" id="front">Bring forward</button><button class="light" id="back">Send backward</button></div><button class="red" id="deleteObj" style="width:100%;margin-top:6px">Delete selected object</button></section>
<section class="panel"><h3>📊 PowerPoint creator</h3><p class="muted">Create a new editable PPTX presentation. This creates slides from your entries; it does not import and edit every object in an existing PPTX.</p><label>Slide title</label><input id="pptTitle" value="My presentation"><label>Slide body</label><textarea id="pptBody" rows="3" placeholder="Slide text"></textarea><button id="pptAdd" class="light" style="width:100%;margin-top:6px">＋ Add slide</button><button id="pptDownload" style="width:100%;margin-top:6px">Download PPTX</button><p class="muted" id="pptInfo">0 slides</p></section><section class="panel"><h3>↶ History</h3><div class="row"><button class="light" id="undo">Undo</button><button class="light" id="redo">Redo</button></div></section>
</aside><main><div class="toolbar"><button class="light" id="prev">← Prev</button><span id="pageLabel" class="muted">Page 0 / 0</span><button class="light" id="next">Next →</button><button class="light" id="zoomOut">−</button><span id="zoomLabel" class="muted">100%</span><button class="light" id="zoomIn">＋</button><span class="spacer"></span><button id="download">⬇ Download edited PDF</button></div><div id="stage"><div class="empty"><h2>Welcome to PRO PDF STUDIO</h2><p>Open a PDF to add text, images, signatures and watermarks, manage pages, then download your edited document. Only the selected page is rendered at a time to reduce memory use.</p><label class="pick" for="pdfFile" style="display:inline-block">Choose PDF</label></div></div><div id="status">Ready. Files are processed in your browser.</div></main></div>
<script>
pdfjsLib.GlobalWorkerOptions.workerSrc='https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';const {PDFDocument,StandardFonts,rgb,degrees}=PDFLib;let bytes=null,pdf=null,page=1,zoom=1,objects={},selected=null,drag=null,undoStack=[],redoStack=[],sourceFile=null,pdfBlobUrl=null,previewCanvas=null;const $=id=>document.getElementById(id),stage=$('stage');function say(s){$('status').textContent=s}function list(){return objects['p'+page]||(objects['p'+page]=[])}function cloneObjects(src=objects){
 const copy={};
 for(const [key,items] of Object.entries(src)) copy[key]=(items||[]).map(o=>({...o}));
 return copy;
}
function snap(){
 // Snapshot only small object metadata; image data URLs are shared immutable strings.
 undoStack.push(cloneObjects());
 if(undoStack.length>20)undoStack.shift();
 redoStack=[];
}
function restore(snapshot){objects=cloneObjects(snapshot);selected=null;render()}function uid(){return Math.random().toString(36).slice(2)+Date.now().toString(36)}function rgbHex(h){return rgb(parseInt(h.slice(1,3),16)/255,parseInt(h.slice(3,5),16)/255,parseInt(h.slice(5,7),16)/255)}function active(){return selected?(objects['p'+selected.page]||[]).find(o=>o.id===selected.id):null}
async function openPdfBlob(blob){
 if(pdf){try{await pdf.destroy();}catch(_){} pdf=null;}
 if(pdfBlobUrl){URL.revokeObjectURL(pdfBlobUrl);pdfBlobUrl=null;}
 pdfBlobUrl=URL.createObjectURL(blob);
 const task=pdfjsLib.getDocument({
  url:pdfBlobUrl,
  disableAutoFetch:true,
  disableStream:true,
  disableRange:true,
  maxImageSize:12000000,
  isEvalSupported:false,
  useSystemFonts:true
 });
 pdf=await task.promise;
}
async function ensureBytes(){
 if(bytes)return bytes;
 if(!sourceFile)throw new Error('The original PDF data is unavailable. Please reopen the PDF.');
 bytes=new Uint8Array(await sourceFile.arrayBuffer());
 return bytes;
}
$('pdfFile').onchange=async e=>{
 const f=e.target.files[0];if(!f)return;
 try{
  say('Opening PDF in low-memory mode…');
  bytes=null;sourceFile=f;objects={};selected=null;undoStack=[];redoStack=[];page=1;zoom=1;
  await openPdfBlob(f);
  await render();
  say('PDF opened in low-memory mode. Original file remains unchanged.');
 }catch(err){
  console.error(err);say('Could not open PDF. It may be damaged, password protected, or too large for this browser.');
  alert('Could not open this PDF. Try a smaller or compressed copy, or use a desktop PDF editor for very large files.');
 }
 e.target.value='';
};
async function render(){
 if(!pdf)return;
 // Release the previous preview canvas before allocating another one.
 if(previewCanvas){previewCanvas.width=1;previewCanvas.height=1;previewCanvas=null;}
 stage.innerHTML='';
 let p=null;
 try{
  p=await pdf.getPage(page);
  const displayVp=p.getViewport({scale:zoom});
  const baseVp=p.getViewport({scale:1});
  // Keep preview memory bounded even for oversized/scanned pages.
  const maxSide=1200,maxPixels=1800000;
  const safeScale=Math.min(zoom,maxSide/baseVp.width,maxSide/baseVp.height,Math.sqrt(maxPixels/(baseVp.width*baseVp.height)));
  const renderVp=p.getViewport({scale:Math.max(.08,safeScale)});
  const c=document.createElement('canvas'),ctx=c.getContext('2d',{alpha:false});
  c.width=Math.max(1,Math.ceil(renderVp.width));c.height=Math.max(1,Math.ceil(renderVp.height));
  c.style.width=displayVp.width+'px';c.style.height=displayVp.height+'px';previewCanvas=c;
  const wrap=document.createElement('div');wrap.className='page';wrap.dataset.page=page;
  wrap.style.width=displayVp.width+'px';wrap.style.height=displayVp.height+'px';
  const ov=document.createElement('div');ov.className='overlay';
  wrap.append(c,ov);stage.append(wrap);
  const task=p.render({canvasContext:ctx,viewport:renderVp});
  await task.promise;
  draw(page,ov,displayVp);
  $('pageLabel').textContent=`Page ${page} / ${pdf.numPages}`;
  $('info').textContent=pdf.numPages+' page(s) loaded — low-memory single-page preview';
  $('zoomLabel').textContent=Math.round(zoom*100)+'%';
  thumbs();
 }finally{
  if(p){try{p.cleanup();}catch(_){}}
  if(pdf){try{pdf.cleanup();}catch(_){}}
 }
}
function draw(n,layer,vp){layer.innerHTML='';(objects['p'+n]||[]).forEach(o=>{let el=document.createElement('div');el.className='obj'+(selected&&selected.id===o.id&&selected.page===n?' selected':'');Object.assign(el.style,{left:o.x*vp.width+'px',top:o.y*vp.height+'px',width:o.w*vp.width+'px',height:o.h*vp.height+'px'});if(o.type==='cover'){Object.assign(el.style,{background:o.coverColor||'#ffffff',border:'1px dashed #d64759'});}
else if(o.type==='image'){let im=document.createElement('img');im.src=o.data;el.append(im);}else{let t=document.createElement('div');t.className='txt';t.textContent=o.text;Object.assign(t.style,{color:o.color,fontSize:o.size*zoom+'px',fontFamily:o.font||'Arial',fontWeight:o.bold?'bold':'normal',opacity:o.opacity??1,transform:`rotate(${o.rotation||0}deg)`,background:o.bgEnabled?(o.bgColor||'#fff2a8'):'transparent',padding:o.bgEnabled?'3px':'0',boxSizing:'border-box'});el.append(t);}if(selected&&selected.id===o.id&&selected.page===n){let h=document.createElement('div');h.className='handle';el.append(h);}el.onpointerdown=e=>startDrag(e,o,n,el);layer.append(el);});}
function startDrag(e,o,n,el){e.preventDefault();e.stopPropagation();selected={id:o.id,page:n};let r=el.closest('.page').getBoundingClientRect();drag={o,n,x:o.x,y:o.y,w:o.w,h:o.h,sx:e.clientX,sy:e.clientY,pw:r.width,ph:r.height,resize:e.target.classList.contains('handle'),moved:false,before:cloneObjects()};draw(n,el.closest('.overlay'),{width:el.closest('.page').clientWidth,height:el.closest('.page').clientHeight});}
document.addEventListener('pointermove',e=>{if(!drag)return;let d=drag,dx=(e.clientX-d.sx)/d.pw,dy=(e.clientY-d.sy)/d.ph;if(Math.abs(dx)+Math.abs(dy)>.001)d.moved=true;if(d.resize){
 if(d.o.isLogo&&d.o.imageAspect){
  const pageAspect=d.pw/d.ph;
  let nw=Math.max(.02,Math.min(1-d.o.x,d.w+dx));
  let nh=nw*pageAspect/d.o.imageAspect;
  if(nh>1-d.o.y){nh=1-d.o.y;nw=nh*d.o.imageAspect*pageAspect;}
  d.o.w=nw;d.o.h=Math.max(.02,nh);
 }else{
  d.o.w=Math.max(.02,Math.min(1-d.o.x,d.w+dx));
  d.o.h=Math.max(.02,Math.min(1-d.o.y,d.h+dy));
 }
}else{d.o.x=Math.max(0,Math.min(1-d.o.w,d.x+dx));d.o.y=Math.max(0,Math.min(1-d.o.h,d.y+dy));}let p=document.querySelector(`.page[data-page="${d.n}"]`);if(p)draw(d.n,p.querySelector('.overlay'),{width:p.clientWidth,height:p.clientHeight});});document.addEventListener('pointerup',()=>{if(drag){if(drag.moved){undoStack.push(drag.before);if(undoStack.length>50)undoStack.shift();redoStack=[];say('Object moved/resized.');}drag=null;}});
function add(o){if(!pdf)return alert('Open a PDF first.');snap();let v={id:uid(),x:.25,y:.25,w:.35,h:.15,...o};list().push(v);selected={id:v.id,page};render();}
$('image').onchange=async e=>{let f=e.target.files[0];if(!f)return;if(!['image/png','image/jpeg'].includes(f.type)){alert('Use PNG or JPG images.');return;}let data=await new Promise((res,rej)=>{let r=new FileReader();r.onload=()=>res(r.result);r.onerror=rej;r.readAsDataURL(f)}),im=new Image();im.onload=()=>{let w=.38;add({type:'image',data,w,h:Math.min(.65,w*im.height/im.width)});say('Image added. Drag to move and use the corner handle to resize.');};im.src=data;e.target.value='';};
let logoData=null,logoImageAspect=1;
$('logoFile').addEventListener('change',async e=>{
 const input=e.currentTarget;
 const f=input.files && input.files[0];
 if(!f)return;
 const fileName=f.name||'logo image';
 const ext=(fileName.split('.').pop()||'').toLowerCase();
 const supported=['image/png','image/jpeg','image/webp'].includes((f.type||'').toLowerCase()) ||
                 ['png','jpg','jpeg','webp'].includes(ext);
 if(!supported){
  alert('Please choose a PNG, JPG, JPEG, or WEBP logo image.');
  input.value='';
  return;
 }
 $('logoInfo').textContent='Loading logo…';
 say('Loading logo image…');
 try{
  // Read the selected file once, then decode it before releasing the file input.
  const originalData=await new Promise((resolve,reject)=>{
   const reader=new FileReader();
   reader.onload=()=>resolve(reader.result);
   reader.onerror=()=>reject(reader.error||new Error('File read failed'));
   reader.readAsDataURL(f);
  });
  const im=new Image();
  await new Promise((resolve,reject)=>{
   im.onload=resolve;
   im.onerror=()=>reject(new Error('Browser could not decode this image'));
   im.src=originalData;
  });
  if(!im.naturalWidth||!im.naturalHeight)throw new Error('Image has invalid dimensions');
  logoImageAspect=im.naturalWidth/im.naturalHeight;

  // Downsample only very large logos; preserve transparency for PNG/WEBP.
  const maxDim=1600;
  const scale=Math.min(1,maxDim/Math.max(im.naturalWidth,im.naturalHeight));
  let finalData=originalData;
  if(scale<1){
   const canvas=document.createElement('canvas');
   canvas.width=Math.max(1,Math.round(im.naturalWidth*scale));
   canvas.height=Math.max(1,Math.round(im.naturalHeight*scale));
   const ctx=canvas.getContext('2d');
   if(!ctx)throw new Error('Could not create image canvas');
   ctx.drawImage(im,0,0,canvas.width,canvas.height);
   const outputType=(f.type==='image/png'||f.type==='image/webp')?f.type:'image/jpeg';
   const blob=await new Promise((resolve,reject)=>{
    canvas.toBlob(b=>b?resolve(b):reject(new Error('Image compression failed')),outputType,0.9);
   });
   finalData=await new Promise((resolve,reject)=>{
    const reader=new FileReader();
    reader.onload=()=>resolve(reader.result);
    reader.onerror=()=>reject(reader.error||new Error('Optimized image read failed'));
    reader.readAsDataURL(blob);
   });
   canvas.width=1;canvas.height=1;
  }
  logoData=finalData;
  $('logoInfo').textContent='Logo ready: '+fileName+'. Click “Add / reset logo on page 1”.';
  say('Logo selected and ready.');
  im.src='';
 }catch(err){
  console.error('Logo selection error:',err);
  logoData=null;
  $('logoInfo').textContent='Could not load logo. Choose a JPG or PNG image and try again.';
  alert('Could not load this logo. Try opening the JPG/PNG in Photos and saving it again.');
 }finally{
  input.value='';
 }
});
async function logoBoxForPage(n,source){
 const pg=await pdf.getPage(n),vp=pg.getViewport({scale:1});
 const pageAspect=vp.width/vp.height;
 const w=Math.min(source.w,.95);
 const h=w*pageAspect/logoImageAspect;
 const margin=0.005;
 return {x:Math.max(0,Math.min(1-w,source.x)),y:Math.max(0,Math.min(1-h,source.y)),w,h};
}
$('addLogoFirst').onclick=async()=>{
 if(!pdf)return alert('Open a PDF first.');
 if(!logoData)return alert('Select a logo photo first.');
 try{
  page=1;
  const pg=await pdf.getPage(1),vp=pg.getViewport({scale:1});
  const pageAspect=vp.width/vp.height;
  let w=Math.min(.4,Math.max(.03,(+$('logoWidth').value||16)/100));
  const margin=Math.max(0,Math.min(.2,(+$('logoMargin').value||0)/100));
  w=Math.min(w,(1-2*margin)*logoImageAspect/pageAspect);
  const h=w*pageAspect/logoImageAspect;
  const x=Math.max(0,Math.min(1-w,1-margin-w));
  const y=Math.max(0,Math.min(1-h,margin));
  snap();
  const arr=objects['p1']||(objects['p1']=[]);
  // Replace only the logo created by this tool; leave ordinary inserted images untouched.
  const kept=arr.filter(o=>!o.isLogo);
  const item={id:uid(),type:'image',data:logoData,x,y,w,h,isLogo:true,imageAspect:logoImageAspect};
  kept.push(item);objects['p1']=kept;
  selected={id:item.id,page:1};
  await render();
  $('logoInfo').textContent='Logo is on page 1. Drag it to move; drag its blue corner to resize. The logo keeps its proportions and stays inside the page. Then click “Copy page 1 placement to all pages”.';
  say('Logo added to page 1. Adjust it before copying to all pages.');
 }catch(err){console.error(err);alert('Could not add the logo to page 1.');}
};
$('applyLogo').onclick=async()=>{
 if(!pdf)return alert('Open a PDF first.');
 const candidates=(objects['p1']||[]).filter(o=>o.isLogo);
 if(!candidates.length)return alert('Add a logo to page 1 first.');
 const source=candidates[candidates.length-1];
 try{
  snap();
  // Keep the selected logo's physical aspect ratio and relative placement on every page.
  for(let n=2;n<=pdf.numPages;n++){
   const pg=await pdf.getPage(n),vp=pg.getViewport({scale:1});
   const pageAspect=vp.width/vp.height;
   const aspect=source.imageAspect||logoImageAspect;
   const w=Math.min(source.w,.95,(.99*aspect)/pageAspect);
   const h=w*pageAspect/aspect;
   const x=Math.max(0,Math.min(1-w,source.x));
   const y=Math.max(0,Math.min(1-h,source.y));
   const arr=objects['p'+n]||(objects['p'+n]=[]);
   objects['p'+n]=arr.filter(o=>!o.isLogo);
   objects['p'+n].push({...source,id:uid(),x,y,w,h,imageAspect:source.imageAspect||logoImageAspect});
  }
  selected=null;
  await render();
  say('Page 1 logo placement copied to all '+pdf.numPages+' pages. Logos are fitted inside each page.');
 }catch(err){console.error(err);say('Could not apply the logo to every page.');alert('Could not apply the logo to every page.');}
};
$('addText').onclick=()=>{
 if(!pdf)return alert('Open a PDF first.');
 const value=$('text').value.trim();if(!value)return alert('Enter text.');
 page=1;
 const bgEnabled=$('textBgEnabled').checked;
 const item={type:'text',text:value,size:Math.max(5,Math.min(160,+$('size').value||24)),color:$('color').value,font:$('font').value,bold:$('bold').value==='yes',bgEnabled,bgColor:$('textBgColor').value,isPageText:true,w:.55,h:.15};
 snap();
 const arr=objects['p1']||(objects['p1']=[]);
 objects['p1']=arr.filter(o=>!o.isPageText);
 const v={id:uid(),x:.22,y:.42,...item};
 objects['p1'].push(v);selected={id:v.id,page:1};
 render();
 $('textInfo').textContent='Text added to page 1. Drag it to move and use the blue corner to resize. Then copy its placement to all pages.';
 say('Text added to page 1. Adjust it before copying to all pages.');
};
$('applyTextAll').onclick=async()=>{
 if(!pdf)return alert('Open a PDF first.');
 const candidates=(objects['p1']||[]).filter(o=>o.isPageText);
 if(!candidates.length)return alert('Add text on page 1 first.');
 const source=candidates[candidates.length-1];
 snap();
 for(let n=2;n<=pdf.numPages;n++){
  const pg=await pdf.getPage(n),vp=pg.getViewport({scale:1});
  const w=Math.min(source.w,.98),h=Math.min(source.h,.98);
  const x=Math.max(0,Math.min(1-w,source.x));
  const y=Math.max(0,Math.min(1-h,source.y));
  const arr=objects['p'+n]||(objects['p'+n]=[]);
  objects['p'+n]=arr.filter(o=>!o.isPageText);
  objects['p'+n].push({...source,id:uid(),x,y,w,h});
 }
 selected=null;
 await render();
 $('textInfo').textContent='Page 1 text, position, size, font and background copied to all '+pdf.numPages+' pages.';
 say('Page 1 text placement copied to all '+pdf.numPages+' pages.');
};
$('watermark').onclick=()=>{if(!pdf)return alert('Open a PDF first.');let text=$('wmText').value.trim();if(!text)return alert('Enter watermark text.');snap();let pages=$('wmScope').value==='all'?Array.from({length:pdf.numPages},(_,i)=>i+1):[page],size=Math.max(8,+$('wmSize').value||58),opacity=Math.max(.01,Math.min(1,(+$('wmOpacity').value||22)/100)),rotation=+$('wmRotate').value||-35,color=$('wmColor').value;pages.forEach(n=>{let a=objects['p'+n]||(objects['p'+n]=[]),positions=$('wmPattern').value==='repeat'?Array.from({length:8},(_,i)=>({x:.04+(i%2)*.49,y:.04+Math.floor(i/2)*.24,w:.46,h:.12})):[{x:.12,y:.42,w:.76,h:.16}];positions.forEach(pos=>a.push({id:uid(),type:'text',text,size,color,opacity,rotation,bold:true,isWatermark:true,...pos}));});render();say('Watermark applied to '+pages.length+' page(s).');};
// Remove only objects created by this editor; original PDF content is not altered here.
function removeEditorObjects(kind){
 if(!pdf)return alert('Open a PDF first.');
 const scope=$('removeScope').value;
 const pages=scope==='all'?Array.from({length:pdf.numPages},(_,i)=>i+1):[page];
 const predicate=kind==='watermark'?o=>o.isWatermark: o=>o.type==='text'&&!o.isWatermark;
 const count=pages.reduce((n,p)=>n+(objects['p'+p]||[]).filter(predicate).length,0);
 if(!count)return alert(kind==='watermark'?'No editor-added watermarks found in the selected scope.':'No editor-added text found in the selected scope.');
 snap();
 pages.forEach(p=>{objects['p'+p]=(objects['p'+p]||[]).filter(o=>!predicate(o));});
 selected=null;render();
 say('Removed '+count+' editor-added '+(kind==='watermark'?'watermark(s).':'text object(s).'));
}
$('removeWatermarks').onclick=()=>removeEditorObjects('watermark');
$('removeTextObjects').onclick=()=>removeEditorObjects('text');
$('addCover').onclick=()=>{
 if(!pdf)return alert('Open a PDF first.');
 add({type:'cover',coverColor:'#ffffff',x:.2,y:.35,w:.4,h:.12});
 say('Cover area added. Drag it over existing text or a watermark, then resize it with the blue corner. This visually covers content; it does not securely erase underlying PDF data.');
};
$('deleteObj').onclick=()=>{if(!selected)return alert('Select an object first.');snap();objects['p'+selected.page]=(objects['p'+selected.page]||[]).filter(o=>o.id!==selected.id);selected=null;render();};$('applySize').onclick=()=>{let o=active();if(!o)return alert('Select an object.');snap();o.w=Math.max(.01,Math.min(1-o.x,(+$('objW').value||35)/100));o.h=Math.max(.01,Math.min(1-o.y,(+$('objH').value||15)/100));render();};function layer(d){if(!selected)return;let a=objects['p'+selected.page],i=a.findIndex(o=>o.id===selected.id),j=i+d;if(j<0||j>=a.length)return;snap();[a[i],a[j]]=[a[j],a[i]];render();}$('front').onclick=()=>layer(1);$('back').onclick=()=>layer(-1);
document.addEventListener('keydown',e=>{if((e.key==='Delete'||e.key==='Backspace')&&selected&&!['INPUT','TEXTAREA'].includes(document.activeElement.tagName))$('deleteObj').click();if((e.ctrlKey||e.metaKey)&&e.key.toLowerCase()==='z')$('undo').click();if((e.ctrlKey||e.metaKey)&&e.key.toLowerCase()==='y')$('redo').click();});$('undo').onclick=()=>{if(!undoStack.length)return;redoStack.push(cloneObjects());restore(undoStack.pop());say('Undo.');};$('redo').onclick=()=>{if(!redoStack.length)return;undoStack.push(cloneObjects());restore(redoStack.pop());say('Redo.');};
$('prev').onclick=()=>{if(pdf&&page>1){page--;render();}};$('next').onclick=()=>{if(pdf&&page<pdf.numPages){page++;render();}};$('zoomIn').onclick=()=>{if(pdf){zoom=Math.min(1.5,zoom+.1);render();}};$('zoomOut').onclick=()=>{if(pdf){zoom=Math.max(.4,zoom-.1);render();}};function thumbs(){
 $('thumbs').innerHTML='';
 if(!pdf)return;
 const first=Math.max(1,page-5),last=Math.min(pdf.numPages,page+5);
 if(first>1){let s=document.createElement('span');s.className='thumb';s.textContent='…';$('thumbs').append(s);}
 for(let n=first;n<=last;n++){
  let b=document.createElement('div');b.className='thumb'+(n===page?' active':'');
  b.textContent='Page '+n;b.onclick=()=>{page=n;render();};$('thumbs').append(b);
 }
 if(last<pdf.numPages){let s=document.createElement('span');s.className='thumb';s.textContent='…';$('thumbs').append(s);}
}
async function changeDoc(fn){
 if(!pdf)return;
 try{
  say('Updating PDF…');
  const src=await ensureBytes();
  let d=await PDFDocument.load(src);
  await fn(d);
  bytes=await d.save();sourceFile=null;
  await openPdfBlob(new Blob([bytes],{type:'application/pdf'}));
  selected=null;page=Math.min(page,pdf.numPages);await render();
 }catch(err){console.error(err);say('PDF update failed. The file may be too large for available memory.');alert('Could not update this PDF. Try a smaller/compressed file.');}
}
$('addPage').onclick=()=>changeDoc(d=>{d.addPage([595.28,841.89]);});$('duplicate').onclick=async()=>{if(!pdf)return;let old=cloneObjects(),copy=(objects['p'+page]||[]).map(o=>({...o}));await changeDoc(async d=>{let [p]=await d.copyPages(d,[page-1]);d.insertPage(page,p);});let next={};for(let i=1;i<=pdf.numPages;i++){if(i<=page)next['p'+i]=old['p'+i]||[];else next['p'+i]=old['p'+(i-1)]||[];}next['p'+(page+1)]=copy;objects=next;page=page+1;await render();};$('remove').onclick=async()=>{if(!pdf||pdf.numPages<=1)return alert('A PDF must contain at least one page.');let old=cloneObjects();await changeDoc(d=>d.removePage(page-1));let next={};for(let i=1;i<=pdf.numPages;i++){if(i<page)next['p'+i]=old['p'+i]||[];else next['p'+i]=old['p'+(i+1)]||[];}objects=next;await render();};async function swap(dir){
 if(!pdf)return;let target=page-1+dir;if(target<0||target>=pdf.numPages)return;
 try{
  const src=await ensureBytes();let d=await PDFDocument.load(src),pages=d.getPages();
  let out=await PDFDocument.create(),order=pages.map((_,i)=>i);
  [order[page-1],order[target]]=[order[target],order[page-1]];
  let cp=await out.copyPages(d,order);cp.forEach(p=>out.addPage(p));
  bytes=await out.save();sourceFile=null;
  await openPdfBlob(new Blob([bytes],{type:'application/pdf'}));
  let oa=objects['p'+page]||[],ob=objects['p'+(target+1)]||[];
  objects['p'+page]=ob;objects['p'+(target+1)]=oa;page=target+1;await render();
 }catch(err){console.error(err);alert('Could not reorder pages. This PDF may be too large for available memory.');}
} $('up').onclick=()=>swap(-1);$('down').onclick=()=>swap(1);
$('merge').onchange=async e=>{
 let f=e.target.files[0];if(!f||!pdf)return alert('Open the main PDF first.');
 try{
  say('Merging PDFs…');
  const src=await ensureBytes();
  let extra=await PDFDocument.load(await f.arrayBuffer()),d=await PDFDocument.load(src);
  let cp=await d.copyPages(extra,extra.getPageIndices());cp.forEach(p=>d.addPage(p));
  bytes=await d.save();sourceFile=null;
  await openPdfBlob(new Blob([bytes],{type:'application/pdf'}));
  await render();say('PDFs merged.');
 }catch(err){console.error(err);alert('Merge failed. This operation may need more memory than the browser has available.');}
 e.target.value='';
};
let pptx=null,pptCount=0;function initPpt(){pptx=new pptxgen();pptx.layout='LAYOUT_WIDE';pptx.author='PRO PDF Studio';pptx.subject='Presentation';pptx.title='My presentation';pptx.theme={headFontFace:'Aptos Display',bodyFontFace:'Aptos',lang:'en-US'};pptCount=0;}function addPptSlide(){if(!pptx)initPpt();let s=pptx.addSlide();s.background={color:'FFFFFF'};let title=$('pptTitle').value||('Slide '+(pptCount+1)),body=$('pptBody').value;s.addText(title,{x:.65,y:.45,w:12,h:.75,fontFace:'Aptos Display',fontSize:28,bold:true,color:'17365F'});if(body)s.addText(body,{x:.8,y:1.55,w:11.5,h:5,fontFace:'Aptos',fontSize:19,color:'26384F',breakLine:false,fit:'shrink'});pptCount++;$('pptInfo').textContent=pptCount+' slides';say('PowerPoint slide added.');} $('pptAdd').onclick=addPptSlide;$('pptDownload').onclick=async()=>{if(!pptx)initPpt();if(!pptCount)addPptSlide();try{await pptx.writeFile({fileName:'presentation.pptx'});say('PowerPoint downloaded.');}catch(e){console.error(e);alert('Could not create the PPTX file.');}};
$('download').onclick=async()=>{
 if(!pdf||(!bytes&&!sourceFile))return alert('Open a PDF first.');
 // Ask for the output filename at the final download step.
 let chosen=prompt('Enter a name for your downloaded PDF:', 'edited-document');
 if(chosen===null)return;
 chosen=chosen.trim().replace(/[\\\\/:*?"<>|]/g,'-').replace(/\\.pdf$/i,'').trim();
 if(!chosen)chosen='edited-document';
 try{
  say('Preparing final PDF…');
  let d=await PDFDocument.load(await ensureBytes());
  let normal=await d.embedFont(StandardFonts.Helvetica),bold=await d.embedFont(StandardFonts.HelveticaBold),times=await d.embedFont(StandardFonts.TimesRoman),courier=await d.embedFont(StandardFonts.Courier);
  for(let i=0;i<d.getPageCount();i++){
   let p=d.getPage(i),{width,height}=p.getSize();
   for(let o of objects['p'+(i+1)]||[]){
    let x=o.x*width,y=height-(o.y+o.h)*height,w=o.w*width,h=o.h*height;
    if(o.type==='cover'){
     p.drawRectangle({x,y,width:w,height:h,color:rgbHex(o.coverColor||'#ffffff'),borderColor:rgbHex('#d64759'),borderWidth:0.5});
    }else if(o.type==='text'){
     let f=o.font==='TimesRoman'?times:o.font==='Courier'?courier:(o.bold?bold:normal),sz=o.size||24;
     if(o.bgEnabled)p.drawRectangle({x,y,width:w,height:h,color:rgbHex(o.bgColor||'#fff2a8'),opacity:1,rotate:degrees(o.rotation||0)});
     String(o.text).split(/\\r?\\n/).forEach((line,k)=>p.drawText(line,{x:x+(o.bgEnabled?4:0),y:y+h-sz*(k+1)-(o.bgEnabled?3:0),size:sz,font:f,color:rgbHex(o.color||'#17283e'),opacity:o.opacity??1,rotate:degrees(o.rotation||0)}));
    }else if(o.type==='image'){
     let raw=o.data.split(',')[1],bin=Uint8Array.from(atob(raw),c=>c.charCodeAt(0)),im=o.data.startsWith('data:image/png')?await d.embedPng(bin):await d.embedJpg(bin);
     p.drawImage(im,{x,y,width:w,height:h});
    }
   }
  }
  let result=await d.save(),blob=new Blob([result],{type:'application/pdf'}),url=URL.createObjectURL(blob),a=document.createElement('a');
  a.href=url;a.download=chosen+'.pdf';document.body.append(a);a.click();a.remove();
  setTimeout(()=>URL.revokeObjectURL(url),1500);
  say('Download complete: '+chosen+'.pdf');
 }catch(err){console.error(err);say('PDF export failed.');alert('Export failed. Some secured or unusual PDFs may not be supported.');}
};
</script></body></html>

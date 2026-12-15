<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>PRO PDF & PPT EDITOR</title>

<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf-lib/1.17.1/pdf-lib.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>

<style>
*{box-sizing:border-box}
body{margin:0;background:#f3f6fc;color:#172b4d;font-family:Arial,sans-serif}
header{height:65px;background:white;border-bottom:1px solid #e2e8f0;display:flex;align-items:center;justify-content:space-between;padding:0 20px;position:sticky;top:0;z-index:5}
.logo{display:flex;align-items:center;gap:10px;font-weight:bold}
.logo-icon{background:#155eef;color:white;padding:10px 14px;border-radius:9px;font-size:20px}
.logo small{display:block;font-size:9px;color:#8794a7;margin-top:3px}
button{cursor:pointer;border:0;border-radius:7px;padding:10px 13px;font-weight:bold}
.primary{background:#155eef;color:white}
.secondary{background:#edf2fa;color:#28436c}
button:disabled{opacity:.5;cursor:not-allowed}
.home{max-width:1050px;margin:65px auto;padding:20px;display:grid;grid-template-columns:1fr 390px;gap:35px;align-items:center}
h1{font-size:45px;line-height:1.1}
h1 span{color:#155eef}
.home p{color:#738198;line-height:1.7}
.drop{background:white;border:2px dashed #b9cbe6;border-radius:15px;text-align:center;padding:35px 20px}
.drop.drag{background:#eaf2ff;border-color:#155eef}
.drop h2{font-size:20px}
.drop p{font-size:13px}
.workspace{height:calc(100vh - 65px);display:grid;grid-template-columns:205px 1fr 180px}
.hidden{display:none!important}
aside{background:white;padding:13px;overflow:auto}
.left{border-right:1px solid #e2e8f0}
.right{border-left:1px solid #e2e8f0}
aside h3{font-size:12px;color:#8491a5}
.tabs{display:flex;background:#edf2fa;padding:3px;border-radius:8px;margin-bottom:15px}
.tabs button{flex:1;background:transparent}
.tabs button.active{background:white;color:#155eef}
.tools button{width:100%;text-align:left;background:transparent;color:#50627c;margin:2px 0;font-size:12px}
.tools button:hover{background:#edf4ff;color:#155eef}
.editor{display:flex;flex-direction:column;min-width:0}
.toolbar{height:60px;background:white;border-bottom:1px solid #e2e8f0;display:flex;align-items:center;justify-content:space-between;padding:10px 15px}
.toolbar small{display:block;color:#8794a7;margin-top:4px}
.preview{flex:1;overflow:auto;display:flex;justify-content:center;align-items:flex-start;padding:25px}
.preview canvas{max-width:100%;height:auto;background:white;box-shadow:0 5px 20px #0002}
.empty{text-align:center;margin:auto;color:#8996a9}
.empty strong{font-size:48px}
.status{background:white;padding:9px 13px;border-top:1px solid #e2e8f0;display:flex;justify-content:space-between;font-size:10px;color:#8794a7}
#pageList{display:grid;grid-template-columns:1fr 1fr;gap:7px}
.thumb{border:1px solid #e2e8f0;background:white;padding:5px;border-radius:6px;font-size:10px}
.thumb.selected{border:2px solid #155eef;background:#edf4ff}
.thumb canvas{width:100%;height:85px;object-fit:contain}
.slide-thumb{height:85px;display:grid;place-items:center;background:#f4f6fa;color:#66758d}
.modal{position:fixed;inset:0;background:#102a5688;display:grid;place-items:center;padding:15px;z-index:10}
.modal-box{background:white;width:min(400px,100%);padding:23px;border-radius:13px}
.modal-box input{width:100%;padding:11px;margin:8px 0 15px;border:1px solid #dce3ed;border-radius:7px}
.modal-box label{font-size:12px;font-weight:bold}
.modal-actions{display:flex;justify-content:flex-end;gap:8px;margin-top:15px}
.toast{position:fixed;bottom:20px;left:50%;transform:translateX(-50%);background:#102a56;color:white;padding:12px 18px;border-radius:8px;opacity:0;pointer-events:none;z-index:20}
.toast.show{opacity:1}
@media(max-width:750px){
.home{grid-template-columns:1fr;margin:20px auto}
h1{font-size:36px}
.workspace{grid-template-columns:1fr;grid-template-rows:auto 1fr}
.left{border:0;border-bottom:1px solid #ddd;padding:7px}
.left h3,.right{display:none}
.tools{display:flex;overflow-x:auto;gap:4px}
.tools button{min-width:105px;text-align:center;background:#f1f5fb}
.editor{min-height:0}
}
</style>
</head>

<body>
<header>
 <div class="logo">
  <div class="logo-icon">P</div>
  <div>PRO PDF & PPT EDITOR<small>DOCUMENT WORKSPACE</small></div>
 </div>
 <div>
  <button class="secondary" onclick="resetApp()">New</button>
  <button class="primary" id="download" disabled onclick="download()">Download ↓</button>
 </div>
</header>

<section class="home" id="home">
 <div>
  <p style="color:#155eef;font-weight:bold;letter-spacing:2px">YOUR DOCUMENT STUDIO</p>
  <h1>Edit documents.<br><span>Make them yours.</span></h1>
  <p>Professional PDF and PowerPoint editing in one place. Open, edit, arrange and download your documents.</p>
  <p>✓ PDF editing &nbsp; ✓ PPTX editing<br>✓ Watermarks &nbsp; ✓ Photo insertion</p>
 </div>
 <div class="drop" id="drop">
  <div style="font-size:42px;color:#155eef">↑</div>
  <h2>Drop your files here</h2>
  <p>PDF and PowerPoint (.pptx)</p>
  <button class="primary" onclick="document.getElementById('files').click()">Choose files</button>
  <input id="files" type="file" accept=".pdf,.pptx" multiple hidden>
  <p>Your files stay in your browser.</p>
 </div>
</section>

<section class="workspace hidden" id="workspace">
 <aside class="left">
  <h3>WORKSPACE TOOLS</h3>
  <div class="tabs">
   <button id="pdfTab" class="active" onclick="switchMode('pdf')">PDF</button>
   <button id="pptTab" onclick="switchMode('ppt')">PPT</button>
  </div>

  <div class="tools" id="pdfTools">
   <h3>PDF TOOLS</h3>
   <button onclick="watermark()">◈ Watermark all pages</button>
   <button onclick="addText()">T Add text</button>
   <button onclick="document.getElementById('photo').click()">▧ Insert photo</button>
   <button onclick="addBlank()">＋ Add blank page</button>
   <button onclick="removePage()">− Remove page</button>
   <button onclick="document.getElementById('merge').click()">⇄ Merge PDF</button>
  </div>

  <div class="tools hidden" id="pptTools">
   <h3>PPT TOOLS</h3>
   <button onclick="watermark()">◈ Watermark all slides</button>
   <button onclick="addText()">T Add text</button>
   <button onclick="document.getElementById('pptPhoto').click()">▧ Insert photo</button>
   <button onclick="addSlide()">＋ Add slide</button>
   <button onclick="duplicateSlide()">▣ Duplicate slide</button>
   <button onclick="removeSlide()">− Remove slide</button>
  </div>

  <input id="photo" type="file" accept="image/png,image/jpeg" hidden>
  <input id="pptPhoto" type="file" accept="image/png,image/jpeg" hidden>
  <input id="merge" type="file" accept=".pdf" multiple hidden>
 </aside>

 <section class="editor">
  <div class="toolbar">
   <div><b id="filename">Document</b><small id="info">Ready</small></div>
   <div>
    <button class="secondary" onclick="zoom(-.1)">−</button>
    <span id="zoomText">100%</span>
    <button class="secondary" onclick="zoom(.1)">+</button>
   </div>
  </div>
  <div class="preview" id="preview">
   <div class="empty"><strong>▤</strong><h3>Document preview</h3><p>Choose a page or slide.</p></div>
  </div>
  <div class="status"><span id="status">Ready</span><span id="count">0 pages</span></div>
 </section>

 <aside class="right">
  <h3 id="pageTitle">PAGES</h3>
  <div id="pageList"></div>
  <br>
  <button class="secondary" onclick="move(-1)">↑ Move up</button>
  <button class="secondary" onclick="move(1)">↓ Move down</button>
 </aside>
</section>

<div class="modal hidden" id="modal">
 <div class="modal-box">
  <h3 id="modalTitle">Edit document</h3>
  <div id="modalBody"></div>
  <div class="modal-actions">
   <button class="secondary" onclick="closeModal()">Cancel</button>
   <button class="primary" onclick="applyModal()">Apply</button>
  </div>
 </div>
</div>
<div class="toast" id="toast"></div>

<script>
pdfjsLib.GlobalWorkerOptions.workerSrc =
"https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js";

const {PDFDocument,StandardFonts,rgb,degrees}=PDFLib;
const $=id=>document.getElementById(id);

let mode="pdf",pdf=null,ppt=null,pages=[],slides=[],selected=0,scale=1;
let filename="",action=null;

function message(s){
 $("toast").textContent=s;
 $("toast").classList.add("show");
 setTimeout(()=>$("toast").classList.remove("show"),2500);
}
function status(s){$("status").textContent=s}

$("files").onchange=async e=>{
 for(const f of e.target.files)await openFile(f);
 e.target.value="";
};

const drop=$("drop");
["dragenter","dragover"].forEach(n=>drop.addEventListener(n,e=>{
 e.preventDefault();drop.style.background="#eaf2ff";
}));
["dragleave","drop"].forEach(n=>drop.addEventListener(n,e=>{
 e.preventDefault();drop.style.background="white";
}));
drop.addEventListener("drop",async e=>{
 for(const f of e.dataTransfer.files)await openFile(f);
});

async function openFile(f){
 try{
  filename=f.name;
  if(/\.pdf$/i.test(f.name)){
   pdf=await PDFDocument.load(await f.arrayBuffer());
   pages=pdf.getPages().map((_,i)=>i);
   ppt=null;setMode("pdf");
  }else if(/\.pptx$/i.test(f.name)){
   ppt=await JSZip.loadAsync(f);
   await loadSlides();pdf=null;setMode("ppt");
  }else throw Error("Select PDF or PPTX.");
  selected=0;
  $("home").classList.add("hidden");
  $("workspace").classList.remove("hidden");
  $("download").disabled=false;
  $("filename").textContent=filename;
  $("info").textContent="Document opened";
  await renderList();await render();
  message("Document opened");
 }catch(e){console.error(e);message(e.message||"File could not be opened")}
}

function setMode(m){
 mode=m;
 $("pdfTools").classList.toggle("hidden",m!=="pdf");
 $("pptTools").classList.toggle("hidden",m!=="ppt");
 $("pdfTab").classList.toggle("active",m==="pdf");
 $("pptTab").classList.toggle("active",m==="ppt");
 $("pageTitle").textContent=m==="pdf"?"PAGES":"SLIDES";
}

function switchMode(m){
 if((m==="pdf"&&!pdf)||(m==="ppt"&&!ppt)){
  message("Open a "+(m==="pdf"?"PDF":"PPTX")+" file first.");return;
 }
 setMode(m);selected=0;renderList();render();
}

async function render(){
 const area=$("preview");area.innerHTML="";
 if(mode==="pdf"&&pdf&&pages.length){
  const loaded=await pdfjsLib.getDocument({data:await pdf.save()}).promise;
  const p=await loaded.getPage(pages[selected]+1);
  const vp=p.getViewport({scale});
  const c=document.createElement("canvas");
  c.width=vp.width;c.height=vp.height;
  await p.render({canvasContext:c.getContext("2d"),viewport:vp}).promise;
  area.append(c);
 }else if(mode==="ppt"&&slides.length){
  const box=document.createElement("div");
  box.style.cssText="width:min(750px,95%);aspect-ratio:16/9;background:white;box-shadow:0 5px 20px #0002;display:grid;place-items:center;color:#60718b;text-align:center";
  box.textContent="PowerPoint slide "+(selected+1)+" · Original slide content preserved in file";
  area.append(box);
 }
 $("count").textContent=(mode==="pdf"?pages.length+" pages":slides.length+" slides");
}

async function renderList(){
 const list=$("pageList");list.innerHTML="";
 const arr=mode==="pdf"?pages:slides;
 for(let i=0;i<arr.length;i++){
  const b=document.createElement("button");
  b.className="thumb"+(i===selected?" selected":"");
  const mini=document.createElement("div");
  mini.className="slide-thumb";
  mini.textContent=(mode==="pdf"?"Page ":"Slide ")+(i+1);
  b.append(mini);
  b.onclick=()=>{selected=i;renderList();render()};
  list.append(b);
 }
 if(mode==="pdf")await thumbnails();
}

async function thumbnails(){
 const loaded=await pdfjsLib.getDocument({data:await pdf.save()}).promise;
 for(let i=0;i<pages.length;i++){
  const p=await loaded.getPage(pages[i]+1);
  const vp=p.getViewport({scale:.2});
  const c=document.createElement("canvas");
  c.width=vp.width;c.height=vp.height;
  const b=$("pageList").children[i];
  b.replaceChild(c,b.firstChild);
  await p.render({canvasContext:c.getContext("2d"),viewport:vp}).promise;
 }
}

function showModal(title,html,fn){
 $("modalTitle").textContent=title;
 $("modalBody").innerHTML=html;
 $("modal").classList.remove("hidden");
 action=fn;
}
function closeModal(){$("modal").classList.add("hidden");action=null}
async function applyModal(){
 try{if(action)await action();closeModal()}
 catch(e){console.error(e);message(e.message||"Operation failed")}
}

function watermark(){
 showModal("Watermark all pages / slides",`
 <label>Watermark text</label>
 <input id="wm" value="MR MATHCOOL">
 <label>Font size</label><input id="wms" type="number" value="42">
 <label>Opacity (0.05 to 1)</label><input id="wmo" type="number" min=".05" max="1" step=".05" value=".2">
 `,async()=>{
  const t=$("wm").value.trim(),size=Number($("wms").value)||42;
  const opacity=Math.min(1,Math.max(.05,Number($("wmo").value)||.2));
  if(!t)throw Error("Enter watermark text");
  if(mode==="pdf"){
   const font=await pdf.embedFont(StandardFonts.HelveticaBold);
   pdf.getPages().forEach(p=>{
    const d=p.getSize();
    p.drawText(t,{x:d.width*.12,y:d.height*.48,size,font,color:rgb(.3,.4,.6),opacity,rotate:degrees(35)});
   });
  }else{
   for(const s of slides)await addSlideText(s.path,t,size,"777777",opacity);
  }
  await render();status("Watermark applied");message("Watermark applied");
 });
}

function addText(){
 showModal("Add text",`
 <label>Text</label><input id="txt" placeholder="Enter text">
 <label>Font size</label><input id="sz" type="number" value="24">
 <label>Colour (HEX)</label><input id="clr" value="173B70">
 `,async()=>{
  const t=$("txt").value.trim(),size=Number($("sz").value)||24;
  const color=$("clr").value.replace("#","");
  if(!t)throw Error("Enter text");
  if(!/^[0-9a-f]{6}$/i.test(color))throw Error("Invalid HEX colour");
  if(mode==="pdf"){
   const font=await pdf.embedFont(StandardFonts.Helvetica);
   pdf.getPages()[pages[selected]].drawText(t,{x:50,y:70,size,font,color:hex(color)});
  }else await addSlideText(slides[selected].path,t,size,color,1);
  await render();message("Text added");
 });
}
function hex(h){return rgb(parseInt(h.slice(0,2),16)/255,parseInt(h.slice(2,4),16)/255,parseInt(h.slice(4,6),16)/255)}

$("photo").onchange=async e=>{
 const f=e.target.files[0];if(!f)return;
 try{
  const bytes=await f.arrayBuffer();
  const img=f.type==="image/png"?await pdf.embedPng(bytes):await pdf.embedJpg(bytes);
  const p=pdf.getPages()[pages[selected]],d=img.scale(.35);
  const factor=Math.min(1,300/d.width,250/d.height);
  p.drawImage(img,{x:50,y:50,width:d.width*factor,height:d.height*factor});
  await render();message("Photo inserted");
 }catch(err){message("Choose JPG or PNG")}
 e.target.value="";
};

function addBlank(){
 pdf.addPage();pages=pdf.getPages().map((_,i)=>i);
 selected=pages.length-1;renderList();render();message("Blank page added");
}
function removePage(){
 if(pages.length<=1){message("Keep at least one page");return}
 pdf.removePage(pages[selected]);pages=pdf.getPages().map((_,i)=>i);
 selected=Math.min(selected,pages.length-1);renderList();render();message("Page removed");
}
$("merge").onchange=async e=>{
 try{
  for(const f of e.target.files){
   const other=await PDFDocument.load(await f.arrayBuffer());
   const copied=await pdf.copyPages(other,other.getPageIndices());
   copied.forEach(p=>pdf.addPage(p));
  }
  pages=pdf.getPages().map((_,i)=>i);renderList();render();message("PDF merged");
 }catch(err){message("Could not merge PDF")}
 e.target.value="";
};

// PPTX slide package operations
async function loadSlides(){
 const xml=await ppt.file("ppt/presentation.xml").async("text");
 const relxml=await ppt.file("ppt/_rels/presentation.xml.rels").async("text");
 const relDoc=new DOMParser().parseFromString(relxml,"application/xml");
 const rels={};
 [...relDoc.getElementsByTagName("Relationship")].forEach(r=>rels[r.getAttribute("Id")]=r.getAttribute("Target"));
 const doc=new DOMParser().parseFromString(xml,"application/xml");
 slides=[...doc.getElementsByTagName("p:sldId")].map(el=>{
  const target=rels[el.getAttribute("r:id")];
  return {path:target.startsWith("/")?target.slice(1):"ppt/"+target.replace(/^\.\//,"")};
 });
}

async function addSlideText(path,text,size,color,opacity){
 let xml=await ppt.file(path).async("text");
 const safe=text.replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;");
 const shape=`
 <p:sp><p:nvSpPr><p:cNvPr id="${Date.now()%100000}" name="Added Text"/><p:cNvSpPr/><p:nvPr/></p:nvSpPr>
 <p:spPr><a:xfrm><a:off x="600000" y="600000"/><a:ext cx="5000000" cy="900000"/></a:xfrm><a:prstGeom prst="rect"><a:avLst/></a:prstGeom><a:noFill/></p:spPr>
 <p:txBody><a:bodyPr/><a:lstStyle/><a:p><a:r><a:rPr lang="en-US" sz="${size*100}"><a:solidFill><a:srgbClr val="${color}"><a:alpha val="${Math.round(opacity*100000)}"/></a:srgbClr></a:solidFill></a:rPr><a:t>${safe}</a:t></a:r></a:p></p:txBody></p:sp>`;
 ppt.file(path,xml.replace("</p:spTree>",shape+"</p:spTree>"));
}

async function getRels(){
 const xml=await ppt.file("ppt/_rels/presentation.xml.rels").async("text");
 return new DOMParser().parseFromString(xml,"application/xml");
}

async function saveOrder(){
 const xml=await ppt.file("ppt/presentation.xml").async("text");
 const doc=new DOMParser().parseFromString(xml,"application/xml");
 const rels=await getRels(),list=doc.getElementsByTagName("p:sldIdLst")[0];
 while(list.firstChild)list.removeChild(list.firstChild);
 slides.forEach((s,i)=>{
  const target=s.path.replace(/^ppt\//,"");
  const rel=[...rels.getElementsByTagName("Relationship")].find(r=>r.getAttribute("Target")===target);
  if(!rel)throw Error("Missing slide relationship");
  const item=doc.createElement("p:sldId");
  item.setAttribute("id",String(256+i));item.setAttribute("r:id",rel.getAttribute("Id"));
  list.appendChild(item);
 });
 ppt.file("ppt/presentation.xml",new XMLSerializer().serializeToString(doc));
}

async function addSlide(){
 if(!slides.length)return;
 const source=slides[0].path,path="ppt/slides/slide"+Date.now()+".xml";
 let xml=await ppt.file(source).async("text");
 xml=xml.replace(/<p:cSld[\s\S]*?<\/p:cSld>/,`<p:cSld><p:spTree><p:nvGrpSpPr><p:cNvPr id="1" name=""/><p:cNvGrpSpPr/><p:nvPr/></p:nvGrpSpPr><p:grpSpPr><a:xfrm><a:off x="0" y="0"/><a:ext cx="0" cy="0"/><a:chOff x="0" y="0"/><a:chExt cx="0" cy="0"/></a:xfrm></p:grpSpPr></p:spTree></p:cSld>`);
 ppt.file(path,xml);
 const srcRel="ppt/slides/_rels/"+source.split("/").pop()+".rels";
 const newRel="ppt/slides/_rels/"+path.split("/").pop()+".rels";
 if(ppt.file(srcRel))ppt.file(newRel,await ppt.file(srcRel).async("text"));
 const rels=await getRels(),id="rId"+Date.now();
 const rel=rels.createElement("Relationship");
 rel.setAttribute("Id",id);rel.setAttribute("Type","http://schemas.openxmlformats.org/officeDocument/2006/relationships/slide");
 rel.setAttribute("Target",path.replace("ppt/",""));rels.documentElement.appendChild(rel);
 ppt.file("ppt/_rels/presentation.xml.rels",new XMLSerializer().serializeToString(rels));
 const ct=await ppt.file("[Content_Types].xml").async("text");
 ppt.file("[Content_Types].xml",ct.replace("</Types>",`<Override PartName="/${path}" ContentType="application/vnd.openxmlformats-officedocument.presentationml.slide+xml"/></Types>`));
 slides.push({path});await saveOrder();selected=slides.length-1;renderList();render();message("Slide added");
}

async function duplicateSlide(){
 const src=slides[selected].path,path="ppt/slides/slide"+Date.now()+".xml";
 ppt.file(path,await ppt.file(src).async("text"));
 const sr="ppt/slides/_rels/"+src.split("/").pop()+".rels";
 if(ppt.file(sr))ppt.file("ppt/slides/_rels/"+path.split("/").pop()+".rels",await ppt.file(sr).async("text"));
 const rels=await getRels(),rel=rels.createElement("Relationship");
 rel.setAttribute("Id","rId"+Date.now());rel.setAttribute("Type","http://schemas.openxmlformats.org/officeDocument/2006/relationships/slide");
 rel.setAttribute("Target",path.replace("ppt/",""));rels.documentElement.appendChild(rel);
 ppt.file("ppt/_rels/presentation.xml.rels",new XMLSerializer().serializeToString(rels));
 const ct=await ppt.file("[Content_Types].xml").async("text");
 ppt.file("[Content_Types].xml",ct.replace("</Types>",`<Override PartName="/${path}" ContentType="application/vnd.openxmlformats-officedocument.presentationml.slide+xml"/></Types>`));
 slides.splice(selected+1,0,{path});selected++;await saveOrder();renderList();render();message("Slide duplicated");
}

async function removeSlide(){
 if(slides.length<=1){message("Keep at least one slide");return}
 const s=slides.splice(selected,1)[0];ppt.remove(s.path);
 ppt.remove("ppt/slides/_rels/"+s.path.split("/").pop()+".rels");
 const rels=await getRels();
 const rel=[...rels.getElementsByTagName("Relationship")].find(r=>r.getAttribute("Target")===s.path.replace("ppt/",""));
 if(rel)rel.parentNode.removeChild(rel);
 ppt.file("ppt/_rels/presentation.xml.rels",new XMLSerializer().serializeToString(rels));
 selected=Math.min(selected,slides.length-1);await saveOrder();renderList();render();message("Slide removed");
}

$("pptPhoto").onchange=async e=>{
 const f=e.target.files[0];if(!f)return;
 try{
  const data=await f.arrayBuffer(),ext=f.type==="image/png"?"png":"jpeg";
  const media="ppt/media/image_editor_"+Date.now()+"."+ext;
  ppt.file(media,data);
  const path=slides[selected].path;
  const relPath="ppt/slides/_rels/"+path.split("/").pop()+".rels";
  const relxml=ppt.file(relPath)?await ppt.file(relPath).async("text"):'<Relationships xmlns="http://schemas.openxmlformats.org/package/2006/relationships"></Relationships>';
  const doc=new DOMParser().parseFromString(relxml,"application/xml"),rid="rIdPhoto"+Date.now();
  const rel=doc.createElement("Relationship");
  rel.setAttribute("Id",rid);rel.setAttribute("Type","http://schemas.openxmlformats.org/officeDocument/2006/relationships/image");
  rel.setAttribute("Target","../media/"+media.split("/").pop());doc.documentElement.appendChild(rel);
  ppt.file(relPath,new XMLSerializer().serializeToString(doc));
  let xml=await ppt.file(path).async("text");
  const pic=`<p:pic><p:nvPicPr><p:cNvPr id="${Date.now()%100000}" name="Inserted image"/><p:cNvPicPr/><p:nvPr/></p:nvPicPr><p:blipFill><a:blip r:embed="${rid}"/><a:stretch><a:fillRect/></a:stretch></p:blipFill><p:spPr><a:xfrm><a:off x="1000000" y="1000000"/><a:ext cx="4000000" cy="2500000"/></a:xfrm><a:prstGeom prst="rect"><a:avLst/></a:prstGeom></p:spPr></p:pic>`;
  ppt.file(path,xml.replace("</p:spTree>",pic+"</p:spTree>"));
  const ct=await ppt.file("[Content_Types].xml").async("text");
  if(!new RegExp('Extension="'+ext+'"').test(ct)){
   ppt.file("[Content_Types].xml",ct.replace("</Types>",`<Default Extension="${ext}" ContentType="${f.type}"/></Types>`));
  }
  message("Photo added to PPTX");
 }catch(err){console.error(err);message("Photo insertion failed")}
 e.target.value="";
};

function move(d){
 const arr=mode==="pdf"?pages:slides,n=selected+d;
 if(n<0||n>=arr.length)return;
 [arr[selected],arr[n]]=[arr[n],arr[selected]];
 selected=n;
 if(mode==="ppt")saveOrder();
 renderList();render();
}
function zoom(d){
 scale=Math.min(2.5,Math.max(.4,scale+d));
 $("zoomText").textContent=Math.round(scale*100)+"%";render();
}

async function download(){
 try{
  status("Preparing download...");
  let blob,name;
  if(mode==="pdf"){
   blob=new Blob([await pdf.save()],{type:"application/pdf"});
   name=filename.replace(/\.pdf$/i,"")+"_edited.pdf";
  }else{
   await saveOrder();
   blob=await ppt.generateAsync({type:"blob"});
   name=filename.replace(/\.pptx$/i,"")+"_edited.pptx";
  }
  const url=URL.createObjectURL(blob),a=document.createElement("a");
  a.href=url;a.download=name;a.click();
  setTimeout(()=>URL.revokeObjectURL(url),1500);
  status("Download complete");message("File downloaded");
 }catch(e){console.error(e);status("Export error");message("Could not export file")}
}

function resetApp(){
 if(!confirm("Start a new project?"))return;
 pdf=null;ppt=null;pages=[];slides=[];selected=0;
 $("workspace").classList.add("hidden");
 $("home").classList.remove("hidden");
 $("download").disabled=true;
}
</script>
</body>
</html>


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FlowAI - Workflow Builder</title>

<style>
*{box-sizing:border-box}

body{
 margin:0;
 background:#10131c;
 color:#fff;
 font-family:Arial,sans-serif;
 overflow:hidden;
}

header{
 height:65px;
 display:flex;
 align-items:center;
 justify-content:space-between;
 padding:0 22px;
 background:#191e2b;
 border-bottom:1px solid #303747;
}

.logo{font-size:22px;font-weight:bold;color:#8b9cff}

button{
 border:0;
 border-radius:7px;
 padding:10px 15px;
 cursor:pointer;
 color:white;
 background:#5865f2;
 font-weight:bold;
}

button:hover{filter:brightness(1.15)}
button.secondary{background:#30394b}
button.danger{background:#b83e50}

.workspace{
 display:flex;
 height:calc(100vh - 65px);
}

.sidebar{
 width:230px;
 min-width:190px;
 background:#191e2b;
 padding:16px;
 border-right:1px solid #303747;
 overflow-y:auto;
}

.sidebar h3{font-size:14px;color:#9da9c0}

.sidebar button{
 width:100%;
 margin:5px 0;
 text-align:left;
}

.main{
 flex:1;
 min-width:0;
 display:flex;
 flex-direction:column;
}

.toolbar{
 height:55px;
 padding:10px;
 display:flex;
 gap:10px;
 align-items:center;
 background:#151a26;
 border-bottom:1px solid #303747;
}

.canvas{
 flex:1;
 position:relative;
 overflow:hidden;
 background-color:#10131c;
 background-image:radial-gradient(#30394b 1px,transparent 1px);
 background-size:22px 22px;
}

#connections{
 position:absolute;
 inset:0;
 width:100%;
 height:100%;
 overflow:visible;
 pointer-events:none;
 z-index:1;
}

.connection{
 fill:none;
 stroke:#8295ff;
 stroke-width:3;
 pointer-events:stroke;
 cursor:pointer;
}

.connection:hover{stroke:#ff657d;stroke-width:5}

.node{
 position:absolute;
 width:235px;
 background:#202838;
 border:1px solid #46516a;
 border-radius:12px;
 box-shadow:0 6px 20px #0005;
 z-index:2;
}

.node.selected{border:1px solid #8295ff}

.node-header{
 padding:12px;
 background:#293449;
 border-radius:11px 11px 0 0;
 cursor:grab;
 display:flex;
 justify-content:space-between;
 align-items:center;
 font-weight:bold;
}

.node-header:active{cursor:grabbing}

.node-body{padding:12px}

.node input,.node select,.node textarea{
 width:100%;
 padding:9px;
 margin:5px 0 10px;
 border:1px solid #45516a;
 border-radius:6px;
 background:#141b28;
 color:white;
}

.node textarea{resize:vertical;min-height:65px}

.node small{color:#aab5ca}

.node-footer{
 display:flex;
 justify-content:space-between;
 align-items:center;
 padding:8px 12px;
 border-top:1px solid #39445a;
 color:#aab5ca;
 font-size:11px;
}

.port{
 position:absolute;
 width:13px;
 height:13px;
 border-radius:50%;
 background:#8b9cff;
 border:2px solid white;
 cursor:crosshair;
 top:50%;
 transform:translateY(-50%);
 z-index:5;
}

.port.input{left:-7px}
.port.output{right:-7px}

.port:hover{background:#50e3a4}

.status{
 font-size:12px;
 color:#9eacc5;
 margin-top:10px;
}

.commandbar{
 display:flex;
 padding:12px;
 gap:10px;
 background:#191e2b;
 border-top:1px solid #303747;
}

.commandbar input{
 flex:1;
 min-width:0;
 background:#10131c;
 border:1px solid #45516a;
 color:white;
 border-radius:7px;
 padding:12px;
}

#fileInput{display:none}

.file-list{
 font-size:12px;
 color:#aab5ca;
 overflow-wrap:anywhere;
}

#toast{
 position:absolute;
 bottom:85px;
 right:20px;
 background:#293449;
 padding:12px 18px;
 border-radius:8px;
 display:none;
 z-index:20;
}

@media(max-width:650px){
 .sidebar{width:145px;padding:9px}
 .sidebar button{font-size:11px;padding:8px}
 .node{width:205px}
 header{padding:0 10px}
 .toolbar{overflow-x:auto}
}
</style>
</head>

<body>

<header>
 <div class="logo">⚡ FlowAI</div>
 <div>
  <button class="secondary" onclick="clearWorkflow()">Clear</button>
  <button onclick="runWorkflow()">▶ Run Workflow</button>
 </div>
</header>

<div class="workspace">

 <aside class="sidebar">

  <h3>WORKFLOW</h3>
  <button onclick="addNode()">＋ Add Node</button>
  <button onclick="document.getElementById('fileInput').click()">📁 Upload File</button>

  <input type="file" id="fileInput" multiple>

  <h3>AI ASSISTANTS</h3>
  <button class="secondary" onclick="addNode('OpenAI GPT')">OpenAI GPT</button>
  <button class="secondary" onclick="addNode('Anthropic Claude')">Claude</button>
  <button class="secondary" onclick="addNode('Google Gemini')">Gemini</button>

  <h3>UPLOADED FILES</h3>
  <div class="file-list" id="fileList">No files uploaded.</div>

  <h3>INSTRUCTIONS</h3>
  <small>
   1. Add nodes.<br><br>
   2. Drag nodes to move.<br><br>
   3. Connect output to input.<br><br>
   4. Click connection to delete.<br><br>
   5. Run workflow.
  </small>

 </aside>

 <main class="main">

  <div class="toolbar">
   <button onclick="addNode()">＋ Add Node</button>
   <button class="secondary" onclick="deleteSelected()">Delete Selected</button>
   <button class="secondary" onclick="disconnectMode()">Cancel Connection</button>
   <span id="connectionStatus" class="status">Ready</span>
  </div>

  <div class="canvas" id="canvas">

   <svg id="connections"></svg>

  </div>

  <div class="commandbar">
   <input id="commandInput"
    placeholder="Describe your workflow idea...">
   <button onclick="executeCommand()">Create</button>
  </div>

 </main>

</div>

<div id="toast"></div>

<script>
let nodes=[];
let connections=[];
let nextId=1;
let selectedNode=null;
let connectingNode=null;
let dragData=null;

const canvas=document.getElementById("canvas");
const svg=document.getElementById("connections");

function notify(message){
 const toast=document.getElementById("toast");
 toast.textContent=message;
 toast.style.display="block";
 setTimeout(()=>toast.style.display="none",2500);
}

function addNode(model="Select AI Assistant"){

 const id=nextId++;

 const node={
  id,
  x:60+(nodes.length%3)*280,
  y:60+Math.floor(nodes.length/3)*180,
  model,
  task:"",
  status:"Ready"
 };

 nodes.push(node);
 renderNode(node);
 updateConnections();
 selectNode(id);
 return node;
}

function renderNode(data){

 const el=document.createElement("div");
 el.className="node";
 el.id="node-"+data.id;

 el.style.left=data.x+"px";
 el.style.top=data.y+"px";

 el.innerHTML=`
  <div class="port input" data-port="input"></div>

  <div class="node-header">
   <span>⚡ Node ${data.id}</span>
   <button class="danger" style="padding:4px 8px"
    data-action="delete">×</button>
  </div>

  <div class="node-body">

   <small>AI Assistant</small>

   <select data-field="model">
    <option ${data.model==="Select AI Assistant"?"selected":""}>Select AI Assistant</option>
    <option ${data.model==="OpenAI GPT"?"selected":""}>OpenAI GPT</option>
    <option ${data.model==="Anthropic Claude"?"selected":""}>Anthropic Claude</option>
    <option ${data.model==="Google Gemini"?"selected":""}>Google Gemini</option>
   </select>

   <small>Task Name / Prompt</small>

   <textarea data-field="task"
    placeholder="Enter your task..."></textarea>

   <div class="status" data-field="status">Ready</div>

  </div>

  <div class="node-footer">
   <span>FlowAI Node</span>
   <span>ID: ${data.id}</span>
  </div>

  <div class="port output" data-port="output"></div>
 `;

 canvas.appendChild(el);

 const textarea=el.querySelector('[data-field="task"]');
 textarea.value=data.task;

 el.querySelector('[data-field="model"]').addEventListener("change",e=>{
  data.model=e.target.value;
 });

 textarea.addEventListener("input",e=>{
  data.task=e.target.value;
 });

 el.addEventListener("click",e=>{
  if(e.target.dataset.action==="delete"){
   deleteNode(data.id);
   return;
  }
  selectNode(data.id);
 });

 el.querySelector('[data-port="output"]').addEventListener("click",e=>{
  e.stopPropagation();
  startConnection(data.id);
 });

 el.querySelector('[data-port="input"]').addEventListener("click",e=>{
  e.stopPropagation();
  finishConnection(data.id);
 });

 const handle=el.querySelector(".node-header");

 handle.addEventListener("pointerdown",e=>{
  if(e.target.closest("button"))return;

  e.preventDefault();
  selectNode(data.id);

  const rect=canvas.getBoundingClientRect();

  dragData={
   id:data.id,
   startX:e.clientX,
   startY:e.clientY,
   originalX:data.x,
   originalY:data.y,
   rect
  };

  handle.setPointerCapture(e.pointerId);
 });

 handle.addEventListener("pointermove",e=>{
  if(!dragData||dragData.id!==data.id)return;

  const current=nodes.find(n=>n.id===data.id);
  if(!current)return;

  current.x=Math.max(0,
   dragData.originalX+e.clientX-dragData.startX);

  current.y=Math.max(0,
   dragData.originalY+e.clientY-dragData.startY);

  el.style.left=current.x+"px";
  el.style.top=current.y+"px";

  updateConnections();
 });

 handle.addEventListener("pointerup",()=>{
  dragData=null;
 });

 handle.addEventListener("pointercancel",()=>{
  dragData=null;
 });

}

function selectNode(id){
 selectedNode=id;

 document.querySelectorAll(".node").forEach(el=>{
  el.classList.toggle(
   "selected",el.id==="node-"+id
  );
 });
}

function deleteNode(id){

 nodes=nodes.filter(n=>n.id!==id);

 connections=connections.filter(c=>
  c.from!==id&&c.to!==id
 );

 document.getElementById("node-"+id)?.remove();

 if(selectedNode===id)selectedNode=null;

 updateConnections();
 notify("Node deleted");
}

function deleteSelected(){
 if(selectedNode===null){
  notify("Select a node first");
  return;
 }
 deleteNode(selectedNode);
}

function startConnection(id){

 connectingNode=id;

 document.getElementById("connectionStatus").textContent=
  "Select another node's input port";

 notify("Select destination node");
}

function finishConnection(id){

 if(connectingNode===null)return;

 if(connectingNode===id){
  notify("Cannot connect node to itself");
  return;
 }

 const exists=connections.some(c=>
  c.from===connectingNode&&c.to===id
 );

 if(exists){
  notify("Connection already exists");
  return;
 }

 connections.push({
  id:Date.now()+Math.random(),
  from:connectingNode,
  to:id
 });

 connectingNode=null;

 document.getElementById("connectionStatus").textContent=
  "Connection successful";

 updateConnections();
 notify("Connection created");
}

function disconnectMode(){
 connectingNode=null;
 document.getElementById("connectionStatus").textContent="Ready";
}

function updateConnections(){

 svg.innerHTML="";

 const canvasRect=canvas.getBoundingClientRect();

 connections.forEach(connection=>{

  const from=document.querySelector(
   `#node-${connection.from} .port.output`
  );

  const to=document.querySelector(
   `#node-${connection.to} .port.input`
  );

  if(!from||!to)return;

  const a=from.getBoundingClientRect();
  const b=to.getBoundingClientRect();

  const x1=a.left+a.width/2-canvasRect.left;
  const y1=a.top+a.height/2-canvasRect.top;

  const x2=b.left+b.width/2-canvasRect.left;
  const y2=b.top+b.height/2-canvasRect.top;

  const curve=Math.max(50,Math.abs(x2-x1)/2);

  const path=document.createElementNS(
   "http://www.w3.org/2000/svg","path"
  );

  path.setAttribute("d",
   `M ${x1} ${y1} C ${x1+curve} ${y1},
    ${x2-curve} ${y2}, ${x2} ${y2}`
  );

  path.setAttribute("class","connection");

  path.addEventListener("click",()=>{
   connections=connections.filter(c=>
    c.id!==connection.id
   );
   updateConnections();
   notify("Connection deleted");
  });

  svg.appendChild(path);

 });
}

window.addEventListener("resize",updateConnections);

const fileInput=document.getElementById("fileInput");

fileInput.addEventListener("change",e=>{
 handleFiles(e.target.files);
});

function handleFiles(files){

 if(!files.length)return;

 const list=document.getElementById("fileList");

 if(list.textContent==="No files uploaded.")
  list.textContent="";

 Array.from(files).forEach(file=>{

  const item=document.createElement("div");
  item.textContent="📄 "+file.name;
  list.appendChild(item);

 });

 notify(files.length+" file(s) uploaded");
}

canvas.addEventListener("dragover",e=>{
 e.preventDefault();
});

canvas.addEventListener("drop",e=>{
 e.preventDefault();

 const files=e.dataTransfer.files;

 if(files.length)handleFiles(files);
});

function executeCommand(){

 const input=document.getElementById("commandInput");
 const command=input.value.trim();

 if(!command){
  notify("Enter a workflow idea first");
  return;
 }

 const node=addNode("OpenAI GPT");
 node.task=command;

 const textarea=document.querySelector(
  `#node-${node.id} textarea`
 );

 textarea.value=command;

 input.value="";

 notify("Workflow node created");
}

async function runWorkflow(){

 if(nodes.length===0){
  notify("Add a node first");
  return;
 }

 notify("Starting workflow simulation...");

 for(const node of nodes){

  const status=document.querySelector(
   `#node-${node.id} [data-field="status"]`
  );

  if(status)status.textContent="Running...";

  await new Promise(resolve=>setTimeout(resolve,600));

  if(status){
   status.textContent="Demo completed";
  }

 }

 notify("Workflow demo completed");
}

function clearWorkflow(){

 if(!confirm("Delete all nodes and connections?"))return;

 nodes=[];
 connections=[];
 selectedNode=null;
 connectingNode=null;
 nextId=1;

 document.querySelectorAll(".node").forEach(el=>el.remove());

 updateConnections();

 notify("Workflow cleared");
}
</script>

</body>
</html>


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FlowAI - Workflow Builder</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  background: #10131c;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  padding: 18px 25px;
  background: #191e2b;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo { font-size: 24px; font-weight: bold; }
.logo span { color: #8b7cff; }

button {
  background: #7564ed;
  color: white;
  border: none;
  padding: 10px 14px;
  border-radius: 7px;
  cursor: pointer;
}

main { padding: 22px; }

.toolbar {
  margin-bottom: 15px;
  display: flex;
  gap: 10px;
}

#workspace {
  height: 65vh;
  min-height: 450px;
  position: relative;
  overflow: auto;
  background-color: #171c29;
  background-image: radial-gradient(#41495d 1px, transparent 1px);
  background-size: 22px 22px;
  border: 1px solid #30394a;
  border-radius: 12px;
  touch-action: pan-x pan-y;
}

#connections {
  position: absolute;
  left: 0;
  top: 0;
  z-index: 1;
  pointer-events: none;
  overflow: visible;
}

.connection {
  fill: none;
  stroke: #8b7cff;
  stroke-width: 3;
  pointer-events: stroke;
  cursor: pointer;
}

.connection:hover {
  stroke: #ff8585;
  stroke-width: 5;
}

.temporary {
  fill: none;
  stroke: #aaa2ff;
  stroke-width: 3;
  stroke-dasharray: 7 5;
}

.node {
  position: absolute;
  z-index: 2;
  width: 240px;
  padding: 18px;
  background: #242c3c;
  border: 1px solid #7564ed;
  border-radius: 10px;
  cursor: grab;
  user-select: none;
  touch-action: none;
}

.node:active { cursor: grabbing; }

.node input,
.node select {
  width: 100%;
  margin-top: 10px;
  padding: 10px;
  background: #151a25;
  color: white;
  border: 1px solid #41495d;
  border-radius: 5px;
  user-select: text;
  touch-action: auto;
}

.node button { margin-top: 10px; }

.delete {
  float: right;
  background: #b84050;
  padding: 5px 8px;
}

.ai-label {
  display: block;
  margin-top: 12px;
  color: #aaa2ff;
  font-size: 12px;
}

.file-drop {
  margin-top: 12px;
  padding: 15px 8px;
  border: 1px dashed #8b7cff;
  border-radius: 8px;
  text-align: center;
  background: #1b2232;
  color: #c7c2ff;
  font-size: 12px;
  cursor: pointer;
  touch-action: auto;
}

.file-drop.dragover {
  background: #34305c;
}

.file-list {
  font-size: 12px;
  color: #a9d9b8;
  margin-top: 8px;
  overflow-wrap: anywhere;
}

.file-item {
  display: flex;
  justify-content: space-between;
  gap: 5px;
  margin-top: 6px;
}

.remove-file {
  background: #b84050;
  padding: 3px 6px;
  margin: 0 !important;
}

.port {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 18px;
  height: 18px;
  border: 3px solid white;
  border-radius: 50%;
  background: #8b7cff;
  padding: 0;
  margin: 0 !important;
  z-index: 3;
  touch-action: none;
}

.input-port { left: -10px; }
.output-port { right: -10px; }

.port:hover { background: #b6aaff; }

.command {
  margin-top: 18px;
  display: flex;
  gap: 10px;
}

.command input {
  flex: 1;
  min-width: 0;
  padding: 13px;
  background: #191e2b;
  color: white;
  border: 1px solid #41495d;
  border-radius: 8px;
}

#status {
  color: #aaa2ff;
  margin-top: 12px;
}

.hint {
  color: #a8b1c5;
  font-size: 12px;
  margin-bottom: 12px;
}
</style>
</head>

<body>

<header>
  <div class="logo">Flow<span>AI</span></div>
  <button onclick="runWorkflow()">▶ Run Workflow</button>
</header>

<main>

<h2>My Workspace</h2>
<p>Build your own AI workflow.</p>

<div class="toolbar">
  <button onclick="addNode()">+ Add Node</button>
</div>

<div class="hint">
  Drag nodes to move. Drag the right purple port
  to another node's left port to connect them.
  Click a connection line to delete it.
</div>

<div id="workspace">
  <svg id="connections">
    <g id="connection-lines"></g>
    <path id="temporary-line" class="temporary" style="display:none"/>
  </svg>
</div>

<div class="command">
  <input id="command"
    placeholder="Tell your AI what to do...">
  <button onclick="runWorkflow()">Run</button>
</div>

<div id="status">Ready to build your workflow.</div>

</main>

<script>

let nodeCount = 0;
let connectionCount = 0;
let connections = [];
let activeConnection = null;

const assistants = [
  "Research AI",
  "Writing AI",
  "Data Analyst AI",
  "Coding AI"
];

const workspace = document.getElementById("workspace");
const svg = document.getElementById("connections");
const lines = document.getElementById("connection-lines");
const tempLine = document.getElementById("temporary-line");

function updateCanvasSize() {
  svg.setAttribute("width",
    Math.max(workspace.clientWidth, workspace.scrollWidth));
  svg.setAttribute("height",
    Math.max(workspace.clientHeight, workspace.scrollHeight));
}

function getPortPosition(port) {
  const rect = port.getBoundingClientRect();
  const parent = workspace.getBoundingClientRect();

  return {
    x: rect.left + rect.width / 2 - parent.left + workspace.scrollLeft,
    y: rect.top + rect.height / 2 - parent.top + workspace.scrollTop
  };
}

function makePath(a, b) {
  const distance = Math.max(60, Math.abs(b.x - a.x) * 0.5);

  return `M ${a.x} ${a.y}
    C ${a.x + distance} ${a.y},
      ${b.x - distance} ${b.y},
      ${b.x} ${b.y}`;
}

function drawConnections() {
  updateCanvasSize();
  lines.innerHTML = "";

  connections.forEach(connection => {
    const source = document.getElementById(connection.source);
    const target = document.getElementById(connection.target);

    if (!source || !target) return;

    const a = getPortPosition(source.querySelector(".output-port"));
    const b = getPortPosition(target.querySelector(".input-port"));

    const path = document.createElementNS(
      "http://www.w3.org/2000/svg", "path"
    );

    path.setAttribute("d", makePath(a, b));
    path.setAttribute("class", "connection");

    path.onclick = () => {
      connections = connections.filter(
        item => item.id !== connection.id
      );
      drawConnections();
      setStatus("Connection deleted.");
    };

    lines.appendChild(path);
  });
}

function connectNodes(sourceId, targetId) {

  if (sourceId === targetId) {
    setStatus("A node cannot connect to itself.");
    return;
  }

  if (connections.some(c =>
    c.source === sourceId && c.target === targetId
  )) {
    setStatus("These nodes are already connected.");
    return;
  }

  connections.push({
    id: ++connectionCount,
    source: sourceId,
    target: targetId
  });

  drawConnections();
  setStatus("Nodes connected successfully!");
}

function addNode() {

  nodeCount++;

  const id = "node-" + nodeCount;

  const node = document.createElement("div");

  node.id = id;
  node.className = "node";

  node.style.left = (40 + (nodeCount - 1) * 35) + "px";
  node.style.top = (40 + (nodeCount - 1) * 35) + "px";

  node.innerHTML = `
    <button class="delete">X</button>

    <strong>Node ${nodeCount}</strong>

    <button class="port input-port"
      title="Input connection"></button>

    <button class="port output-port"
      title="Output connection"></button>

    <span class="ai-label">TASK NAME</span>
    <input class="task" placeholder="Enter your task">

    <span class="ai-label">SELECT AI ASSISTANT</span>

    <select class="assistant">
      <option value="">Choose an AI Assistant</option>
      ${assistants.map(ai =>
        `<option value="${ai}">${ai}</option>`
      ).join("")}
    </select>

    <span class="ai-label">UPLOAD FILES</span>

    <div class="file-drop">
      📁 Drop files here<br><br>
      Or click to browse
    </div>

    <input type="file" class="file-input"
      multiple hidden
      accept=".pdf,.doc,.docx,.xls,.xlsx,.csv,.txt,.png,.jpg,.jpeg">

    <div class="file-list"></div>

    <span class="ai-label">STATUS: READY</span>
  `;

  node.querySelector(".delete").onclick = () => {

    connections = connections.filter(
      c => c.source !== id && c.target !== id
    );

    node.remove();
    drawConnections();
    setStatus("Node deleted.");

  };

  node.querySelector(".assistant").onchange = (e) => {

    const label = node.querySelector(".ai-label:last-child");

    label.textContent = e.target.value
      ? "● " + e.target.value + " SELECTED"
      : "STATUS: READY";

    label.style.color = "#72d6a0";

  };

  const dropArea = node.querySelector(".file-drop");
  const fileInput = node.querySelector(".file-input");
  const fileList = node.querySelector(".file-list");

  let files = [];

  function showFiles() {

    fileList.innerHTML = "";

    files.forEach((file, index) => {

      const item = document.createElement("div");
      item.className = "file-item";

      const name = document.createElement("span");
      name.textContent = "📄 " + file.name;

      const remove = document.createElement("button");
      remove.className = "remove-file";
      remove.textContent = "X";

      remove.onclick = () => {
        files.splice(index, 1);
        showFiles();
      };

      item.append(name, remove);
      fileList.appendChild(item);

    });

  }

  function addFiles(newFiles) {

    for (const file of newFiles) {

      if (!files.some(f =>
        f.name === file.name && f.size === file.size
      )) {
        files.push(file);
      }

    }

    showFiles();

  }

  dropArea.onclick = () => fileInput.click();

  fileInput.onchange = e => {
    addFiles(e.target.files);
    fileInput.value = "";
  };

  dropArea.ondragover = e => {
    e.preventDefault();
    dropArea.classList.add("dragover");
  };

  dropArea.ondragleave = () => {
    dropArea.classList.remove("dragover");
  };

  dropArea.ondrop = e => {
    e.preventDefault();
    dropArea.classList.remove("dragover");
    addFiles(e.dataTransfer.files);
  };

  setupDragging(node);
  setupConnection(node);

  workspace.appendChild(node);
  drawConnections();

}

function setupDragging(node) {

  let startX, startY, initialLeft, initialTop;

  node.addEventListener("pointerdown", e => {

    if (e.target.closest(
      "button, input, select, .file-drop"
    )) return;

    if (activeConnection) return;

    node.setPointerCapture(e.pointerId);

    startX = e.clientX;
    startY = e.clientY;

    initialLeft = node.offsetLeft;
    initialTop = node.offsetTop;

    function move(ev) {

      node.style.left =
        Math.max(0, initialLeft + ev.clientX - startX) + "px";

      node.style.top =
        Math.max(0, initialTop + ev.clientY - startY) + "px";

      drawConnections();

    }

    function end() {

      node.removeEventListener("pointermove", move);
      node.removeEventListener("pointerup", end);
      node.removeEventListener("pointercancel", end);

    }

    node.addEventListener("pointermove", move);
    node.addEventListener("pointerup", end);
    node.addEventListener("pointercancel", end);

  });

}

function setupConnection(node) {

  const output = node.querySelector(".output-port");

  output.addEventListener("pointerdown", e => {

    e.preventDefault();
    e.stopPropagation();

    activeConnection = {
      source: node.id,
      pointerId: e.pointerId
    };

    const start = getPortPosition(output);

    tempLine.style.display = "block";
    tempLine.setAttribute("d",
      makePath(start, start)
    );

    output.setPointerCapture(e.pointerId);

    function move(ev) {

      const rect = workspace.getBoundingClientRect();

      const end = {
        x: ev.clientX - rect.left + workspace.scrollLeft,
        y: ev.clientY - rect.top + workspace.scrollTop
      };

      tempLine.setAttribute("d", makePath(start, end));

    }

    function end(ev) {

      const element = document.elementFromPoint(
        ev.clientX, ev.clientY
      );

      const target = element?.closest(".input-port");

      if (target) {
        const targetNode = target.closest(".node");
        connectNodes(node.id, targetNode.id);
      } else {
        setStatus("Connection cancelled.");
      }

      activeConnection = null;
      tempLine.style.display = "none";

      output.removeEventListener("pointermove", move);
      output.removeEventListener("pointerup", end);
      output.removeEventListener("pointercancel", cancel);

    }

    function cancel() {
      activeConnection = null;
      tempLine.style.display = "none";
      output.removeEventListener("pointermove", move);
      output.removeEventListener("pointerup", end);
      output.removeEventListener("pointercancel", cancel);
    }

    output.addEventListener("pointermove", move);
    output.addEventListener("pointerup", end);
    output.addEventListener("pointercancel", cancel);

  });

}

function setStatus(message) {
  document.getElementById("status").textContent = message;
}

function runWorkflow() {

  const command =
    document.getElementById("command").value;

  const nodes = document.querySelectorAll(".node");

  if (!command.trim()) {
    setStatus("Please enter a command first.");
    return;
  }

  if (nodes.length === 0) {
    setStatus("Please add an AI node first.");
    return;
  }

  for (const node of nodes) {
    if (!node.querySelector(".assistant").value) {
      setStatus("Please select an AI Assistant for every node.");
      return;
    }
  }

  setStatus(
    "Demo ready! " + nodes.length +
    " AI node(s), " + connections.length +
    " connection(s) configured."
  );

}

workspace.addEventListener("scroll", drawConnections);
window.addEventListener("resize", drawConnections);

</script>
</body>
</html>

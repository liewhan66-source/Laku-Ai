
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
}

#workspace {
  height: 65vh;
  min-height: 420px;
  position: relative;
  overflow: auto;
  background-color: #171c29;
  background-image: radial-gradient(#41495d 1px, transparent 1px);
  background-size: 22px 22px;
  border: 1px solid #30394a;
  border-radius: 12px;
}

.node {
  position: absolute;
  width: 240px;
  padding: 15px;
  background: #242c3c;
  border: 1px solid #7564ed;
  border-radius: 10px;
  cursor: grab;
  user-select: none;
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
}

.file-drop.dragover {
  background: #34305c;
  border-color: #b6aaff;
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

<div id="workspace"></div>

<div class="command">
  <input id="command"
    placeholder="Tell your AI what to do...">
  <button onclick="runWorkflow()">Run</button>
</div>

<div id="status">Ready to build your workflow.</div>

</main>

<script>

let nodeCount = 0;

const assistants = [
  "Research AI",
  "Writing AI",
  "Data Analyst AI",
  "Coding AI"
];

function addNode() {

  nodeCount++;

  const node = document.createElement("div");

  node.className = "node";
  node.style.left = (30 + (nodeCount - 1) * 25) + "px";
  node.style.top = (30 + (nodeCount - 1) * 25) + "px";

  node.innerHTML = `
    <button class="delete">X</button>

    <strong>Node ${nodeCount}</strong>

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
    node.remove();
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
        f.name === file.name &&
        f.size === file.size
      )) {
        files.push(file);
      }

    }

    showFiles();

  }

  dropArea.onclick = () => fileInput.click();

  fileInput.onchange = (e) => {
    addFiles(e.target.files);
    fileInput.value = "";
  };

  dropArea.ondragover = (e) => {
    e.preventDefault();
    dropArea.classList.add("dragover");
  };

  dropArea.ondragleave = () => {
    dropArea.classList.remove("dragover");
  };

  dropArea.ondrop = (e) => {
    e.preventDefault();
    dropArea.classList.remove("dragover");
    addFiles(e.dataTransfer.files);
  };

  makeDraggable(node);

  document.getElementById("workspace").appendChild(node);

}

function makeDraggable(node) {

  let startX, startY, initialLeft, initialTop;

  node.addEventListener("pointerdown", function(e) {

    if (e.target.closest("button, input, select, .file-drop")) return;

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

function runWorkflow() {

  const command =
    document.getElementById("command").value;

  const nodes =
    document.querySelectorAll(".node");

  if (!command.trim()) {
    document.getElementById("status").textContent =
      "Please enter a command first.";
    return;
  }

  if (nodes.length === 0) {
    document.getElementById("status").textContent =
      "Please add an AI node first.";
    return;
  }

  for (const node of nodes) {

    if (!node.querySelector(".assistant").value) {
      document.getElementById("status").textContent =
        "Please select an AI Assistant for every node.";
      return;
    }

  }

  document.getElementById("status").textContent =
    "Demo ready! " + nodes.length +
    " AI Assistant(s) and their files are configured.";

}

</script>

</body>
</html>

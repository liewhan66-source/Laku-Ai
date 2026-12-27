
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FlowAI Workflow Builder</title>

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
  padding: 10px 15px;
  border-radius: 7px;
  cursor: pointer;
}

main { padding: 22px; }

.toolbar {
  display: flex;
  gap: 10px;
  margin-bottom: 15px;
}

#workspace {
  height: 65vh;
  min-height: 400px;
  position: relative;
  overflow: hidden;
  background-color: #171c29;
  background-image: radial-gradient(#41495d 1px, transparent 1px);
  background-size: 22px 22px;
  border: 1px solid #30394a;
  border-radius: 12px;
}

.node {
  position: absolute;
  width: 200px;
  padding: 15px;
  background: #242c3c;
  border: 1px solid #7564ed;
  border-radius: 10px;
  cursor: grab;
  user-select: none;
}

.node:active { cursor: grabbing; }

.node input {
  width: 100%;
  margin-top: 12px;
  padding: 9px;
  background: #151a25;
  color: white;
  border: 1px solid #41495d;
  border-radius: 5px;
  user-select: text;
}

.node button { margin-top: 10px; }

.delete {
  background: #b84050;
  float: right;
  padding: 5px 8px;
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
    <input id="command" placeholder="Tell your AI what to do...">
    <button onclick="runWorkflow()">Run</button>
  </div>

  <div id="status">Ready to build your workflow.</div>
</main>

<script>
let nodeCount = 0;

function addNode() {
  nodeCount++;

  const node = document.createElement("div");
  node.className = "node";

  node.style.left = (30 + nodeCount * 25) + "px";
  node.style.top = (30 + nodeCount * 25) + "px";

  node.innerHTML = `
    <button class="delete">X</button>
    <strong>AI Assistant ${nodeCount}</strong>
    <input placeholder="Enter task name">
    <button class="selectAI">+ Select AI</button>
  `;

  node.querySelector(".delete").onclick = () => node.remove();

  node.querySelector(".selectAI").onclick = () => {
    alert("AI Assistant selection coming soon!");
  };

  makeDraggable(node);

  document.getElementById("workspace").appendChild(node);
}

function makeDraggable(node) {
  let startX, startY, initialLeft, initialTop;

  node.addEventListener("pointerdown", function(e) {
    if (e.target.closest("button, input")) return;

    node.setPointerCapture(e.pointerId);

    startX = e.clientX;
    startY = e.clientY;

    initialLeft = node.offsetLeft;
    initialTop = node.offsetTop;

    function move(ev) {
      const workspace = document.getElementById("workspace");
      const maxLeft = workspace.clientWidth - node.offsetWidth;
      const maxTop = workspace.clientHeight - node.offsetHeight;

      node.style.left = Math.max(0, Math.min(maxLeft,
        initialLeft + ev.clientX - startX)) + "px";

      node.style.top = Math.max(0, Math.min(maxTop,
        initialTop + ev.clientY - startY)) + "px";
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
  const command = document.getElementById("command").value;

  document.getElementById("status").textContent =
    command.trim()
      ? "Demo workflow started: " + command
      : "Please enter a command first.";
}
</script>

</body>
</html>


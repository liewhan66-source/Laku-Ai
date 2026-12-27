
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#10131c">
<title>Laku AI - Workflow Builder</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    background: #10131c;
    color: white;
    font-family: Arial, sans-serif;
}

header {
    min-height: 65px;
    padding: 12px 22px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
    background: #191e2b;
    border-bottom: 1px solid #30394a;
}

.logo {
    font-size: 23px;
    font-weight: bold;
}

.logo span {
    color: #8b7cff;
}

button {
    background: #7564ed;
    color: white;
    border: none;
    border-radius: 7px;
    padding: 10px 15px;
    cursor: pointer;
    font-size: 13px;
}

button:hover {
    background: #897aff;
}

button:focus-visible,
input:focus-visible {
    outline: 2px solid #a99aff;
    outline-offset: 2px;
}

button:disabled {
    opacity: .5;
    cursor: not-allowed;
}

.secondary {
    background: #41495d;
}

.danger {
    background: #a94455;
}

main {
    padding: 24px;
}

.toolbar {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-bottom: 18px;
}

#workspace {
    height: 68vh;
    min-height: 430px;
    position: relative;
    overflow: auto;
    background-color: #171c29;
    background-image:
        radial-gradient(#41495d 1px, transparent 1px);
    background-size: 22px 22px;
    border: 1px solid #30394a;
    border-radius: 12px;
}

#canvas {
    position: relative;
    width: 1600px;
    height: 1100px;
}

#connections {
    position: absolute;
    inset: 0;
    width: 1600px;
    height: 1100px;
    overflow: visible;
    pointer-events: none;
    z-index: 1;
}

.connection {
    stroke: #8b7cff;
    stroke-width: 3;
    fill: none;
    pointer-events: stroke;
    cursor: pointer;
}

.node {
    position: absolute;
    width: 215px;
    padding: 15px;
    background: #242c3c;
    border: 1px solid #7564ed;
    border-radius: 10px;
    cursor: grab;
    z-index: 2;
    user-select: none;
    touch-action: none;
}

.node:active {
    cursor: grabbing;
}

.node input {
    width: 100%;
    margin-top: 12px;
    padding: 9px;
    background: #151a25;
    color: white;
    border: 1px solid #41495d;
    border-radius: 5px;
    user-select: text;
    touch-action: auto;
}

.node button {
    width: 100%;
    margin-top: 9px;
}

.ai-selected {
    margin-top: 10px;
    color: #a9a3ff;
    font-size: 13px;
}

.node-actions {
    display: flex;
    gap: 7px;
}

.node-actions button {
    padding: 8px 5px;
    font-size: 12px;
}

#status {
    color: #a9a3ff;
    margin-top: 14px;
    min-height: 20px;
}

.help {
    color: #9da7ba;
    font-size: 13px;
    margin-top: 10px;
    line-height: 1.6;
}

.modal {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,.78);
    justify-content: center;
    align-items: center;
    z-index: 100;
    padding: 20px;
}

.modal-content {
    width: 100%;
    max-width: 340px;
    padding: 24px;
    background: #242c3c;
    border: 1px solid #7564ed;
    border-radius: 12px;
}

.modal-content button {
    width: 100%;
    margin-top: 12px;
}

@media (max-width: 600px) {
    main {
        padding: 15px;
    }

    header {
        padding: 12px 15px;
    }

    .toolbar button {
        flex: 1 1 40%;
    }

    #workspace {
        height: 65vh;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">Laku<span>AI</span></div>
    <button id="runButton">▶ Run Workflow</button>
</header>

<main>

    <h2>My Workspace</h2>
    <p>Build your own AI workflow.</p>

    <div class="toolbar">
        <button id="addButton">+ Add Node</button>
        <button id="connectButton" class="secondary">
            Connect Nodes
        </button>
        <button id="saveButton" class="secondary">Save</button>
        <button id="loadButton" class="secondary">Load</button>
        <button id="clearButton" class="danger">Clear</button>
    </div>

    <div id="workspace">
        <div id="canvas">

            <svg id="connections"
                 viewBox="0 0 1600 1100"
                 aria-label="Workflow connections">

                <defs>
                    <marker id="arrow"
                            markerWidth="10"
                            markerHeight="10"
                            refX="8"
                            refY="5"
                            orient="auto"
                            markerUnits="strokeWidth">
                        <path d="M 0 0 L 10 5 L 0 10 z"
                              fill="#8b7cff"/>
                    </marker>
                </defs>

            </svg>

        </div>
    </div>

    <div id="status" role="status" aria-live="polite">
        Ready to build your workflow.
    </div>

    <div class="help">
        Drag nodes to move them.<br>
        Click Connect Nodes, then click two nodes to connect them.<br>
        Click a connection line to delete it.
    </div>

</main>

<!-- AI Selection Modal -->

<div class="modal"
     id="aiModal"
     role="dialog"
     aria-modal="true"
     aria-labelledby="modalTitle">

    <div class="modal-content">

        <h3 id="modalTitle">Select AI Model</h3>

        <button data-model="OpenAI GPT">
            OpenAI GPT
        </button>

        <button data-model="Anthropic Claude">
            Anthropic Claude
        </button>

        <button data-model="Google Gemini">
            Google Gemini
        </button>

        <button class="secondary" id="cancelModal">
            Cancel
        </button>

    </div>
</div>

<script>
"use strict";

// ==================================
// 1. APPLICATION STATE
// ==================================

let nodeCount = 0;
let nodes = [];
let connections = [];

let selectedNode = null;
let connectionMode = false;
let connectionStart = null;
let dragging = null;

let dragOffsetX = 0;
let dragOffsetY = 0;
let lastFocusedElement = null;

const STORAGE_KEY = "lakuAIWorkflow";

const AI_MODELS = [
    "OpenAI GPT",
    "Anthropic Claude",
    "Google Gemini"
];

const canvas = document.getElementById("canvas");
const workspace = document.getElementById("workspace");
const svg = document.getElementById("connections");
const statusBox = document.getElementById("status");
const aiModal = document.getElementById("aiModal");

const addButton = document.getElementById("addButton");
const connectButton = document.getElementById("connectButton");
const saveButton = document.getElementById("saveButton");
const loadButton = document.getElementById("loadButton");
const clearButton = document.getElementById("clearButton");
const runButton = document.getElementById("runButton");

function status(message) {
    statusBox.textContent = message;
}

// ==================================
// 2. NODE MANAGEMENT
// ==================================

function addNode(data = {}) {

    const id = data.id || "node-" + (++nodeCount);

    if (nodes.some(n => n.id === id)) {
        status("Error: Duplicate Node ID.");
        return null;
    }

    const nodeData = {
        id: id,
        x: Number.isFinite(data.x)
            ? data.x
            : 40 + nodeCount * 35,
        y: Number.isFinite(data.y)
            ? data.y
            : 40 + nodeCount * 35,
        ai: AI_MODELS.includes(data.ai) ? data.ai : "",
        task: typeof data.task === "string" ? data.task : "",
        title: typeof data.title === "string"
            ? data.title
            : "AI Assistant " + (nodeCount || 1)
    };

    const node = document.createElement("div");

    node.className = "node";
    node.id = id;

    node.style.left = nodeData.x + "px";
    node.style.top = nodeData.y + "px";

    const title = document.createElement("strong");
    title.textContent = nodeData.title;

    const taskInput = document.createElement("input");
    taskInput.className = "task-input";
    taskInput.placeholder = "Task name";
    taskInput.value = nodeData.task;
    taskInput.setAttribute("aria-label", "Task name");

    const aiButton = document.createElement("button");
    aiButton.className = "select-ai";
    aiButton.textContent = "+ Select AI";

    const aiLabel = document.createElement("div");
    aiLabel.className = "ai-selected";
    aiLabel.textContent = "AI: " +
        (nodeData.ai || "Not selected");

    const actions = document.createElement("div");
    actions.className = "node-actions";

    const connectNodeButton = document.createElement("button");
    connectNodeButton.className = "secondary";
    connectNodeButton.textContent = "Connect";

    const deleteNodeButton = document.createElement("button");
    deleteNodeButton.className = "danger";
    deleteNodeButton.textContent = "Delete";

    actions.append(connectNodeButton, deleteNodeButton);

    node.append(
        title,
        taskInput,
        aiButton,
        aiLabel,
        actions
    );

    aiButton.addEventListener("click", () => {
        openModal(id);
    });

    connectNodeButton.addEventListener("click", event => {
        event.stopPropagation();
        chooseConnectionNode(id);
    });

    deleteNodeButton.addEventListener("click", event => {
        event.stopPropagation();
        deleteNode(id);
    });

    node.addEventListener("pointerdown", startDrag);

    node.addEventListener("click", event => {
        if (
            event.target.closest("button") ||
            event.target.tagName === "INPUT"
        ) return;

        if (connectionMode) {
            chooseConnectionNode(id);
        }
    });

    canvas.appendChild(node);
    nodes.push(nodeData);

    drawConnections();

    status("Node created successfully: " + id);

    return id;
}

// ==================================
// 3. AI SELECTION
// ==================================

function openModal(id) {

    if (!nodes.some(n => n.id === id)) return;

    selectedNode = id;
    lastFocusedElement = document.activeElement;

    aiModal.style.display = "flex";

    const firstButton = aiModal.querySelector(
        "button[data-model]"
    );

    firstButton.focus();
}

function closeModal() {

    aiModal.style.display = "none";
    selectedNode = null;

    if (lastFocusedElement) {
        lastFocusedElement.focus();
        lastFocusedElement = null;
    }
}

function selectAI(model) {

    if (!AI_MODELS.includes(model)) return;

    const data = nodes.find(n => n.id === selectedNode);
    const node = document.getElementById(selectedNode);

    if (!data || !node) {
        closeModal();
        return;
    }

    // Save the real model value separately.
    data.ai = model;

    node.querySelector(".ai-selected").textContent =
        "AI: " + model;

    status(model + " selected successfully.");

    closeModal();
}

aiModal.querySelectorAll("[data-model]").forEach(button => {
    button.addEventListener("click", () => {
        selectAI(button.dataset.model);
    });
});

document.getElementById("cancelModal").addEventListener(
    "click", closeModal
);

aiModal.addEventListener("click", event => {
    if (event.target === aiModal) closeModal();
});

document.addEventListener("keydown", event => {
    if (event.key === "Escape" &&
        aiModal.style.display === "flex") {
        closeModal();
    }
});

// ==================================
// 4. NODE DRAGGING
// ==================================

function startDrag(event) {

    if (
        event.target.closest("button") ||
        event.target.tagName === "INPUT"
    ) return;

    if (connectionMode) return;

    const node = event.currentTarget;
    const rect = node.getBoundingClientRect();

    dragging = node;

    dragOffsetX = event.clientX - rect.left;
    dragOffsetY = event.clientY - rect.top;

    node.setPointerCapture(event.pointerId);
}

document.addEventListener("pointermove", event => {

    if (!dragging) return;

    const rect = canvas.getBoundingClientRect();

    const maxX = canvas.clientWidth - dragging.offsetWidth;
    const maxY = canvas.clientHeight - dragging.offsetHeight;

    const x = Math.max(
        0,
        Math.min(
            maxX,
            event.clientX - rect.left - dragOffsetX
        )
    );

    const y = Math.max(
        0,
        Math.min(
            maxY,
            event.clientY - rect.top - dragOffsetY
        )
    );

    dragging.style.left = x + "px";
    dragging.style.top = y + "px";

    updateNodePosition(dragging.id, x, y);

    drawConnections();
});

function stopDrag() {
    dragging = null;
}

document.addEventListener("pointerup", stopDrag);
document.addEventListener("pointercancel", stopDrag);

function updateNodePosition(id, x, y) {

    const data = nodes.find(n => n.id === id);

    if (data) {
        data.x = x;
        data.y = y;
    }
}

// ==================================
// 5. CONNECTION SYSTEM
// ==================================

function startConnection() {

    connectionMode = true;
    connectionStart = null;

    status("Connection mode: select the first Node.");
}

function chooseConnectionNode(id) {

    if (!connectionMode) {
        status("Click Connect Nodes first.");
        return;
    }

    if (!nodes.some(n => n.id === id)) return;

    if (!connectionStart) {

        connectionStart = id;

        status("First Node selected. Select the second Node.");

        return;
    }

    if (connectionStart === id) {

        status("Please select a different Node.");

        return;
    }

    const exists = connections.some(c =>
        c.from === connectionStart && c.to === id
    );

    if (exists) {

        status("These Nodes are already connected.");

    } else {

        connections.push({
            from: connectionStart,
            to: id
        });

        status("Connection created successfully.");
    }

    connectionMode = false;
    connectionStart = null;

    drawConnections();
}

function drawConnections() {

    svg.querySelectorAll(".connection").forEach(
        path => path.remove()
    );

    connections.forEach((connection, index) => {

        const from = document.getElementById(connection.from);
        const to = document.getElementById(connection.to);

        if (!from || !to) return;

        const fromX = parseFloat(from.style.left);
        const fromY = parseFloat(from.style.top);

        const toX = parseFloat(to.style.left);
        const toY = parseFloat(to.style.top);

        const fromCenter = fromX + from.offsetWidth / 2;
        const toCenter = toX + to.offsetWidth / 2;

        const x1 = fromCenter <= toCenter
            ? fromX + from.offsetWidth
            : fromX;

        const x2 = fromCenter <= toCenter
            ? toX
            : toX + to.offsetWidth;

        const y1 = fromY + from.offsetHeight / 2;
        const y2 = toY + to.offsetHeight / 2;

        const middle = (x1 + x2) / 2;

        const path = document.createElementNS(
            "http://www.w3.org/2000/svg",
            "path"
        );

        path.setAttribute(
            "d",
            `M ${x1} ${y1}
             C ${middle} ${y1},
               ${middle} ${y2},
               ${x2} ${y2}`
        );

        path.setAttribute("class", "connection");
        path.setAttribute("marker-end", "url(#arrow)");

        path.style.pointerEvents = "stroke";

        path.addEventListener("click", event => {

            event.stopPropagation();

            connections.splice(index, 1);

            drawConnections();

            status("Connection deleted.");
        });

        svg.appendChild(path);
    });
}

// ==================================
// 6. DELETE NODE
// ==================================

function deleteNode(id) {

    const node = document.getElementById(id);

    if (node) node.remove();

    nodes = nodes.filter(n => n.id !== id);

    connections = connections.filter(c =>
        c.from !== id && c.to !== id
    );

    if (selectedNode === id) {
        closeModal();
    }

    if (connectionStart === id) {
        connectionStart = null;
        connectionMode = false;
    }

    drawConnections();

    status("Node and related connections deleted.");
}

// ==================================
// 7. DATA SYNCHRONIZATION
// ==================================

function syncData() {

    nodes.forEach(data => {

        const node = document.getElementById(data.id);

        if (!node) return;

        data.task = node.querySelector(".task-input").value;

        data.x = parseFloat(node.style.left);
        data.y = parseFloat(node.style.top);

        // IMPORTANT:
        // Do not read AI from display text.
        // The actual model remains stored in data.ai.
    });
}

// ==================================
// 8. SAVE WORKFLOW
// ==================================

function saveWorkflow() {

    try {

        syncData();

        const workflow = {
            version: 1,
            nodeCount: nodeCount,
            nodes: nodes,
            connections: connections
        };

        localStorage.setItem(
            STORAGE_KEY,
            JSON.stringify(workflow)
        );

        status("Workflow saved successfully.");

    } catch (error) {

        console.error("Save error:", error);

        status("Unable to save workflow. Check browser storage.");
    }
}

// ==================================
// 9. LOAD WORKFLOW
// ==================================

function loadWorkflow() {

    try {

        const saved = localStorage.getItem(STORAGE_KEY);

        if (!saved) {
            status("No saved workflow found.");
            return;
        }

        const workflow = JSON.parse(saved);

        if (
            !workflow ||
            !Array.isArray(workflow.nodes) ||
            !Array.isArray(workflow.connections)
        ) {
            status("Invalid workflow data.");
            return;
        }

        const usedIds = new Set();
        const validNodes = [];

        workflow.nodes.forEach(data => {

            if (
                !data ||
                typeof data.id !== "string" ||
                !/^node-\d+$/.test(data.id) ||
                usedIds.has(data.id) ||
                !Number.isFinite(data.x) ||
                !Number.isFinite(data.y)
            ) return;

            usedIds.add(data.id);
            validNodes.push(data);
        });

        // Reset current workspace.

        resetWorkspace();

        validNodes.forEach(data => addNode(data));

        const validIds = new Set(nodes.map(n => n.id));

        connections = workflow.connections.filter(c => {

            return c &&
                validIds.has(c.from) &&
                validIds.has(c.to) &&
                c.from !== c.to;
        });

        const highestId = nodes.reduce((max, n) => {
            const number = Number(n.id.replace("node-", ""));
            return Math.max(max, number);
        }, 0);

        nodeCount = Math.max(
            Number.isSafeInteger(workflow.nodeCount)
                ? workflow.nodeCount
                : 0,
            highestId
        );

        drawConnections();

        status("Workflow loaded successfully.");

    } catch (error) {

        console.error("Load error:", error);

        status("Unable to load workflow. Saved data may be damaged.");
    }
}

// ==================================
// 10. RESET WORKSPACE
// ==================================

function resetWorkspace() {

    closeModal();

    nodes = [];
    connections = [];

    nodeCount = 0;

    connectionMode = false;
    connectionStart = null;
    dragging = null;

    canvas.querySelectorAll(".node").forEach(
        node => node.remove()
    );

    drawConnections();
}

// ==================================
// 11. CLEAR WORKFLOW
// ==================================

function clearWorkflow() {

    if (!confirm("Delete the entire workflow?")) return;

    resetWorkspace();

    status("Workspace cleared.");
}

// ==================================
// 12. WORKFLOW VALIDATION
// ==================================

function runWorkflow() {

    syncData();

    if (nodes.length === 0) {

        status("Please create a Node first.");
        return;
    }

    const incomplete = nodes.filter(node => {

        return !AI_MODELS.includes(node.ai) ||
               !node.task.trim();
    });

    if (incomplete.length > 0) {

        status(
            incomplete.length +
            " Node(s) need an AI model and Task Name."
        );

        return;
    }

    status(
        "Validation successful! " +
        nodes.length +
        " Node(s) ready. Backend integration pending."
    );
}

// ==================================
// 13. BUTTON EVENTS
// ==================================

addButton.addEventListener("click", () => addNode());

connectButton.addEventListener("click", startConnection);

saveButton.addEventListener("click", saveWorkflow);

loadButton.addEventListener("click", loadWorkflow);

clearButton.addEventListener("click", clearWorkflow);

runButton.addEventListener("click", runWorkflow);

// ==================================
// 14. INITIALIZE
// ==================================

addNode();

</script>

</body>
</html>

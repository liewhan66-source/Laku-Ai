function selectNode(node) {

    selectedNode = node;

    document.querySelectorAll(".node").forEach(n => {
        n.classList.remove("selected");
    });

    node.classList.add("selected");

    document.getElementById("selected-node-label").textContent =
        "Editing: " + node.id;

    document.getElementById("config-name").value =
        node.querySelector("strong").textContent;

    document.getElementById("config-task").value =
        node.querySelector(".task").value;

    document.getElementById("config-instructions").value =
        node.dataset.instructions || "";

    document.getElementById("config-assistant").value =
        node.querySelector(".assistant").value;

    document.getElementById("config-status").textContent =
        "Node selected.";

}

function saveNodeConfig() {

    if (!selectedNode) {
        document.getElementById("config-status").textContent =
            "Please select a node first.";
        return;
    }

    const name = document.getElementById("config-name").value.trim();
    const task = document.getElementById("config-task").value.trim();
    const instructions =
        document.getElementById("config-instructions").value.trim();

    const assistant =
        document.getElementById("config-assistant").value;

    if (!name || !task || !assistant) {
        document.getElementById("config-status").textContent =
            "Please complete Node Name, Task Name and AI Assistant.";
        return;
    }

    selectedNode.querySelector("strong").textContent = name;
    selectedNode.querySelector(".task").value = task;
    selectedNode.querySelector(".assistant").value = assistant;

    selectedNode.dataset.instructions = instructions;

    document.getElementById("config-status").textContent =
        "✓ Configuration saved successfully!";

    setStatus(name + " configuration updated.");

}

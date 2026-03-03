 [[WebSpatial SDK](https://webspatial.dev/docs/quick-example)](https://webspatial.dev/docs/quick-example), the bridge between the **No-Forms** logic and a cross-platform 3D environment.

Since you are targeting the [[PICO OS 6](https://developer.picoxr.com/pico-os-6/)](https://developer.picoxr.com/pico-os-6/) ecosystem (which natively supports WebSpatial), this first document is designed to guide the **`@refactor`** agent in setting up the bridge between the local **Ollama AI** and the **Spatial UI**.

---

# 🛠️ Task Document: No-Forms WebSpatial Prototype (v0.1)

**Project:** Spatial-OS / No-Forms

**Framework:** [[WebSpatial SDK](https://webspatial.dev/docs/quick-example)](https://webspatial.dev/docs/quick-example) + React

**Agent:** `@refactor`

**Goal:** Build a functional "Phone UI" floating in space that normalizes text via Ollama and creates connected 3D nodes.

---

## 1. Architecture Overview

The prototype will consist of three layers:

1. **Input Layer:** A standard React text field (The "Phone UI").
2. **Intelligence Layer:** A local proxy connecting to the **Ollama API** (`localhost:11434`).
3. **Spatial Layer:** WebSpatial components that render the output as floating, interactive panels.

---

## 2. Technical Setup Tasks

### TASK-NF-RE-001: Environment Initialization

* Initialize a new React project using Vite.
* Install the WebSpatial SDK: `npm install @webspatial/react-sdk`.
* Configure the **Ollama SDK** to allow Cross-Origin Resource Sharing (CORS) if testing from a browser.

### TASK-NF-RE-002: The "Phone UI" Capture Component

Implement a transparent, world-locked React component that acts as the entry point.

* **Feature:** A simple `input` field that stays fixed in the user's field of view.
* **Logic:** On `Enter`, send the raw text to the **No-Forms Normalization Prompt**.

### TASK-NF-RE-003: Ollama Integration (MCP Bridge)

Create a hook `useNoForms` that handles the communication with Ollama.

* **Prompt Engineering:** The prompt must instruct the LLM to return a **JSON object** containing:
* `type`: (e.g., Contact, Task, Event)
* `content`: The structured data.
* `connections`: IDs of related existing nodes.



---

## 3. Spatial Rendering Logic (The MCP Implementation)

The `@refactor` must use the [[WebSpatial Quick Example](https://webspatial.dev/docs/quick-example)](https://webspatial.dev/docs/quick-example) as a reference to materializes nodes.

```javascript
// Logic for the @refactor to implement
import { SpatialPanel } from "@webspatial/react-sdk";

const SpatialNode = ({ data }) => {
  return (
    <SpatialPanel 
      position={data.z_layer} // Map Z-Layer from MCP logic
      size={{ width: 400, height: 200 }}
      isTransparent={true}
    >
      <div className="node-card">
        <h3>{data.type}</h3>
        <p>{data.content}</p>
        {/* Render lines to connected target_ids here */}
      </div>
    </SpatialPanel>
  );
};

```

---

## 4. Acceptance Criteria for Prototype

* [ ] **Capture:** User types "Meeting with Maria tomorrow" in the floating UI.
* [ ] **Process:** Ollama returns a JSON Event object in < 1.5 seconds.
* [ ] **Display:** A new `SpatialPanel` appears in the room at `Z:1`.
* [ ] **Connection:** If "Maria" exists, a visual line (SVG/Three.js) connects the new node to the old one.

---


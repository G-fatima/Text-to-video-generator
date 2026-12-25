# 🎬 Text-to-Video Generation Workflow (n8n)

An automated AI workflow built with **n8n** that turns user chat messages into short videos. It uses an AI Agent powered by **OpenRouter** to refine prompts, sends them to a **Hugging Face Gradio Space** (ModelScope Text-to-Video), and retrieves the generated video seamlessly.

---

## ✨ Features
- **Interactive Chat Trigger:** Start video generation directly from a chat interface.
- **AI Prompt Enhancement:** Uses an AI Agent with OpenRouter to understand and optimize text prompts.
- **Automated Video Generation:** Connects to the Gradio API (`hitman6178/text-to-video-gradio-demo`) to generate videos via HTTP requests.
- **Asynchronous Polling & Parsing:** Fetches, processes, and extracts the final video output using JavaScript code nodes.

---

## 🏗️ Workflow Architecture

The workflow consists of the following nodes in sequence:

1. **When chat message received (Chat Trigger):** Captures the user's input prompt and starts the session.
2. **AI Agent (+ OpenRouter Chat Model):** Processes the user prompt and prepares it for video generation.
3. **HTTP Request (`POST`):** Sends the generation request to the Hugging Face Gradio endpoint:
   `https://hitman6178-text-to-video-gradio-demo.hf.space/gradio_api/call/generate_video`
4. **Chat (Send and Wait for Response / Response Node):** Manages the chat session feedback.
5. **HTTP Request1:** Polls/retrieves the status and response data from the Gradio API.
6. **Code in JavaScript:** Parses the API response to extract the generated video URL or file path.
7. **HTTP Request2:** Fetches the final generated video output.

---

## 🛠️ Prerequisites
- An active **n8n** instance (Cloud or Self-hosted).
- An **OpenRouter API Key** (for the Chat Model).
- Access to the [Hugging Face Gradio Text-to-Video Space](https://hitman6178-text-to-video-gradio-demo.hf.space/).

---

## 🚀 Setup & Installation

1. **Export/Clone the Workflow:**
   Download the workflow `.json` file from this repository.
2. **Import into n8n:**
   - Open your n8n dashboard.
   - Click on **Add workflow** → menu (`...`) → **Import from File**.
   - Select the downloaded `.json` file.
3. **Configure Credentials:**
   - Open the **OpenRouter Chat Model** node and add your OpenRouter API credentials.
4. **Check API Endpoints:**
   - Ensure the `HTTP Request` node URL points to your active Hugging Face Gradio space endpoint.
5. **Test the Workflow:**
   - Open the built-in **Chat** panel at the bottom of the n8n editor.
   - Send a prompt (e.g., *"A cute corgi running through a field of flowers, cinematic, 4k"*) and check the **Logs** tab.

---

## ⚠️ Known Limitations & Notes
- **Heavy Model Processing:** The underlying ModelScope Text-to-Video model on Hugging Face can take time to generate a video, especially on free CPU tiers. A GPU Space is recommended for faster results.
- **Timeout Errors (e.g., 524):** Long-running video generations may cause timeout issues if the response isn't handled asynchronously. For production use, ensure proper status polling or use the **Chat** node (`Send Message`) with **Response Mode: Using Response Nodes**.
- **n8n Version Compatibility:** Newer versions of n8n replace the legacy *Respond to Chat* node with the **Chat** node.

---

## 📄 License
This project is open-source and available under the [MIT License](LICENSE).

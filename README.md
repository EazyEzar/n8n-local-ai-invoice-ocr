# 🚀 n8n Local AI Invoice OCR & Data Extraction Pipeline

An automated n8n workflow for hands-off invoice and receipt data extraction from Google Drive to Airtable, powered by local Ollama AI models.

**🔗 [View this workflow on n8n](https://n8n.io/workflows/10405)**  
**👤 [Created by Ehsan](https://n8n.io/creators/ehsan-z/)**

**🚀 Try n8n:** [Get started with n8n](https://n8n.partnerlinks.io/spkrs32edelt)

---

## ✨ Overview

This n8n template creates a fully automated "hands-off" pipeline for processing financial documents. It's perfect for small businesses, freelancers, or operations teams who want to stop manually entering invoice and receipt data. Leverage the power of local AI for privacy and cost-effectiveness!

---

## 💡 How It Works

When you drop a new image file (or multiple image files) into a specific Google Drive folder, this workflow automatically:

* ☁️ **Triggers:** Detects new files in your designated Google Drive "inbox" folder.
* ⬇️ **Downloads:** Fetches the new file(s) from Google Drive.
* 🧠 **Performs OCR:** Extracts all raw text from the document using the local `benhaotang/Nanonets-OCR-s` AI model via Ollama.
* ✨ **Cleans & Structures Data:** Uses a second local AI model, `command-r7b` (via Ollama), to clean the messy OCR text and structure it into a clean, predictable JSON object (e.g., InvoiceNumber, TotalAmount, IssueDate, LineItems).
* 🗄️ **Saves to Airtable:** Creates a new record in your specified Airtable base with the structured data.
* 🧹 **Organizes Files:** Moves the original processed file to a "Done" folder or a "Failed" folder to keep your Google Drive tidy.

---

## 🛠️ Requirements

To run this workflow, you'll need:

1.  **n8n Instance:** A running n8n instance (self-hosted or cloud).
2.  **Google Drive Account:** For triggering the workflow and storing files.
3.  **Airtable Account:** To store the final, structured data.
4.  **Ollama (Local AI):** This template is designed to run locally for free. You must have Ollama running on your machine (e.g., Windows, macOS, Linux) and pull the following two models from your terminal:
    ```bash
    # For OCR (Optical Character Recognition)
    ollama pull benhaotang/Nanonets-OCR-s:F16

    # For Data Cleaning and Structuring (Large Language Model)
    ollama pull command-r7b:7b-12-2024-q8_0
    ```
    *(Note: This template was developed and tested on an **NVIDIA RTX 4080** for optimal local AI performance.)*

---

## 🚀 Setup Guide (10-15 Minutes)

The n8n workflow (`fin_ocr_V1.3.json`) contains numbered sticky notes that will guide you step-by-step.

1.  **Download the Workflow:**
    * Download the `fin_ocr_V1.3.json` file from this repository.
    * In your n8n instance, go to "Workflows" and click "New" -> "Import from File" and upload the downloaded JSON.

2.  **Airtable Base Duplication:**
    * Duplicate the pre-configured Airtable base to your own account using this link: [https://airtable.com/apptHu8glutmVeMb5/shrpowsDMM5r8mj1T](https://airtable.com/apptHu8glutmVeMb5/shrpowsDMM5r8mj1T)
    * Get your Airtable Personal Access Token (from your Airtable developer hub).

3.  **Ollama Model Setup:**
    * Ensure Ollama is running on your local machine.
    * Execute the `ollama pull` commands listed in the [Requirements](#requirements) section above to download the necessary AI models.

4.  **n8n Credentials Setup:**
    You will need to add three credentials in n8n:
    * **Google Drive (OAuth2):** Authorize your Google Drive account.
    * **Airtable (Personal Access Token):** Use the token obtained in step 2.
    * **Ollama (OpenAI API compatible):** Create an "OpenAI API" credential type in n8n.
        * Set the **Base URL** to your local Ollama server (e.g., `http://localhost:11434/v1`).
        * Use `ollama` as the **API Key** (this is a placeholder for Ollama).

5.  **Follow the Workflow Sticky Notes:**
    * Click through the workflow in n8n.
    * Follow the numbered sticky notes ([1] to [6]) to connect your credentials, select your Google Drive folders (inbox, done, failed), and choose your Airtable base and table.

---

## ⚙️ Customization

This template is highly flexible and can be adapted to your specific needs:

* **Use Cloud AI (e.g., GPT-4o, Claude 3):**
    * You can easily swap the local Ollama models for a cloud provider.
    * In the "AI Agent-OCR" and "Data Cleaner" nodes, simply change the **Credentials** to your chosen cloud AI provider (e.g., OpenAI, Anthropic) and update the **Model** name accordingly.

* **Add More Data Fields:**
    * To extract additional data (e.g., `SupplierVATNumber`, `ShippingAddress`), simply add the new field to the JSON schema in the prompt within the **Data Cleaner** node.
    * Then, map the new field from the AI's output to a new column in your **Airtable - Create a record** node.

---

## 📄 Data Cleaner Prompt

The custom prompt used in the "Data Cleaner" node is crucial for structuring your invoice data accurately. You can find the full prompt content here: [prompts/data_cleaner_prompt.txt](prompts/data_cleaner_prompt.txt)
*(If you created this file as suggested in Part 2, Step 3)*

---

## 🤝 Contribution

Feel free to open issues or submit pull requests if you have suggestions for improvements or encounter any bugs.

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).

# n8n Driver Risk Check Automation (Buonny)

This repository contains an advanced n8n automation workflow designed to **automatically consult driver risk data in the Buonny risk management platform**, widely used by transport and logistics companies in Brazil.

The workflow processes unstructured inputs (images, PDFs, text), extracts and validates driver information, applies debounce logic for multiple inputs, integrates with external APIs and AI, and returns structured risk analysis results.

## 🧠 Problem Solved

In transport logistics operations, checking a driver's status in a risk management platform like **Buonny** is often a manual and repetitive task.  
Operators typically need to:

- Receive driver documents in different formats (image, PDF, text)
- Extract CPF or personal data manually
- Validate incomplete or noisy inputs
- Handle multiple documents sent sequentially
- Manually access Buonny or related systems
- Copy, interpret, and forward the consultation results

This workflow fully automates the **driver consultation process**, reducing human error, saving time, and standardizing risk checks before transport operations.

## 💡 Workflow Summary

- The workflow is triggered by another workflow or external system.
- The input can be:
  - **Text data** (CPF or driver information)
  - **Images** containing driver documents
  - **PDF files** with driver data

### 🔍 OCR & Data Extraction
- A switch node routes the input based on its type.
- If the input is an image or PDF:
  - The **Google Vision OCR API** is used to extract text.
  - Custom JavaScript logic parses and normalizes driver identifiers (e.g. CPF).
- Invalid or incomplete extractions are safely ignored.

### ⏳ Debounce & Input Aggregation
- A **debounce mechanism** is applied using temporary lists and wait logic.
- This ensures that when multiple documents or messages are sent sequentially:
  - All inputs are collected
  - The workflow only proceeds once the **last item is received**
- This prevents duplicated or partial consultations.

### ✅ Data Validation
- Extracted driver data is validated and normalized.
- Only valid and complete information proceeds to the consultation stage.
- Invalid inputs are routed to a safe no-operation path.

### 🔗 Risk Management Consultation (Buonny)
- The workflow performs HTTP requests to:
  - Validate driver data
  - Query risk-related information through external services connected to Buonny
- Responses are parsed and structured for downstream processing.

### 🧠 AI Processing & Data Organization
- AI-powered parsing is used to:
  - Organize raw API responses
  - Normalize fields
  - Generate structured outputs suitable for operational use

### 📤 Output & Cleanup
- The workflow returns structured results such as:
  - Driver risk status
  - Consultation responses
  - Parsed and formatted data
- Temporary lists and cached inputs are deleted at the end of execution.

## 📸 Workflow Preview

<img width="1820" height="728" alt="image" src="https://github.com/user-attachments/assets/93d986cb-5c0e-4c91-bc70-a9b438755b8f" />


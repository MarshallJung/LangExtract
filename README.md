# OSHA Incident Analysis PoC with LangExtract

![Status](https://img.shields.io/badge/Status-Proof%20of%20Concept-blue)
![Technology](https://img.shields.io/badge/LangExtract-1.0.5-orange)
![Language](https://img.shields.io/badge/Python-3.10%2B-blue)
![Environment](https://img.shields.io/badge/Google%20Colab-Ready-yellow)

## 1. Objective

This repository contains a Proof of Concept (PoC) demonstrating how to transform unstructured text from OSHA safety incident reports into a structured, queryable dataset. The primary goal is to leverage Google's `langextract` library to perform sophisticated, schema-driven information extraction, turning narrative descriptions into actionable safety intelligence.

This project moves beyond simple keyword searching to provide a technically competent framework for deep safety analysis, enabling precise, data-driven answers to complex questions about incident trends, root causes, and operational areas.

## 2. Key Features

*   **Schema-Driven Extraction:** Uses few-shot examples to teach a Large Language Model (LLM) to extract data conforming to a precise, predefined `SafetyFinding` schema.
*   **Structured Data Output:** Converts raw CSV data with narrative fields into a clean, analysis-ready Pandas DataFrame.
*   **Hybrid Logic:** Combines deterministic business rules (e.g., mapping a 'fatality' flag to 'Critical' severity) with LLM-based inference for robust and accurate data processing.
*   **Context-Aware Analysis:** Utilizes both the event description and associated keywords from the source data to improve the accuracy of the LLM's extractions.
*   **Interactive & Reproducible:** The entire workflow is contained within a single Google Colab notebook, making it easy to share, execute, and demonstrate.

## 3. Technology Stack

*   **Core Library:** `langextract`
*   **Language Model:** Google Gemini (`gemini-2.5-flash-lite`)
*   **Data Manipulation:** Pandas
*   **Environment:** Python 3.10+ in Google Colab

## 4. How to Run This PoC

Follow these steps to replicate the analysis in your own Google Colab environment.

### Prerequisites

*   A Google Account.
*   A Gemini API Key. You can obtain one from [Google AI Studio](https://aistudio.google.com/app/apikey).
*   The OSHA incident data file in `.csv` format. I've included a small extract in the repo.

### Step-by-Step Instructions

1.  **Clone the Repository (Optional):**
    ```bash
    git clone [URL_to_your_repo]
    ```
    Alternatively, you can manually upload the `.ipynb` file to Google Colab.

2.  **Open in Google Colab:**
    Open the `OSHA_LangExtract_PoC.ipynb` notebook in Google Colab.

3.  **Configure the API Key:**
    *   In the Colab notebook, click the **"Key" icon** (Secrets) in the left sidebar.
    *   Click **"+ Add a new secret"**.
    *   **Name:** `GEMINI_API_KEY`
    *   **Value:** Paste your Gemini API key here.
    *   Ensure the **"Notebook access"** toggle is **ON**.
    *   *This keeps your API key secure and out of the notebook's code.*

4.  **Run the Notebook Cells:**
    Execute the cells in the notebook from top to bottom.
    *   **Step 1:** Installs the required libraries.
    *   **Step 2:** Loads your API key from Colab Secrets.
    *   **Step 3:** Defines the extraction logic for the LLM.
    *   **Step 4:** **Prompts you to upload your OSHA `.csv` file.** Click "Choose Files" and select your local data file.
    *   **Step 5-7:** These cells will process the data, run the extraction, and display the final, structured DataFrame along with example queries.

## 5. How It Works: The Extraction Pipeline

This PoC follows a structured, multi-stage process to ensure high-quality output:

1.  **Data Loading & Preparation:** The raw OSHA CSV is loaded. We select only the necessary columns (`report_id`, `event_desc`, `event_keyword`, `fatality`) and clean the data.

2.  **Schema Definition via Examples:** We don't just give the LLM a vague prompt. We provide two high-quality, structured examples (`langextract.data.ExampleData`) that teach the model *exactly* what a `SafetyFinding` object looks like. This "few-shot" approach is the core of `langextract`'s power.

3.  **Row-by-Row Processing:** For each incident report in the dataset:
    a.  **Business Logic First:** A rule checks if the incident was fatal. This determines the `severity` as "Critical" without needing the LLM, saving costs and ensuring 100% accuracy for the most severe cases.
    b.  **Contextual Prompting:** The `event_desc` (the narrative) is combined with the `event_keyword` list to create a rich, context-aware prompt for the LLM.
    c.  **`langextract` Execution:** The `lx.extract()` function sends the text and context to the Gemini model, which returns the structured data according to the examples we provided.

4.  **Analysis & Querying:** The list of structured `SafetyFinding` objects is loaded into a final Pandas DataFrame. This clean dataset is now ready for powerful, precise querying and analysis, as demonstrated in the final step of the notebook.

## 6. Example Output

After processing, the unstructured source data:

| report\_id | event\_desc                                         | fatality |
| :--- | :-------------------------------------------------- | :--- |
| 0830500    | Employee dies from head trauma in slip and fall off roof | X        |

...is transformed into a structured, queryable format:

| area | finding\_type | description                                                 | severity | root\_cause             | source\_document |
| :--- | :--- | :---------------------------------------------------------- | :--- | :---------------------- | :--- |
| Roof | Incident      | Employee fatality from head trauma after a slip and fall. | Critical | Fall From Elevation     | 0830500          |

## 7. Future Work & Potential Enhancements

This PoC establishes a strong foundation. Future enhancements could include:
*   **Scaling Up:** Testing the pipeline on the full OSHA dataset to evaluate performance and cost at scale.
*   **Web-Based UI:** Building a simple web application (e.g., using Streamlit or Gradio) to allow non-technical users to upload reports and ask questions.
*   **Automated Data Pipeline:** Creating an automated pipeline that periodically fetches new data and updates the structured dataset.
*   **Model Evaluation:** Comparing the performance and cost of different models (e.g., `gemini-2.5-pro` vs. `gemini-2.5-flash-lite`).

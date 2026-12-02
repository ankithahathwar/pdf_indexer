# PDF Indexer

**LLM-assisted hierarchical document structure extraction for text-based PDFs.**

PDF Indexer converts a PDF into a navigable JSON tree of sections and subsections, with physical page references, page ranges and node identifiers. It adapts its extraction strategy to the presence and format of a document's table of contents (TOC), rather than relying on a single fixed heading parser.

The project is designed as a document-ingestion and indexing component for applications such as document navigation, structured information retrieval and hierarchical retrieval-augmented generation (RAG). It generates the index; a downstream retrieval or question-answering system is not included.

## Key features

- Page-by-page text extraction with PyPDF2.
- LLM-assisted TOC detection within the first 20 pages, using the first 2,000 characters of each scanned page.
- Three extraction strategies: TOC with page numbers, TOC without page numbers, and documents without a TOC.
- Physical page tagging for content-based section location.
- LLM-assisted verification of section titles against their assigned pages.
- Hierarchical tree construction using dotted section codes, such as `1`, `1.1` and `1.1.1`.
- Structured JSON export with page boundaries and zero-padded node IDs.
- JSON response parsing and bounded retries for rate-limit errors in structure extraction and verification.

## Architecture

~~~mermaid
flowchart TD
    A["Text-based PDF"] --> B["Page-by-page text extraction"]
    B --> C{"Table of contents detected?"}
    C -->|Yes| D{"Page numbers detected?"}
    D -->|Yes| E["Extract section codes, titles and page references"]
    D -->|No| F["Match TOC entries to tagged document pages"]
    C -->|No| G["Infer headings from tagged document pages"]
    E --> H["Flat section list"]
    F --> H
    G --> H
    H --> I["LLM-assisted page verification"]
    I --> J["Assign page boundaries"]
    J --> K["Build hierarchical tree"]
    K --> L["Assign node IDs and export JSON"]
~~~

## How it works

| Stage | Implementation |
| --- | --- |
| Text ingestion | PyPDF2 extracts embedded text from each PDF page, maintaining document order. |
| TOC detection | LiteLLM queries the configured language model to identify TOC pages. Scanning stops after the first non-TOC page following a detected TOC. |
| Strategy selection | A regular expression checks whether the detected TOC contains lines ending in digits, serving as a simple page-number heuristic. |
| Structure extraction | The model returns a JSON array containing section codes, titles and proposed physical page indexes. |
| Verification | Each proposed title is checked against the text of its assigned page. The pipeline reports the model-based verification rate and flagged entries. |
| Tree construction | Parent section codes are derived by removing the final component of dotted section codes. Entries are attached to previously encountered parent nodes. |
| Export | The tree is serialized with the document name, total page count, page boundaries and node IDs. |

### Adaptive extraction strategies

| Path | Document structure | Approach |
| --- | --- | --- |
| A | TOC with page numbers | Extract the structure and page references directly from the TOC. |
| B | TOC without page numbers | Provide the TOC and physically tagged document text to locate section starts. |
| C | No TOC | Infer a hierarchy from headings in the physically tagged document text. |

Physical page tags use one-based numbering, for example `<physical_index_3>`. Printed TOC page numbers may differ from physical PDF page numbers when front matter is present; the verification stage helps identify such mismatches but does not automatically correct them.

## Technology stack

| Technology | Role |
| --- | --- |
| Python | Pipeline orchestration and tree construction |
| PyPDF2 | Embedded PDF text extraction |
| LiteLLM | Language-model interface |
| Groq / Llama 3.3 70B | Configured model for TOC detection, structure extraction and verification |
| Regular expressions | TOC page-number heuristic |
| python-dotenv | Environment configuration |
| JSON | Structured intermediate and final representations |

PyMuPDF is also listed in the project's dependencies, although the current PDF reader uses PyPDF2.

## Getting started

### Prerequisites

- A working Python 3 environment and pip.
- A Groq API key with access to the model configured in `config.py`.
- A PDF containing extractable text.

### 1. Clone the repository

~~~bash
git clone https://github.com/ankithahathwar/pdf_indexer.git
cd pdf_indexer
python -m venv .venv
~~~

Activate the virtual environment:

**Windows PowerShell**

~~~powershell
.\.venv\Scripts\Activate.ps1
~~~

**macOS / Linux**

~~~bash
source .venv/bin/activate
~~~

### 2. Install dependencies

~~~bash
python -m pip install -r requirements.txt
~~~

### 3. Configure the model

Create a `.env` file in the project root:

~~~dotenv
GROQ_API_KEY=your_groq_api_key
~~~

The default model identifier in [config.py](config.py) is:

~~~python
MODEL = "groq/llama-3.3-70b-versatile"
TOC_CHECK_PAGES = 20
~~~

If the configured model is unavailable, update the identifier to a compatible model supported by LiteLLM and configure the corresponding provider credentials.

Keep your API key private. The repository ignores `.env` and generated output files.

### 4. Generate an index

~~~bash
python main.py "path/to/document.pdf"
~~~

For a file named `document.pdf`, the current implementation saves the output to:

~~~text
outputs/document_groq_llama70b_2.json
~~~

The console reports page count, TOC detection, verification results, output path and number of top-level sections. If no structure can be extracted, the pipeline exits without producing a new index.

## Example output

The following is an illustrative index for a hypothetical ten-page document; it is not a measured result.

~~~json
{
  "doc_name": "document.pdf",
  "total_pages": 10,
  "structure": [
    {
      "title": "Introduction",
      "start_index": 1,
      "end_index": 3,
      "nodes": [
        {
          "title": "Background",
          "start_index": 3,
          "end_index": 5,
          "node_id": "0001"
        }
      ],
      "node_id": "0000"
    },
    {
      "title": "Methodology",
      "start_index": 5,
      "end_index": 10,
      "node_id": "0002"
    }
  ]
}
~~~

| Field | Meaning |
| --- | --- |
| `doc_name` | Input PDF filename |
| `total_pages` | Number of physical PDF pages |
| `structure` | List of top-level section nodes |
| `title` | Extracted section heading |
| `start_index` | Proposed one-based physical start page |
| `end_index` | Next flat section's start page, or total pages for the final entry |
| `nodes` | Nested subsections; omitted for leaf nodes |
| `node_id` | Zero-padded identifier assigned during recursive traversal |

The end boundary follows the next entry in the flat extraction order, including when that entry is a child. It is not necessarily the full extent of a parent section or an exclusive page boundary.

The pipeline can also be invoked from Python:

~~~python
from main import run

index = run("document.pdf")
if index is not None:
    print(index["total_pages"])
    print(index["structure"])
~~~

## Repository structure

~~~text
pdf_indexer/
├── main.py               # End-to-end pipeline and CLI entry point
├── config.py             # Model and extraction settings
├── pdf_reader.py         # Embedded text extraction
├── toc_detector.py       # TOC detection
├── structure_builder.py  # LLM extraction, JSON parsing and verification
├── tree_builder.py       # Page boundaries, tree construction and node IDs
├── requirements.txt      # Python dependencies
├── .gitignore
└── README.md
~~~

## Scope and limitations

- **Text-based PDFs:** image-only scans require an external OCR preprocessing step. OCR is not implemented in this repository.
- **Verification:** the reported accuracy is an LLM-based title/page agreement score, not a ground-truth benchmark. Flagged entries are reported, but the current pipeline still exports the extracted structure without repairing or removing them.
- **Long documents:** the content-based extraction paths send tagged full-document text to the configured model. Although page and token limits are declared in the configuration, automatic chunking is not implemented.
- **Tree assumptions:** section codes should be consistent and ordered with parents before children. Page ranges and printed page offsets may need further validation.
- **Runtime:** a model provider must be accessible. TOC detection has a separate model call without the rate-limit retry logic in the structure builder.
- **Privacy:** document text is transmitted to the configured model provider. Process only documents you are authorized to share with that provider, and review the provider's data-handling policies before processing sensitive files.

## Future improvements

Potential extensions include OCR for scanned documents, token-aware document segmentation, printed-to-physical page offset reconciliation, schema validation, automatic repair of flagged sections, subtree-aware page ranges and evaluation against annotated document structures. Integration with hierarchical retrieval and RAG pipelines is another natural next step.


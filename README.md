# Web Content Extraction and Structured Data Extraction using LangChain

## Overview

This project extracts information from web pages and converts unstructured webpage content into structured data using LangChain, Groq LLMs, Pydantic models, and Pandas.

The application:

1. Accepts a webpage URL as input.
2. Loads webpage content using LangChain WebBaseLoader.
3. Extracts textual information from the webpage.
4. Uses an LLM to identify and extract relevant entities.
5. Converts the extracted information into structured Pydantic objects.
6. Exports the results into CSV or Excel format.

---

## Features

* Webpage scraping using LangChain loaders
* Structured output extraction using Pydantic
* LLM-powered information extraction
* Automatic conversion to DataFrame
* Export results to CSV and Excel
* Easily customizable extraction schema

---

## Technologies Used

* Python
* LangChain
* Groq API
* Pydantic
* Pandas
* BeautifulSoup4
* Selenium (Optional)

---

## Project Workflow

### Step 1: Load Webpage

```python
loader = WebBaseLoader(url)
docs = loader.load()
```

### Step 2: Convert Documents to Text

```python
web_text_string = "\n".join(
    [doc.page_content for doc in docs]
)
```

### Step 3: Define Structured Schema

```python
class ContactInfo(BaseModel):
    Name_of_director: str
    year_of_joining: str
    Name_of_designation: str
    Name_of_company: str
```

### Step 4: Create Structured Output Model

```python
model_with_structure = llm.with_structured_output(ContactList)
```

### Step 5: Extract Information

```python
response = model_with_structure.invoke(
    f"Extract all directors from: {web_text_string}"
)
```

### Step 6: Save Results

```python
df = pd.DataFrame(
    [director.model_dump() for director in response.directors]
)

df.to_excel("directors.xlsx", index=False)
```

---

## Example Output

| Name_of_director        | year_of_joining | Name_of_designation    | Name_of_company |
| ----------------------- | --------------- | ---------------------- | --------------- |
| Vijay Shekhar Sharma    | N/A             | Chairman, MD & CEO     | Paytm           |
| Ashit Ranjit Lilani     | N/A             | Independent Director   | Paytm           |
| Ravi Chandra Adusumalli | N/A             | Non-Executive Director | Paytm           |

---

## Installation

Clone the repository:

```bash
git clone <repository-url>
cd <repository-name>
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file:

```env
GROQ_API_KEY=your_api_key_here
```

---

## Requirements

```txt
langchain
langchain-community
langchain-groq
pydantic
pandas
beautifulsoup4
lxml
selenium
python-dotenv
openpyxl
```

---

## Use Cases

* Corporate leadership extraction
* Board of directors analysis
* Company profile generation
* Lead generation
* Automated data collection
* Web-based information extraction pipelines

---

## Future Improvements

* Multi-page crawling
* PDF extraction support
* Vector database integration
* Streamlit frontend
* Batch URL processing
* RAG-based querying over extracted content

---

## Author

Harshit Dwivedi

M.E. in Artificial Intelligence

Machine Learning | Data Science | Generative AI
# Cinfo

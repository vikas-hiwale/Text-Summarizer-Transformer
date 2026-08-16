# Text Summarizer using Transformer

A deep learning based text summarization project that uses a Transformer-based T5 model to generate concise summaries from dialogue or text.

## Project Overview

This project implements an automatic text summarization system using the T5 Transformer architecture. The trained model processes input dialogue, performs text preprocessing and tokenization, and generates a concise summary.

The trained model is integrated with a FastAPI backend and a simple HTML interface for testing the summarization system.

## Features

* Transformer-based text summarization
* T5 model architecture
* Dialogue preprocessing
* Tokenization using T5 tokenizer
* Beam search based summary generation
* FastAPI backend
* HTML-based user interface
* CPU/GPU device support
* REST API endpoint for summarization

## Technologies Used

* Python
* PyTorch
* Hugging Face Transformers
* T5
* FastAPI
* Uvicorn
* Jinja2
* HTML

## Project Structure

```text
Text-Summarizer-Transformer/
│
├── Text Summarizer App/
│   ├── app.py
│   └── index.html
│
├── Text_summarizer.ipynb
├── samsum-train.csv
├── samsum-validation.csv
├── samsum-test.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## Model

The project uses a trained T5 model for text summarization.

The trained model is stored locally in:

```text
Text Summarizer App/saved_summary_model/
```

The trained model and training checkpoints are not included in this GitHub repository because of their large file sizes.

Training checkpoints are stored locally under:

```text
results/
```

## Application

The FastAPI application loads the trained model and tokenizer from the `saved_summary_model` directory.

The application provides:

```text
POST /summarize/
```

for generating summaries and:

```text
GET /
```

for loading the web interface.

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Text-Summarizer-Transformer.git
cd Text-Summarizer-Transformer
```

Install the required packages:

```bash
python -m pip install -r requirements.txt
```

Make sure the trained model is available inside:

```text
Text Summarizer App/saved_summary_model/
```

## Running the Application

Open a terminal inside:

```text
Text Summarizer App
```

Run:

```bash
python -m uvicorn app:app --reload
```

The application will be available at:

```text
http://127.0.0.1:8000/
```

## API Usage

The summarization endpoint is:

```text
POST /summarize/
```

Example request:

```json
{
    "dialogue": "Person A discusses the project with Person B and they agree to complete the work by tomorrow."
}
```

The API returns:

```json
{
    "summary": "The project will be completed by tomorrow."
}
```

## Training

The project includes the training notebook:

```text
Text_summarizer.ipynb
```

The notebook contains the model training workflow and dataset processing.

The datasets used by the project are:

* SAMSum training dataset
* SAMSum validation dataset
* SAMSum test dataset

## Future Improvements

* Improve summary quality through further fine-tuning
* Add evaluation metrics such as ROUGE
* Improve the web interface
* Add support for larger documents
* Deploy the application as a web service
* Host the trained model using a suitable model repository

## Author

Vikas Hiwale

## License

This project is created for educational and academic purposes.

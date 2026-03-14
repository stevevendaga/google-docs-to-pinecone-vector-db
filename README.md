# Google Docs to Pinecone Integration

A workflow that extracts content from Google Docs and stores it in Pinecone vector database for efficient retrieval and search capabilities.

## Features

- **Google Docs Integration**: Fetches documents directly from Google Docs using OAuth authentication
- **Vector Storage**: Stores document embeddings in Pinecone vector database
- **AI-Powered Embeddings**: Uses OpenAI embeddings for semantic understanding
- **Text Processing**: Automatically splits large documents into manageable chunks
- **Automatic Workflow**: Processes documents with minimal manual intervention

## Architecture

The workflow consists of several interconnected components:

- **Manual Trigger**: Initiates the workflow execution
- **Google Docs Node**: Retrieves document content from provided URL
- **Pinecone Vector Store**: Stores processed document vectors
- **OpenAI Embeddings**: Generates vector representations of text
- **Document Loader**: Handles document data processing
- **Text Splitter**: Breaks down large documents into smaller chunks (200 characters with 20-character overlap)

## Setup Requirements

- Google Docs OAuth credentials
- Pinecone API key
- OpenAI API key
- Document URL with appropriate access permissions

## Usage

1. Configure all required credentials
2. Provide the Google Docs URL to process
3. Execute the workflow manually
4. Content will be automatically converted to vectors and stored in Pinecone

## Benefits

- Enables semantic search on document content
- Efficient storage and retrieval of large document collections
- Automatic text chunking for optimal performance
- Seamless integration between Google Docs and vector databases
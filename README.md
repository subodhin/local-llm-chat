# Chat App

This is a simple chat application built with Express, Socket.io, and a local Ollama model.

## Features

- Real-time chat functionality using Socket.io
- Integration with a local Ollama model to generate responses
- React-based frontend interface

## Prerequisites

- **Hardware Requirements**:
  - Minimum 8 GB RAM
  - Minimum 2 GHz dual-core processor
  - 500 MB of free disk space

- **Software Requirements**:
  - Node.js
  - npm
  - Ollama model installed and accessible via the command line
  - Built on Linux OS (Ubuntu)

## Installation

1. Clone the repository:

    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2. Install the dependencies:

    ```bash
    npm install
    ```

3. Build the React frontend:

    ```bash
    cd <frontend-directory>
    npm install
    npm run build
    cd -
    ```

4. Install Ollama:

    ```bash
    curl -fsSL https://ollama.com/install.sh | sh
    ```

5. Verify Ollama installation:

    ```bash
    which ollama
    ```

6. Check installed models:

    ```bash
    ls ~/.ollama/models
    ```

## Running the App

1. Start the server:

    ```bash
    node src/server.js
    ```

2. Open your browser and navigate to `http://localhost:5000`.

## Usage

- Open the chat application in your browser.
- Enter a message in the chat input and press enter.
- The message will be sent to the server, processed by the local Ollama model, and the response will be displayed in the chat.

## Managing Ollama

1. Run the Ollama model:

    ```bash
    ollama run phi
    ```

2. Check if Ollama is already running:

    ```bash
    ps aux | grep ollama
    ```

3. Restart Ollama:

    ```bash
    kill <pid>
    ollama serve
    ```

## Troubleshooting

- Ensure the Ollama model is installed and accessible via the command line.
- Check the server logs for any errors related to the `exec` function.

## Related Repository

- Frontend: [Local LLM Chat UI](https://github.com/subodhin/local-llm-chat-ui)

## License

This project is licensed under the MIT License.

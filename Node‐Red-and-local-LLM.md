This page contains the background information for my Node-Red LLM related videos.

## Setup

1. Install the following dependencies that are required for Whisper (audio transcription model):
````
sudo apt-get install python3.13-venv
sudo apt-get install ffmpeg
````

2. Install this node from the Palette Manager in Node-Red: `@background404/node-red-contrib-whisper`. This will install the Whisper node and also the model behind it.

3. Install Ollama for large language model: [Use command under Linux/Install](https://docs.ollama.com/linux#manual-install)

4. Test the LLM and also download the llama3.2 model that we will use. Run this in the command line on your server:
````
ollama run llama3.2
````

5. Install my example flow: [Node-Red flow](https://github.com/nygma2004/km/blob/main/llm01.json)

6. To use audio recording function in Chrome, add your dashboard URL to the "Insecure Origins treated as secure" section in [Chrome flags](chrome://flags/)

[![Video](https://img.youtube.com/vi/khk10QXBE9E/0.jpg)](https://www.youtube.com/watch?v=khk10QXBE9E)




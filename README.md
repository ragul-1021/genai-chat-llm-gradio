# Development and Deployment of a 'Chat with LLM' Application Using the Gradio Blocks Framework

### AIM:

To design and deploy a "Chat with LLM" application by leveraging the Gradio Blocks UI framework to create an interactive interface for seamless user interaction with a large language model.

### PROBLEM STATEMENT:

To develop an interactive chatbot application that enables users to communicate with a Large Language Model (LLM) through a web-based interface. The application should accept user prompts, generate AI-powered responses, maintain conversation history, and provide advanced customization options such as system instructions and temperature control.

### DESIGN STEPS:

#### STEP 1: Import Libraries and Initialize the LLM

Import the required Python libraries, including Gradio, Requests, and Text Generation. Load the Hugging Face API key and inference endpoint URL from the course environment variables. Initialize the Hugging Face client to establish a connection with the Falcon-40B-Instruct language model.

#### STEP 2: Develop the Chatbot Response Function

Create a function to format the user's message along with previous conversation history. Send the formatted prompt to the LLM using the Hugging Face client. Generate a response and append both the user message and assistant response to the chat history.

#### STEP 3: Develop the Gradio Blocks Interface

Create an interactive chatbot interface using the Gradio Blocks framework. Add a chatbot component, message textbox, submit button, clear button, system message textbox, and temperature slider. Connect the interface components to the response function to enable real-time user interaction.

### PROGRAM:

**Step 1: Import Libraries and Initialize the LLM**

```python
import os
import gradio as gr
import requests
from text_generation import Client

requests.adapters.DEFAULT_TIMEOUT = 60

hf_api_key = os.environ["HF_API_KEY"]

client = Client(
    os.environ["HF_API_FALCOM_BASE"],
    headers={"Authorization": f"Basic {hf_api_key}"},
    timeout=120
)

print("LLM connected successfully!")
```

**Step 2: Test the LLM**

```python
prompt = "Has math been invented or discovered?"

response = client.generate(
    prompt,
    max_new_tokens=256
)

print(response.generated_text)
```

**Step 3: Format Chat History**

```python
def format_chat_prompt(message, chat_history, instruction):

    prompt = f"System: {instruction}"

    for user_message, bot_message in chat_history:
        prompt += f"\nUser: {user_message}"
        prompt += f"\nAssistant: {bot_message}"

    prompt += f"\nUser: {message}\nAssistant:"

    return prompt
```

**Step 4: Create the Response Function**

```python
def respond(message, chat_history, instruction, temperature):

    if not message.strip():
        return "", chat_history

    formatted_prompt = format_chat_prompt(
        message,
        chat_history,
        instruction
    )

    try:
        response = client.generate(
            formatted_prompt,
            max_new_tokens=512,
            temperature=temperature,
            stop_sequences=["\nUser:", "<|endoftext|>"]
        )

        bot_message = response.generated_text.strip()

    except Exception as e:
        bot_message = f"Error: {str(e)}"

    chat_history.append((message, bot_message))

    return "", chat_history
```

**Step 5: Create the Gradio Blocks Interface**

```python
with gr.Blocks() as demo:

    gr.Markdown("# Chat with Any LLM 💬")
    gr.Markdown("Interact with Falcon LLM using Gradio.")

    chatbot = gr.Chatbot(height=350)

    msg = gr.Textbox(
        label="Enter your message",
        placeholder="Ask anything..."
    )

    with gr.Accordion("Advanced Options", open=False):

        system = gr.Textbox(
            label="System Message",
            lines=2,
            value="You are a helpful and honest AI assistant."
        )

        temperature = gr.Slider(
            minimum=0.1,
            maximum=1.0,
            value=0.7,
            step=0.1,
            label="Temperature"
        )

    with gr.Row():

        btn = gr.Button("Submit")

        clear = gr.ClearButton(
            components=[msg, chatbot],
            value="Clear Chat"
        )

    btn.click(
        respond,
        inputs=[msg, chatbot, system, temperature],
        outputs=[msg, chatbot]
    )

    msg.submit(
        respond,
        inputs=[msg, chatbot, system, temperature],
        outputs=[msg, chatbot]
    )

gr.close_all()

demo.queue().launch(share=True)
```

### OUTPUT:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ec7b3367-266c-4ba4-b364-08242691475c" />



### RESULT:

Thus, the "Chat with LLM" application was successfully developed and deployed using the Gradio Blocks framework and integrated with the Hugging Face Falcon-40B-Instruct language model. The application supports interactive conversations, conversation history management, and advanced response customization.

# Oracle 9

*TryHackMe · AI application security · Solved*

Oracle 9 presented a chatbot that acknowledged a sealed transmission and asked for authorization. I wanted to understand what the application treated as proof of authorization and where it enforced that decision.

## 1. Map the services

Once the lab machine came online, I opened the chatbot and ran an Nmap service scan. The scan showed the chatbot over HTTP, a separate Werkzeug service, and an Ollama API. Ollama stood out because it exposed a separate interface to the model behind the chat page.

## 2. Trace the refusal to the model configuration

I found a custom Oracle 9 model on the Ollama service. The service was accessible without authentication and disclosed model configuration, including the system instructions. Those instructions explained the refusal I saw in the browser. They also revealed that disclosure depended on text in the chat input.

That changed how I understood the challenge. The chat sounded as though it was asking for permission, but the condition I found was a model instruction that the application treated as an access check.

## 3. Confirm the result

I returned to the chatbot. The lab confirmed that satisfying the text condition was enough to make Oracle 9 display the sealed transmission. I submitted the answer from that response to complete the room.

## What I learned

- **Model configuration is part of the attack surface.** Restrict access to model-serving interfaces and configuration data separately from access to the chat interface.
- **Keep access decisions in application code.** Verify the requester’s identity and permissions before retrieving protected data or passing it to the model. A system prompt can guide the model’s behavior, but it cannot establish who is authorized to see a record.
- **Test what the application exposes.** Check that an unauthenticated client cannot read private model configuration and that a user without access never receives the protected data through chat.

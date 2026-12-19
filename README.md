# NexiAgent Chat — sito Netlify

Sito statico (un solo `index.html`, nessuna build) che chatta **dal vivo** con
NexiAgent, il modello AI di Nexiquar creato da zero, tramite l'API Gradio
pubblica dello Space Hugging Face:

- Space: https://huggingface.co/spaces/Nexiquar/Nexiquar-LLM-Zero
- API: `POST https://nexiquar-nexiquar-llm-zero.hf.space/gradio_api/call/chat`
  con `{"data":["messaggio"]}`, poi
  `GET .../gradio_api/call/chat/<event_id>` (SSE, `event: complete`).
- CORS verificato il 2026-12-19: preflight OPTIONS e POST/GET rispondono
  `Access-Control-Allow-Origin` per l'origine del sito, quindi il browser può
  chiamare lo Space direttamente da Netlify, senza proxy e senza chiavi.
- Quando lo Space viene aggiornato con il nuovo training, il sito usa
  automaticamente la nuova versione (stesso endpoint).

## Pubblicazione su Netlify (account GitHub Informatibotweb)

Opzione A — da GitHub (consigliata, si aggiorna da sola):
1. Crea un repo GitHub (es. `Informatibotweb/NexiAgent-Chat`) con questi file
   (`index.html`, `netlify.toml`, `README.md`) nella root.
2. Su https://app.netlify.com accedi con **Continue with GitHub**
   (account Informatibotweb).
3. **Add new site → Import an existing project → GitHub**, scegli il repo.
4. Build command: vuoto. Publish directory: `.` (già in `netlify.toml`).
5. **Deploy**. Nome sito suggerito: `nexiagent-chat`
   → https://nexiagent-chat.netlify.app

Opzione B — drag & drop: su https://app.netlify.com/drop trascina la cartella
`nexiagent-chat-netlify` (o lo zip scompattato).

Nessun costo: Netlify gratuito + Space Hugging Face gratuito.

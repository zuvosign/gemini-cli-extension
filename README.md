# ZuvoSign for Gemini CLI

Send PDFs for e-signature from Gemini CLI, see who has signed, send reminders, get the signed PDF and check the
signatures in any PDF, with your own ZuvoSign account.

## Install

```bash
gemini extensions install https://github.com/zuvosign/gemini-cli-extension
```

Then, inside Gemini CLI:

```text
/mcp auth zuvosign
```

A ZuvoSign page opens in your browser. Sign in and choose Allow. You can remove the connection at any time in
ZuvoSign under Settings, Connected apps.

## What it can do

Send a PDF to one or more people to sign, send a saved template, say who has signed, send a reminder, cancel a
request, give links to the signed PDF and its certificate of completion, and check the digital signatures in a PDF.
Sending is a separate step: the assistant shows you what will be sent and asks first.

Gemini CLI cannot pass a file to a tool, so ZuvoSign gives you a private upload link (30 minutes, used once).

## More

- Guide: https://zuvosign.com/integrations/ai-assistants
- Privacy: https://zuvosign.com/legal/privacy
- Terms: https://zuvosign.com/legal/terms
- Support: hello@zuvosign.com

Signatures are simple electronic signatures with an audit trail and the ZuvoSign seal.

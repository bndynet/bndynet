# Composer & interaction

Busy/streaming state, reply (quote) blocks, and the default composer's voice input.

- [Busy and streaming](#busy-and-streaming)
- [Attachments and pending files](#attachments-and-pending-files)
- [Reply blocks](#reply-blocks)
- [Default composer voice input](#default-composer-voice-input)

## Busy and streaming

`<i-chat>` exposes one read-only submission lock, `busy`. It is true while a submission is passing through `beforeSend` middleware or while any non-error assistant message is streaming. The default composer keeps its textarea editable for the next draft while blocking Send, voice input, and slotted actions; during streaming, Send is replaced by Cancel.

Listen to `busy-change` when extra UI or a custom composer needs the same lock. Use `streaming-change` separately when the UI needs to know whether Cancel is available:

```javascript
let busy = chatEl.busy;
let streaming = false;

chatEl.addEventListener("busy-change", (e) => {
  busy = e.detail.busy;
  customSendButton.disabled = busy;
});

chatEl.addEventListener("streaming-change", (e) => {
  streaming = e.detail.streaming;
  customCancelButton.hidden = !streaming;
});
```

When you provide a custom composer through `slot="input"`, dispatch a bubbling, composed `send` event and guard the local button/keyboard path with `busy`. `<i-chat>` performs the same check at its event boundary, so a stale or incorrectly enabled custom button still cannot start a second submission:

```javascript
function sendFromCustomInput(content) {
  const text = content.trim();
  if (!text || busy) return;

  customInputEl.dispatchEvent(
    new CustomEvent("send", {
      detail: { content: text },
      bubbles: true,
      composed: true,
    }),
  );
}
```

In the host `send` listener, create the streaming assistant placeholder before the first network `await`. This hands the lock from submission preprocessing to streaming without briefly unlocking the composer:

```javascript
chatEl.addEventListener("send", async (e) => {
  const run = chatEl.createRunController();
  run.start([textPart("", { id: "body", status: "streaming" })]);

  // Network work starts only after run.start().
  await streamReply(e.detail.content, run);
});
```

Use the same lifecycle for a backend that returns one complete response. `start()` does not require initial parts; it keeps the chat busy while the request is pending, and `complete()` supplies the final message in one update:

```javascript
chatEl.addEventListener("send", async (e) => {
  const run = chatEl.createRunController();
  run.start();

  try {
    const answer = await fetchReply(e.detail.content);
    run.complete({
      parts: [textPart(answer, { id: "body", status: "complete" })],
    });
  } catch {
    run.fail("Request failed");
  }
});
```

The demo uses these same `ChatRunController` paths for complete and simulated streaming responses, so its busy, completion, and cancellation behavior exercises the public integration API.

## Attachments and pending files

Add `enable-attachments` to `<i-chat>` or standalone `<i-chat-input>` to enable the file picker and accept files pasted into the textarea. The composer shows image thumbnails and filenames above the text field. Users can remove files before sending or send attachments without text.

Set `attachmentOptions` on either element to apply optional limits. The picker and paste use the same rules, and a batch keeps the eligible files in order even if other files are rejected.

```javascript
chat.enableAttachments = true;
chat.attachmentOptions = {
  accept: "image/*,.pdf", // Comma-separated MIME types, wildcards, or extensions.
  maxFileBytes: 5 * 1024 * 1024, // Inclusive limit per file in bytes.
  maxFiles: 5, // Total attachments allowed in one draft.
};

chat.addEventListener("send", async ({ detail: { content, files = [] } }) => {
  const parts = content ? [textPart(content)] : [];
  for (const file of files) {
    parts.push({
      id: nextPartId("file"),
      type: "file",
      mediaType: file.type || "application/octet-stream",
      name: file.name,
      size: file.size,
      url: await uploadFile(file), // Your application's upload function.
    });
  }
  chat.addMessage({
    id: crypto.randomUUID(),
    role: "self",
    parts,
    timestamp: Date.now(),
  });
});
```

Omit any option to leave that restriction unset. The app still owns uploading, server-side validation, and the message history. A `send` event carries the original files in selection order and omits `files` for text-only submissions.

### Validate a submission in `beforeSend`

`beforeSend(content, { files, conversationId, signal })` runs for text, attachments, and mixed submissions. The first argument and the return value remain text. For a file-only submission, `content` is `""`; for a text-only submission, `files` is empty. Return `null` or `undefined` to block submission and keep the attachment draft. Use the abort signal for asynchronous validation when the application may switch conversations.

```javascript
chat.use({
  name: "require-message-content",
  beforeSend(content, { files }) {
    const text = content.trim();
    return text || (files.length > 0 ? "" : null);
  },
});
```

### Reuse the composer across conversations

When the app reuses `<i-chat>` for another conversation, set `conversationId` (HTML attribute `conversation-id`) alongside its message history. Changing the ID clears the default composer's draft and aborts any submission still in `beforeSend`. Keep the ID stable for history refreshes in the same conversation. Standalone `<i-chat-input>` supports the same property for clearing its draft.

```javascript
function openConversation(conversation) {
  chat.conversationId = conversation.id;
  chat.messages = conversation.messages;
}
```

To start a blank conversation, use `chat.clear({ resetComposer: true })`. It clears messages and the full default composer draft, stops dictation, and aborts pending text or attachment submissions in `beforeSend`. Calling `chat.clear()` with the default options keeps the text draft and lets pending text-only submissions finish while dropping any pending attachments.

When uploading in a `send` listener, capture the destination conversation at the start of the listener so that a subsequent switch does not change where the app stores the result. The receiving app owns upload retries and errors after handoff.

The browser must expose an actual file when pasting. Normal text paste still works, including when clipboard data contains both text and files. Images that cannot be displayed fall back to the filename. Labels and validation messages use the composer [localization settings](./localization.md).

`<i-chat>` renders sent image `file` parts inline and other types as links (see [File parts](./parts.md#file--attachments)). **Built-in → Attachments** shows the built-in picker, paste, and previews. **Slots → Input actions** shows how to build a custom attachment picker and preview with the toolbar slot.

## Reply blocks

Show quoted content **under** an existing message (e.g. after the user taps Reply in `message-actions`). The component only **renders** these blocks; you still own the composer (`<i-chat-input>` or `slot="input"`).

| Method                        | Returns              | Description                                                                                                                                                                                                                        |
| ----------------------------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `replyMessage(id, info?)`     | `string` (block key) | Adds a quote block under the message with `id`. Each call **stacks** another block on the same message. `info` is optional display fields (`parts`, `avatar`, `role`, …) — you can pass the `ChatMessage` being quoted.            |
| `clearReplyMessage(idOrKey?)` | —                    | Message `id` → remove **all** blocks under that message; block `key` from `replyMessage` → remove one block; omit → clear every reply block. No-op when nothing matches. **`removeMessage(id)`** also clears blocks for that `id`. |

Blocks reuse `<i-chat-message>` in quote mode (charts, forms, Mermaid fences, etc. still render). Style with `.message-replies`, `.message-reply`, and `.message--reply`.

**`message-action` example** (listen on `<i-chat>`; `detail.message` is the row that was acted on):

```javascript
chat.addEventListener("message-action", (e) => {
  const { action, message } = e.detail;
  if (action === "reply") {
    chat.replyMessage(message.id, {
      id: message.id,
      parts: message.parts,
      role: message.role,
      avatar: message.avatar,
      timestamp: message.timestamp,
    });
  } else if (action === "clear-reply") {
    chat.clearReplyMessage(message.id);
  }
});
```

```html
<div slot="message-actions">
  <button type="button" data-action="reply">Reply</button>
  <button type="button" data-action="clear-reply">Clear quote</button>
</div>
```

The same methods exist on **`<i-chat-messages>`** when you use the message list without `<i-chat>`.

## Default composer voice input

The built-in `<i-chat-input>` can show a voice button next to Send:

- `showVoiceInput=true` (default): render the voice button **only** when Web Speech API is supported by the current browser.
- `showVoiceInput=false`: never render the voice button.

```html
<!-- Hide voice button in the default composer -->
<i-chat show-voice-input="false"></i-chat>
```

On **`<i-chat>`**, you can set the same voice-related attributes; they are passed through to the default `<i-chat-input>` (ignored when using `slot="input"`):

- `show-voice-input`
- `voice-lang`
- `voice-listening-label`
- `voice-diagnostics`

When using `<i-chat-input>` directly, the same properties are available:

- `showVoiceInput` (`boolean`, default `true`)
- `voiceLang` (`string`, BCP 47, e.g. `zh-CN`, `en-US`; defaults to `navigator.language`)
- `voiceListeningLabel` (`string`, default `''`) — shown centered over the textarea while dictating; empty → localized default from `locale` / `labels.voiceListening`
- `voiceDiagnostics` (`boolean`, default `false`) — logs recognition milestones to the console (`console.debug`)
- `locale` (`string`, BCP 47; built-ins `en` / `zh` / `zh-CN`) and `labels` (`Partial<ComposerLabels>`) — localize the composer strings (placeholder, send/cancel/voice labels). Empty `placeholder` / `voiceListeningLabel` attributes fall back to these. `<i-chat>` forwards `config.locale` and `config.labels.composer` here automatically.

**Testing speech-to-text (Web Speech API):**

- Use a **supported browser** (e.g. **Chrome / Edge**; Safari has partial support; **Firefox** usually has no `SpeechRecognition`).
- Serve the page over **HTTPS** or **`http://localhost`** so the browser will prompt for **microphone** access; allow it when asked.
- **Chrome** typically sends audio to a **cloud** recognition service — you need **network access**; offline or blocked Google endpoints can yield no transcript.
- Match **`voice-lang`** to what you speak (e.g. `zh-CN` for Mandarin, `en-US` for American English).
- Open DevTools → **Console** if nothing appears: errors like `not-allowed` (permission) or `network` point to environment issues, not the component.

**If there is no transcript and no red errors in the console**, use **`voice-input` events** (they bubble with `composed: true`, so you can listen on `<i-chat>` or `document`). Expected order after clicking the mic:

| `detail.kind`         | Meaning                                                                                                                                                                                          |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `session-started`     | `start()` succeeded (`lang` in `detail`).                                                                                                                                                        |
| `recognition-started` | The recognition service actually began listening — if this never fires, the engine did not start.                                                                                                |
| `result`              | (Only if `voice-diagnostics` / `voiceDiagnostics` is on) partial stats while text updates.                                                                                                       |
| `error`               | Always emitted for engine errors; check `detail.code` (`no-speech`, `network`, `not-allowed`, …). For `network`, `detail.hint` explains that Chrome needs outbound access to the speech backend. |
| `session-stopped`     | You clicked the button to stop dictation.                                                                                                                                                        |
| `session-ended`       | Dictation ended after a fatal error (e.g. `network`, `not-allowed`); the Listening overlay is cleared.                                                                                           |

**`detail.code === 'network'` (Chrome / Edge):** the browser could not reach the **remote speech recognition service** (not a bug in this component). Fix by: using a network that allows that traffic, disabling VPN/proxy that blocks it, trying another network, or using **server-side ASR** instead of Web Speech API for locked-down environments.

Enable extra logging: set **`voice-diagnostics`** on `<i-chat>` or `<i-chat-input>` (property `voiceDiagnostics`). That turns on `console.debug` lines (in Chrome you may need **Default levels → Verbose** to see them).

```javascript
document.querySelector("i-chat").addEventListener("voice-input", (e) => {
  console.log("voice-input", e.detail);
});
```

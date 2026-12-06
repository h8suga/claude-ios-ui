# Bridge Protocol v1 (claude-ios-ui <-> claude-bridge host)

Transport: WebSocket. Host = claude-bridge server on the PC (port 8718, token auth via ?token=).

## Client -> Host
{ "type": "hello" }
{ "type": "list_sessions" }
{ "type": "start", "cwd": "D:/Projects/X", "resume": "<sessionId>"? , "model"? }
{ "type": "prompt", "sessionId", "text" }
{ "type": "approve", "requestId", "allow": true|false }
{ "type": "interrupt", "sessionId" }
{ "type": "set_mode", "sessionId", "mode": "default"|"acceptEdits"|"bypassPermissions"|"plan" }
{ "type": "history", "sessionId", "since": <seq> }

## Host -> Client
{ "type": "hello", "token": "first6…" }
{ "type": "session_list", "sessions": [{ "sessionId", "title", "mtime", "cwd" }] }
{ "type": "started", "sessionId", "resume" }
{ "type": "sdk", "seq", "msg": <raw SDKMessage JSON> }        // stream; seq for resume
{ "type": "tool_request", "requestId", "toolName", "input", "title"?, "description"?, "toolUseID"? }
{ "type": "tool_decision", "requestId", "behavior": "allow"|"deny" }
{ "type": "error", "message" }
{ "type": "session_closed", "sessionId" }

## Mapping to ClaudeUI SessionState
- .send(text)            -> prompt
- .stop                  -> interrupt
- assistant text blocks  -> session.appendResponse(chunk, responseID: msg.uuid ?? session_id)
- result                 -> session.finishResponse(responseID:)
- tool_request           -> approval card; approve/deny -> {type:"approve"}
- system/init            -> session_id bind, cwd, tools list
- stream_input session   -> started.sessionId stored for prompt/interrupt

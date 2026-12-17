# Hotkey dictation

`bin/dictate` turns the reader's transcription into a system-wide dictation hotkey, all on the
laptop: press a key, talk, press again, and the text is pasted at the cursor.

1. A recorder writes 16 kHz mono WAV (`sox`).
2. whisper.cpp transcribes it with the dictation dictionary: terms ranked by recent use as the
   prompt, every correction afterwards, hits recorded in the usage log.
3. A small local model ([Ollama](https://ollama.com)) lays the text out: paragraphs, greeting and
   sign-off on their own lines for an email, spoken "new line" and "new paragraph". It may not
   change the words. If it does, the plain transcript is used. Under 25 words the model is skipped.
4. The result is pasted at the cursor and the clipboard put back.

About 5 seconds for a short email on an M3 Pro (2 s Whisper, 3 s layout).

## Install

```bash
brew install whisper-cpp sox ollama
brew services start ollama
ollama pull gemma3:4b
```

Plus a Whisper model at `~/.cache/whisper/ggml-large-v3-turbo.bin` (see the README).
Settings, in the environment or `~/.feedback-reader/config.env`: `FR_DICTATE_MODEL` (default
`gemma3:4b`, `none` for no layout), `FR_DICTATE_LANG` (default `en`), `FR_DICTATE_STYLE` (one line
of house style for the layout model, e.g. `British spelling.`).

Learning from corrections: `FR_DICTATE_RULES` (default `~/.feedback-reader/dictate-rules.md`) holds
layout rules, one per `- ` line, added to the model's instructions. `dictate learn < final.txt`
pairs the last dictation (kept in `~/.feedback-reader/dictate/last.json`) with the version you
actually sent, in `FR_DICTATE_CORRECTIONS` (default `~/.feedback-reader/dictate-corrections.jsonl`).
`dictate eval --show` lays every stored transcript out again with today's rules and scores it
against your version, so a new rule can be kept only if the score holds. While it runs, `dictate
wav` prints `dictate: stage format` on stderr when the layout model starts, for a status display.

Try it without a hotkey:

```bash
rec -c 1 -r 16000 -b 16 /tmp/d.wav    # Ctrl-C to stop
bin/dictate wav /tmp/d.wav --app "Mail"
```

## Hammerspoon binding

[Hammerspoon](https://www.hammerspoon.org) records and pastes. Hammerspoon asks for microphone
access the first time. Cmd+Shift+Space toggles, Esc cancels a recording.

```lua
local HOME = os.getenv("HOME")
local DICTATE = HOME .. "/feedback-reader/bin/dictate"   -- where you cloned this repo
local WAV = HOME .. "/.feedback-reader/dictate/last.wav"
local ENV = { PATH = "/opt/homebrew/bin:/usr/bin:/bin", HOME = HOME }
local d = { state = "idle" }

local function run(args, done)
  local t = hs.task.new(DICTATE, done, args)
  t:setEnvironment(ENV)
  t:start()
end

local function paste(text, app)
  local front = hs.application.frontmostApplication()
  if not (app and front and front:pid() == app:pid()) then
    hs.pasteboard.setContents(text)
    return hs.alert.show("Dictation copied: Cmd+V to paste")
  end
  local saved = hs.pasteboard.readAllData()
  hs.pasteboard.setContents(text)
  hs.eventtap.keyStroke({ "cmd" }, "v", 0)
  hs.timer.doAfter(1.5, function() if saved and next(saved) then hs.pasteboard.writeAllData(saved) end end)
end

escKey = hs.hotkey.new({}, "escape", function()
  if d.state == "recording" then d.cancel = true d.rec:interrupt() end
end)

hs.hotkey.bind({ "cmd", "shift" }, "space", function()
  if d.state == "recording" then return d.rec:interrupt() end
  if d.state ~= "idle" then return end
  hs.fs.mkdir(HOME .. "/.feedback-reader"); hs.fs.mkdir(HOME .. "/.feedback-reader/dictate")
  d.app, d.cancel, d.state = hs.application.frontmostApplication(), false, "recording"
  d.rec = hs.task.new("/opt/homebrew/bin/rec", function()
    escKey:disable()
    if d.cancel then d.state = "idle" return end
    d.state = "working"
    local win = d.app and d.app:focusedWindow()
    run({ "wav", WAV, "--app", d.app and d.app:name() or "", "--title", win and win:title() or "" },
      function(code, out, err)
        d.state = "idle"
        if code ~= 0 then return hs.alert.show("Dictation failed: " .. err:sub(-200)) end
        if out:match("%S") then paste(out, d.app) end
      end)
  end, { "-q", "-c", "1", "-r", "16000", "-b", "16", WAV, "trim", "0", "600" })
  d.rec:setEnvironment(ENV)
  d.rec:start()
  escKey:enable()
  hs.alert.show("Recording")
  run({ "warm" })  -- load the layout model while you talk
end)
```

## Keeping the dictionary lean

Every dictation (hotkey, reader notes, voice notes through `bin/whisper-transcribe`) adds a line to
the usage log: which terms appeared and which corrections fired. `bin/dictation stats` shows each
entry's hit rate against the dictations since it was added, and `stats --prune` lists entries
under 1% after 40 dictations and 30 days. Counting dictations rather than days means a month away
from the keyboard never empties the dictionary. Remove one with `bin/dictation remove "<entry>"`.

# Sidenote

Version: 2026-12-02 v26

## Objective

Sidenote is a live meeting assistant that runs next to your meeting. It reads the captions of the call, keeps a running transcript, and lets you ask Claude about the meeting in a small always-on-top window. You never have to switch to the Claude app or interrupt the conversation.

The goal is to help you stay on top of a meeting while it happens: catch up when you look away, keep track of action items and open questions, follow the agenda, and pull up project context (Jira and Confluence). At the end you have a saved transcript and a quick recap.

Sidenote works on demand. Claude answers when you ask, and quietly keeps lists up to date in the background. It doesn't push suggestions while people are talking.

How it works: Sidenote is a local MCP server for the Claude desktop app, on Windows and Mac. Everything stays on your computer except what is sent to Claude.

## Getting started

- In a Claude chat, type "open Sidenote". The window appears and Claude starts listening right away, without asking for a title or agenda first.
- Claude keeps listening for your questions until the meeting ends or the window is closed.
- "open Sidenote" again brings it back at any time.

## Transcript sources

- Google Meet captions in Chrome or Edge, with speaker names (Windows and Mac). This is the preferred source.
- When a Google Meet call opens (a Meet tab with a meeting code, in front or in the background) while the Sidenote window is open and not recording, Sidenote starts the meeting by itself (v14). Microsoft Teams calls too (v17): Teams showing its Leave button, checked every 10 s with a capped search. Each call starts a meeting once; ending it never restarts it for the same call. A Teams call that is over is forgotten, so the next one starts a meeting again.
- Sidenote turns on Meet captions by itself (confirmed on Mac 2026-11-17 with Meet's 'Captions and translation' button, which macOS shows as a toggle with no value). It presses the CC button and the "Turn on captions" item in its menu, without moving the mouse or pressing keys. It tries at most 3 times per meeting. If you turn captions off on purpose, it leaves them off.
- Zoom meetings in the browser (Zoom's web client), Windows and Mac: Sidenote turns on Zoom's captions (Show Captions, on the bar or under More, once per meeting) and reads the rolling caption line. Speaker names are used when Zoom shows them. The Zoom tab must be in front; a toast says so if it's in a background tab.
- Microsoft Teams meetings, in the Teams app or in the browser, Windows and Mac: Sidenote turns on Teams' live captions (More > Language and speech, once per meeting) and reads them with speaker names. It uses Teams' element ids, so it works in any Teams language. The user's own Teams display name is treated as the user.
- Windows Live Captions as a fallback, for the Zoom app, videos and any other app. It can include your own microphone.
- macOS Live Captions as a fallback on Mac. Sidenote turns it on by itself (it finds the switch on macOS 27 too, in any language, and checks that macOS saved it), hides its window, and switches it off when Sidenote closes. Live Captions must listen to the computer's audio: if it was set to Microphone or paused, Sidenote sets it back to Computer Audio and starts it. It hears the other people; the user's own voice comes from the microphone, transcribed on the Mac with Whisper (through Claude's microphone permission; Sidenote asks macOS for it, and says so in the footer if access is blocked or the mic gives only silence).
- If Meet captions are lost, Sidenote switches to Live Captions automatically. Short gaps (Meet redraws its captions during pauses) don't count as lost.
- On Mac, Meet works in Chrome, Edge, Brave, Arc, Dia, Vivaldi, Opera, Comet and Safari. Only the tab in front can be read: if Meet is in a background tab, Sidenote says so and uses Live Captions meanwhile.

## The Sidenote window

- Always on top, sized to the screen, dark theme in Sidenote orange.
- Header: meeting title and info (click to edit), "End meeting" button and a ⋯ menu.
- Toggle chips to open side panels: Agenda, Context, To ask, Actions and Transcript, each with a count badge.
- Answer card showing Claude's latest answer and the question you asked.
- Hearing line showing the last words captured.
- Text bar to ask Claude anything. It grows to 4 lines; Shift+Enter adds a new line.
- Autosuggestion above the text bar: "✦ What did I miss? (last 3 min)". Clicking it works as if you typed it, and it hides while you type.
- Status footer showing whether Claude is listening, which caption source is active, and how long the meeting has been running.
- ⋯ menu: Meeting info, Hide/Show Live Captions, Open meetings folder, New meeting.

## Notes (v23, v24, v25)
- Note header (v25): date, meeting (or "standalone note") and ✦ Fix with Claude on one line. Delete note is in the top bar, right of the ⋯ menu.
- Labels (v25): under a note's date line, its labels show as chips (click one to remove it) and "＋ Label" adds one: pick a label used on other notes, or "New label…" and type it (Enter adds, Esc cancels). In the Past meetings list, "Labels ▾" next to All · Meetings · Notes is a checkbox dropdown: tick one or more labels to show only notes with any of them (and meetings whose notes have them); "Show all" clears it. Note rows show their first label. list_notes and get_note include labels.
- Note titles in lists (v24): a note taken during a meeting is called by the meeting's title. A standalone note uses the title you typed; without one, Claude names it from its content (NOTE TITLES task, set_note_titles, after 20 s without typing); until then it is "Untitled note 1", "Untitled note 2"... (oldest first). A title you type always wins over Claude's.

- On the meeting screen, two views sit above the conversation: Ask Claude and Notes. Click one, or press Ctrl+Tab to switch (the focus goes to the text box of that view). Notes shows a dot when this meeting has notes.
- Notes are saved as you type (0.7 s after you stop, and when you switch views, tabs or close the window). A note taken during a meeting belongs to that meeting. Ctrl+T adds the time ([16:42]).
- Notes can also be written on their own: the orange ＋ New note button at the top of the Past meetings list. A past meeting without notes has "＋ Add a note".
- Fix with Claude (v24): first spelling, grammar, punctuation and names (meeting participants and the vocabulary help), then wording: unclear sentences read clearly and bullet points or fragments become complete phrases (still one bullet each). Nothing is added, dropped or reordered. While it works, the note is read-only (with a cancel link). Then both versions show side by side (one above the other in a narrow window): your words that changed are struck in red, Claude's in green. Claude's side can still be edited. "Apply Claude's version" or "Keep mine"; after applying, "Undo correction" brings your version back.
- Claude sees the notes: questions during a recording include the notes so far, the recap uses them (get_full_transcript), and get_meeting, list_notes and get_note read them from any chat.
- Files (v25): one Documents/Sidenote/Notes/<title> - <date>.note.json per note, named after the note's title (the meeting's title for a meeting note, "Untitled note" until it has one), with (2), (3)... when names clash. The file is renamed when the title or the meeting's title changes; older <id>.note.json files are renamed the first time notes are read. Contents: id, title, text, labels, created, updated, meeting_id, meeting_title, Claude's pending correction, the text before the last correction. A meeting with notes is saved even if nothing was captured.

## Deleting

- A meeting or a note shown in Past meetings: the red Delete (Delete note) button in the top bar, right of the ⋯ menu (v25). A choice appears at the top: Delete recording, Delete note(s), Delete both (when both exist), Cancel.
- Deleted files are moved to Documents/Sidenote/Deleted, never erased. A recording deleted alone keeps its notes, shown as notes of a deleted meeting. The meeting being recorded can't lose its recording until it ends.

## Upcoming meetings (v23)

- The ＋ tab lists the next 5 days' meetings under Start meeting (v24; up to 6, so at least the first 3 always show): time, title, "in 5 min", people. A meeting with a call link has a Join button (orange from 10 minutes before): it opens the call (Google Meet, Teams or Zoom link) in the browser and starts recording with the event's title and participants.
- A Meet call that opens by itself (from Calendar, say) is matched to its event by the Meet code, so the meeting gets the event's title and people too.
- Sidenote can't read the calendar itself: Claude does, with the calendar tool of the chat that opened Sidenote (Google Calendar, Outlook). When Sidenote isn't recording, wait_for_question returns a CALENDAR task at the start and every 30 minutes; Claude passes the events to set_upcoming_meetings. ↻ asks again. Without a calendar tool, the list says "Connect Google Calendar to see your upcoming meetings." and Sidenote asks again in the next chat that opens it. The last list is kept in Documents/Sidenote/.upcoming.json.

## Asking Claude

- Type a question; Claude answers in the window using the meeting info and the last 5 minutes of transcript.
- "What did I miss?" gives a summary of the last 3 minutes in at most 3 short lines: what was discussed, decisions, and anything asked of you.
- Typing "stop" ends live mode.

## Shortcuts in the text bar (saved without asking Claude)

- todo: or action: adds an action item
- ask: or q: adds a question to the To ask list
- agenda: adds agenda items
- participants: adds participants
- title:, role: (or my role:), goal: sets meeting info

## Automatic background work

- Scans: when a cue phrase is said (for example "need to", "next steps", "deadline", "let's discuss", or a ticket number), or after a lot of talk, Claude checks the new lines. It saves action items, questions you should ask, new agenda topics, and agenda items that are now covered.
- Automatic title and agenda: if the meeting still has no title or agenda after about 3 minutes (and 30 lines), Claude fills in a short title and 1-2 agenda topics. It tries once more at 10 minutes and never changes what you set yourself.

## Jira and Confluence context

- When Sidenote opens, Claude checks whether it has Jira or Confluence tools in the chat.
- If it does, it searches for the meeting topic and adds up to 6 useful items to the Context list, such as the project home, specs, the sprint or epic, and previous meeting notes.
- During the meeting, when a new feature, epic, ticket number or document comes up, it adds 1-2 items for that topic. Spoken requests like "pull up X" count too.
- The list holds at most 12 items. Searches are per topic and never repeated, to save Atlassian credits.
- Read only: Claude never creates or edits anything in Jira or Confluence unless you ask and confirm.

## Ending a meeting and recap

- "End meeting" or closing the window ends the meeting.
- Claude writes a quick recap and saves it into the meeting file: a 2-3 sentence summary, decisions, action items with owners, open questions and the context items used.
- After "End meeting", Sidenote stays ready for 15 minutes in case you start a new meeting from the window, then goes idle.
- New meeting (⋯ menu) saves the current meeting and starts a clean one.

## Transcript quality

- Google Meet and Teams: each caption block on screen is one turn. Meet keeps rewriting the last seconds of a block, moves sentence breaks and shows only the end of a long block; Sidenote merges every new view into the turn's full text and saves a sentence only once it has stopped changing (1.5 s), so each sentence is saved once, in its final wording, in order, under the block's speaker name. Unfinished last words are saved when someone else has started talking (added to that speaker's last line) or when the block leaves the screen.
- Old caption text drawn again (Meet redraws old blocks now and then): a new block of 4+ words that matches, or sits inside, an earlier turn of the same speaker is skipped. Shorter lines ("Yeah.") are always kept. Live Captions and Zoom: a 6+ word line 85% the same as one from the same speaker at least 30 s earlier is skipped. When in doubt, a line is kept.
- Vocabulary: Documents/Sidenote/vocabulary.txt (⋯ menu > Names and terms, or ask Claude to add one). 'heard => Right' corrects new caption lines (whole words, any capitals); a word alone only tells Claude the right spelling. Saved meetings are not changed.
- Cleaned transcript, on request ("clean the transcript", or "Clean up with Claude" under Transcript in Past meetings): Claude removes repeats and partial lines, fixes punctuation and names, and marks possible echoes. It is saved next to the raw transcript (meeting.json transcript_clean, and a CLEANED TRANSCRIPT section in the .txt); the raw transcript is never changed.
- Speaker names come from Meet and Teams (each person's own audio). Live Captions has no names (on Mac, the user's mic is labelled with their name and Live Captions is everyone else). If the user's mic picks up the other person through the speakers, Meet may caption it under the user's name; this can't be detected for sure, so such lines are kept and marked in the cleaned transcript.
- Raw captions (⋯ menu > Save raw captions, for testing): every change the captions show is saved in Documents/Sidenote/raw captions/<meeting id>.jsonl, to turn a real meeting into a test case.

## Saved files

- Each meeting is saved automatically in Documents/Sidenote as a readable text file and, next to it, a <same name>.meeting.json (schema_version 1): meeting info, summary, by person, decisions, open questions, action items (id, owner, real due date, status, where they came from, who closed them and why), questions to ask, context and the transcript with timestamps. One self-contained file per meeting; a small cache (.sidenote_index.json) keeps Past meetings fast and is rebuilt automatically.
- Meetings saved before v10 are imported once (best effort, marked imported); their .txt files are never changed. Installing or updating Sidenote never writes to or deletes anything in Documents/Sidenote.

## Window: two tabs

- Two icon tabs are always at the top: + (New meeting) and a clock (Past meetings). "open Sidenote" opens on +, where the user clicks Start meeting; captions are read only while recording, and recording goes on while the user looks at past meetings (+ shows a dot).
- Past meetings and notes (v23): All · Meetings · Notes above the list. All shows meetings (◉, v25) and standalone notes (✎); a meeting with notes says "✎ notes". Notes lists every note, each saying which meeting it came from. A note opens in the center with its title, its meeting (click to open it) and the editor; the meeting view shows its notes under "Your notes". The ask box asks about the selected note too.
- Past meetings: a list by day on the left (All meetings on top) and the selected meeting in the center: summary, action items with checkboxes, decisions, open questions, transcript folded. "All meetings" shows every open action item and recent decisions. A rounded ask box asks Claude about the selected meeting or all meetings. The window widens for the list and narrows back on +.
- Browsing and ticking work without Claude; when Claude isn't connected the window says so plainly with a one-click copy of "open Sidenote".
- Claude answers past-meeting questions with list_meetings, find_items, get_meeting and search_transcripts, always naming the source meeting and date. It closes action items only on the user's explicit request (stored as closed by Claude, with the request as evidence, undoable).
- When nothing is recording, Claude listens in longer intervals and stops (IDLE) after 15 quiet minutes.
- Dark look with a serif title, rounded pills (time, people, captions source) and a rounded ask box with a round send button.

## Tools Claude can use (MCP)

open_sidenote, close_sidenote, wait_for_question, show_suggestion, update_meeting_info, add_agenda_items, add_participants, add_action_item, add_questions_to_ask, mark_done, set_context_sources, add_context_item, save_recap, get_recent_transcript, get_full_transcript, get_meeting_context, start_new_meeting, get_status (shows the source, line count, auto-captions activity and version), list_meetings, get_meeting, find_items, search_transcripts, update_item, save_clean_transcript, add_vocabulary, list_notes, get_note, save_note_correction, set_upcoming_meetings, debug_meet_tree, debug_call_window, debug_live_captions_tree.

## Technical notes

- A single Python file, sidenote.py, runs as a local MCP server started by the Claude desktop app.
- Windows requirements: pip install mcp uiautomation. Mac requirements: pip install mcp pyobjc-framework-ApplicationServices pyobjc-framework-Cocoa.
- On Mac, Sidenote needs its own Accessibility permission: since Claude's November 2026 update, extensions run as processes of their own (through Claude's 'disclaimer' helper), so Claude's permission no longer covers them. macOS checks the program Claude's 'disclaimer' helper started: uv when the extension runs with 'uv run' (python3.13 only when Python is started directly). Sidenote finds that program by walking up its parent processes, names it in an orange clickable line (Home screen and footer) that opens the settings page, and asks macOS once.
- The ⋯ menu is a native menu on Mac (v14): the custom panel with a mouse grab could open behind the window and freeze it.
- Mac text is 50% larger in v15: Tk on macOS draws a 9 pt font as 9 px and ignores 'tk scaling' for fonts, so every font size goes through fs(). The window and spacing stay as in v13 (scaling 1.45); v14's wider window is undone.
- Open lists always show at least 5 lines (measured from the drawn lines, not estimated); a window too short for that grows taller, up to the screen.
- If macOS only applies the Accessibility switch to a new process, the footer says to quit and reopen Claude.
- A minimized or hidden window comes back when the user types "open Sidenote" again, or (Mac) clicks Sidenote's Dock icon (v17).
- Teams on Mac (v17): the reader logs its status, and once per window the Teams element ids it saw (ids only), so a failed Teams test can be read from Claude's log.
- Closing Sidenote switches macOS Live Captions off reliably (v16): Sidenote waits up to 15 s when System Settings has to start, checks the saved switch afterwards and retries once; Claude ending Sidenote with SIGTERM also runs this.
- v20: Sidenote looks up System Settings and the other apps it reads by bundle id each time (NSRunningApplication). NSWorkspace's list of running apps only updates while the main run loop runs, so after the window had closed Sidenote never saw the System Settings it had just opened, and Live Captions stayed on.
- v21: the log says why a mic phrase gave no words (its length and level, and what Whisper dropped: no-speech probability and confidence), the 30 s mic line adds the room noise, the speech threshold and how many short sounds were skipped, and the start line names the input device's sample rate.
- Mac mic (v15): the hearing line shows your words while you talk (a quick Whisper pass every 1.5 s of speech); a phrase is saved after a pause or at 8 s (was 12 s, which with call audio from the speakers meant a 12 s delay).
- Only one copy of Sidenote owns the window. Other chats talk to it locally (127.0.0.1).

## Still open

- Own-microphone transcription on Mac is back (v9), not yet confirmed on a real Mac. If macOS still gives only silence with permission granted, the fallback is a separate helper app with its own mic permission.
- Old Sidenote processes on Mac can survive quitting Claude and need sudo pkill. Sidenote should exit when Claude disconnects.
- Live Captions on macOS 27: confirmed on a real Mac (2026-11-17): Sidenote finds the switch (identifier on the row) and turns it on. Earlier it failed because Sidenote had no Accessibility permission, see below.
- macOS Live Captions' controls seen on a real Mac: a source pop-up ('Computer Audio' / 'Microphone') and a 'Live Captions running' button. Sidenote keeps it on Computer Audio.
- The Mac + Windows merged version hasn't been tested in a real meeting yet.

# Blocksmith

A Notion-style block editor that runs entirely in the browser. Write rich-text
notes with slash commands, a selection toolbar, callouts, collapsible toggles
and syntax-highlighted code blocks, then organise them with folders, tags, pins
and stars.

There is no backend: everything is saved in your browser's local storage. The
app itself is titled **NoteCraft**.

## Features

**Writing**

- **Slash commands**: type `/` for headings, lists, tasks, quotes, code blocks,
  images, tables, dividers and callouts
- **Bubble toolbar** when you select text, plus a full toolbar above the note
- **Callouts and collapsible toggle blocks**
- **Code blocks** with a language picker and highlighting for Bash, CSS, HTML,
  JavaScript, JSON, Python, SQL, TypeScript, XML and YAML
- **Drag handle** for reordering blocks
- **Emoji and colour pickers**, note icons and cover images
- **Spell check toggle** and a live word and character count
- **Export to Markdown**

**Organising**

- Folders with custom colours, tags, search, pinned and starred notes
- Templates: meeting notes, daily journal, project brief, to-do list, brainstorm
- Trash with restore for both notes and folders
- Locked notes that ask for a passcode before opening

## Run it

```bash
npm install
npm run dev
```

Open http://localhost:8080.

The first screen is a jigsaw puzzle rather than a login form. Find the loose
piece, drag it into its slot, then click it to go in.

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build for production into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run check` | Type-check, lint and build |

## Good to know

- Notes live only in the browser you wrote them in. Clearing site data deletes
  them, and they do not sync between devices.
- The puzzle and the note passcode keep casual eyes out, but they are not
  security. Notes are not encrypted, so don't store secrets here.
- One passcode covers every locked note. It starts as a built-in default, so
  change it before you rely on it.

## Built with

React, TypeScript, Vite, Tiptap, lowlight, Tailwind CSS and shadcn/ui.

## Where things are

```
src/
  pages/
    Index.tsx              the main workspace
    Login.tsx              the jigsaw entry screen
  components/
    HomeView.tsx           folders and notes overview
    AppSidebar.tsx         navigation, search, folders and tags
    NoteEditor.tsx         the editor and its toolbar
    TemplateDialog.tsx     note templates
    PasscodeDialog.tsx     passcode settings
    TrashView.tsx          deleted notes and folders
    editor/                slash menu, bubble toolbar, custom blocks, pickers
    ui/                    shadcn/ui components
  hooks/useNotes.ts        note and folder state, saved to local storage
  types/note.ts            the note and folder shapes
```

Originally scaffolded from a Lovable template.

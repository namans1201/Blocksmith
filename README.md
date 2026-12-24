# Blocksmith

A Notion-style block editor in the browser. Rich-text notes with slash commands,
a selection bubble toolbar, callouts, collapsible toggles, syntax-highlighted
code blocks with per-block language selection, emoji picking, colour styling,
keyboard shortcuts, note templates, passcode-protected notes and a trash view.

Originally scaffolded from a Lovable template, then developed well past it: 276
commits on the main line.

## Features

- **Slash command menu** for inserting blocks, `editor/SlashCommandMenu.tsx`
- **Bubble toolbar** on text selection, `editor/BubbleToolbar.tsx`
- **Custom block types**: callouts (`CalloutExtension.ts`) and collapsible
  toggles (`ToggleExtension.ts`)
- **Code blocks** with a language selector, `editor/CodeBlockWithLanguage.tsx`
- **Spelling and grammar toggle**, the most recent feature on the main line
- **Emoji picker** and **colour picker**
- **Keyboard shortcuts**, `editor/KeyboardShortcuts.tsx`
- **Templates** via `TemplateDialog.tsx`
- **Passcode protection** via `PasscodeDialog.tsx`
- **Trash** with restore, `TrashView.tsx`

## Stack

- Vite, React, TypeScript
- Tailwind CSS with shadcn/ui, with the primitives in use under `src/components/ui/`
- 71 runtime dependencies

## Structure

```
src/
  App.tsx
  components/
    HomeView.tsx          note list and landing view
    NoteEditor.tsx         the editor shell
    AppSidebar.tsx         navigation
    TrashView.tsx          deleted notes
    TemplateDialog.tsx     note templates
    PasscodeDialog.tsx     per-note passcode gate
    editor/
      SlashCommandMenu.tsx
      BubbleToolbar.tsx
      CalloutExtension.ts
      ToggleExtension.ts
      CodeBlockWithLanguage.tsx
      CodeBlockView.tsx
      EmojiPicker.tsx
      ColorPicker.tsx
      KeyboardShortcuts.tsx
    ui/                    shadcn primitives
```

## Run

```bash
npm install
npm run dev
```

```bash
npm run build     # production build
```

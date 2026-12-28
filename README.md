<a href="https://github.com/MehrzadArianMehr/Unlimited.Claude-AI.Chat/releases/latest"><img src="docs/readme/hero.png" width="100%" alt="Unlimited Claude. Chat. See. Create."></a>

<p align="center">
  <a href="https://github.com/MehrzadArianMehr/Unlimited.Claude-AI.Chat/releases/latest">Download ›</a>&nbsp;&nbsp;&nbsp;&nbsp;<a href="#quick-start">How to start ›</a>
  <br>
  <sub>Windows · macOS · Linux · Runs on your own computer</sub>
</p>

<p align="center">
  <img src="docs/readme/stat-1.png" width="49%" alt="">
  <img src="docs/readme/stat-2.png" width="49%" alt="">
</p>

<br>

A self-hosted AI chat app with a clean, Apple-style interface. Chat with many AI models, show them pictures, and create images and videos, all from one window on your own computer. Sign in with Puter and the AI is free to use.

## What it does

- **Chats.** Conversations with formatted answers, titles written for you, and any message can be edited or answered again.
- **Sees.** Attach a picture and the AI describes it. Files up to 50 MB can be uploaded, and large ones are compressed.
- **Creates.** Type `/image` or `/video` and a prompt, and the result appears in the chat.
- **Remembers.** Chats are grouped by date, and you can search, pin, rename, delete and export them as Markdown.
- **Many models.** A picker groups the available models by company.
- **Feels native.** Dark and light mode, translucent panels, spring animations and support for reduced motion, reduced transparency and high contrast. `⌘K` starts a chat and `⌘/` jumps to search.

## Screenshots

<p align="center">
<img width="2206" height="1252" alt="Screenshot 2026-09-27 at 03 56 06" src="https://github.com/user-attachments/assets/6c4584df-e01f-4aad-bbf3-6a929bce3b12" />
<img width="2206" height="1252" alt="Screenshot 2026-09-27 at 03 56 18" src="https://github.com/user-attachments/assets/f4aab214-c997-4026-9ac5-4e119af5ee1a" />
<img width="2206" height="1252" alt="Screenshot 2026-09-27 at 03 56 27" src="https://github.com/user-attachments/assets/32e52c41-96c6-46b4-b529-4fcaf3080294" />
<img width="2206" height="1252" alt="Screenshot 2026-09-27 at 03 56 52" src="https://github.com/user-attachments/assets/dfb7e8e3-0375-46bf-86e7-28c1514c7a61" />
</p>

## Quick start

Under **Assets** in the [latest release](https://github.com/MehrzadArianMehr/Unlimited.Claude-AI.Chat/releases/latest), download the ZIP whose name starts with `Unlimited-Claude`. It holds the app and the three launchers. **Code › Download ZIP** doesn't include them.

Unzip it and install [Bun](https://bun.sh).

> [!IMPORTANT]
> Upgrading? Back up your app folder first. Both methods run `db:push`, which can delete saved chats when the database layout changes.

**Option A: launcher (easiest)**

1. Run the launcher for your OS:
   - Windows: `start-windows.bat`
   - macOS: `start-mac.command` *(the first time, right-click it and choose Open)*
   - Linux: `./start-linux.sh` *(if it won't double-click, run `chmod +x start-linux.sh && ./start-linux.sh`)*
2. It installs dependencies, sets up the database, starts the server, and opens `http://localhost:3000`.

**Option B: by hand**

Open a terminal in the folder containing the launchers and run:

```bash
cd app
bun install        # install dependencies
bun run db:push    # create the SQLite database
bun run dev        # start the dev server on http://localhost:3000
```

## Skills

| Skill | Command | What it does |
|---|---|---|
| Nano Banana Prompting | `/image <prompt>` | Creates an image |
| Seedance 2.5 Prompts | `/video <prompt>` | Creates a video |
| Seedance 2.5 OpenAPI | `/video <prompt>` | Creates a video through the API |

All three are on by default. Turn them on or off in the **Skills** panel.

## Tech stack

| Layer | Choice |
|---|---|
| Framework | Next.js 16 with the App Router, TypeScript 5 |
| Interface | Tailwind CSS 4, shadcn/ui, Framer Motion |
| Database | Prisma with SQLite |
| State | Zustand and TanStack Query |
| AI | z-ai-web-dev-sdk for chat, vision, images and video |
| Sign-in | Puter.js |

## Project structure

The release ZIP holds the launchers and the Next.js app in `app/`.

<details>
<summary>Show every file</summary>

```
unlimited-claude/
├── SIGN.txt                         # Signature: Mehrzad ArianMehr©
├── README.md                        # Full setup + feature docs
├── LICENSE                         # MIT License
├── start-windows.bat               # Windows one-click launcher (4-step)
├── start-mac.command               # macOS one-click launcher (4-step)
├── start-linux.sh                  # Linux one-click launcher (4-step)
│
└── app/                            # ── The Next.js project ──
    ├── package.json                # MIT, postinstall: prisma generate
    ├── bun.lock                    # Lockfile (reproducible installs)
    ├── .env                        # DATABASE_URL=file:./db/custom.db
    ├── .gitignore
    ├── next.config.ts              # transpilePackages: [@prisma/client, .prisma/client, sharp]
    ├── tsconfig.json
    ├── next-env.d.ts
    ├── tailwind.config.ts
    ├── postcss.config.mjs
    ├── components.json             # shadcn/ui config (New York style)
    ├── eslint.config.mjs
    ├── Caddyfile                   # Gateway config
    │
    ├── prisma/
    │   └── schema.prisma           # Profile, Chat, Message models
    │
    ├── public/
    │   ├── logo.svg                # App logo
    │   ├── robots.txt
    │   └── uploads/               # Generated/uploaded files (runtime)
    │
    ├── scripts/
    │   └── postbuild.mjs          # Cross-platform static-asset copy
    │
    └── src/
        ├── app/
        │   ├── page.tsx            # Single route — UC app shell + chat
        │   ├── layout.tsx          # Dark theme + puter.js + Toaster
        │   ├── globals.css         # Leonardo dark/light palette + glass + iridescent + motion
        │   └── api/
        │       ├── route.ts        # Health check
        │       ├── profile/
        │       │   └── route.ts    # GET/PATCH — user profile (name, avatar)
        │       ├── chats/
        │       │   ├── route.ts    # GET list / POST create
        │       │   └── [id]/
        │       │       ├── route.ts               # GET/PATCH/DELETE — one chat
        │       │       ├── messages/route.ts      # POST — send message + AI reply
        │       │       ├── export/route.ts        # GET — export chat as Markdown
        │       │       └── regenerate/route.ts    # POST — regenerate last AI reply
        │       ├── messages/
        │       │   └── [id]/route.ts              # PATCH — edit user message + resend
        │       ├── upload/
        │       │   └── route.ts    # POST — file upload (50MB, auto-compress >5MB)
        │       ├── skills/
        │       │   └── invoke/route.ts            # POST — /image /video skills
        │       └── download/
        │           └── zip/route.ts               # GET — download project zip
        │
        ├── components/
        │   ├── chat/
        │   │   ├── sidebar.tsx              # Right sidebar: brand, New chat, search, chat list, Puter login
        │   │   ├── chat-area.tsx            # Main chat: header, messages, empty state, scroll-to-bottom
        │   │   ├── chat-input.tsx           # Bottom composer: attach, model selector, autocomplete, send
        │   │   ├── message-bubble.tsx       # Message rendering: avatars, images, videos, copy, edit, regenerate
        │   │   ├── model-picker.tsx        # Big grouped model picker (empty state) — by company
        │   │   ├── help-popup.tsx          # First-load help popup (token-saving tips)
        │   │   ├── skills-panel.tsx        # ✨ Skills panel (toggle /image /video)
        │   │   ├── puter-account-card.tsx  # Puter login/account section (bottom of sidebar)
        │   │   └── markdown.tsx            # ReactMarkdown renderer with .uc-prose styling
        │   ├── puter-connect-prompt.tsx    # "Connect to AI" modal (when not signed into Puter)
        │   ├── theme-provider.tsx          # next-themes wrapper (dark/light)
        │   └── ui/                         # shadcn/ui primitives (40+ components)
        │       ├── button.tsx
        │       ├── input.tsx
        │       ├── textarea.tsx
        │       ├── dialog.tsx
        │       ├── sheet.tsx
        │       ├── dropdown-menu.tsx
        │       ├── alert-dialog.tsx
        │       ├── switch.tsx
        │       ├── badge.tsx
        │       ├── tooltip.tsx
        │       ├── scroll-area.tsx
        │       ├── ... (accordion, avatar, calendar, chart, checkbox, collapsible,
        │       │     command, context-menu, form, hover-card, label, menubar,
        │       │     navigation-menu, pagination, popover, progress, radio-group,
        │       │     select, separator, sidebar, skeleton, slider, sonner, table,
        │       │     tabs, toast, toaster, toggle, toggle-group)
        │
        ├── hooks/
        │   ├── use-puter-auth.ts   # Puter auth state tracker (polls window.puter)
        │   ├── use-mobile.ts        # Mobile detection (shadcn)
        │   └── use-toast.ts        # Toast hook (shadcn)
        │
        └── lib/
            ├── chat-store.ts       # Zustand store — chats, messages, profile, models, Puter AI
            ├── puter.ts           # Puter SDK types + getPuterReply() + listModels() + isPuterReady()
            ├── llm.ts             # z-ai SDK — getChatReply() (LLM + VLM vision) + generateChatTitle()
            ├── db.ts              # Prisma client singleton
            ├── chat-sections.ts   # Date-based chat grouping (Pinned/Today/Yesterday/...)
            ├── skills-registry.ts # 3 AI skills definitions (Nano Banana, Seedance, OpenAPI)
            ├── motion-presets.ts # Framer Motion spring presets (easeOutExpo, stagger, etc.)
            └── utils.ts          # cn() class merger (clsx + tailwind-merge)
```

</details>

## Good to know

- Your chats are saved on your computer, in one SQLite database at `db/custom.db`.
- Images and videos are made through the `z-ai` command line tool, which is more reliable than the SDK inside Next.js. An image takes about 10 to 40 seconds. A video takes longer.
- Signing in with Puter opens a window at puter.com. Your Puter name then appears in your profile.

## License

© 2026 Mehrzad ArianMehr. Released under the [MIT License](LICENSE).

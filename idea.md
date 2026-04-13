# CutBack — Complete Idea Document

> Git for Video Editors. Version control that actually makes sense for creative professionals.

---

## Table of Contents

1. [The Idea](#1-the-idea)
2. [The Problem](#2-the-problem)
3. [The Core Insight](#3-the-core-insight)
4. [How It Works](#4-how-it-works)
5. [Storage Architecture](#5-storage-architecture)
6. [The Diff Engine](#6-the-diff-engine)
7. [Feature Set](#7-feature-set)
8. [UX Philosophy](#8-ux-philosophy)
9. [Tech Stack](#9-tech-stack)
10. [Build Strategy](#10-build-strategy)
11. [Market & Demand](#11-market--demand)
12. [Competitors](#12-competitors)
13. [Advantages & Disadvantages](#13-advantages--disadvantages)
14. [Pricing Model](#14-pricing-model)
15. [Phased Roadmap](#15-phased-roadmap)
16. [Risks](#16-risks)
17. [Validation Plan](#17-validation-plan)

---

## 1. The Idea

CutBack is a version control SaaS for video editors — inspired by Git, but designed so that you never touch a terminal.

Video editors today save project files named things like:

```
Commercial_v1.prproj
Commercial_v2_feedback.prproj
Commercial_v2_FINAL.prproj
Commercial_v2_FINAL_FINAL_02.prproj
Commercial_v2_REAL_FINAL_USE_THIS_ONE.prproj
... and 42 more
```

This is what version control looked like for developers before Git. CutBack is Git for video — but with a GUI built for creative professionals, not engineers.

**One line pitch:** Stop saving `final_FINAL_v3_reallyfinal.prproj` — CutBack gives your edit a full version history, branching, and team collaboration without a single terminal command.

---

## 2. The Problem

### 2.1 File Chaos
There is no standard way to track what changed between edit versions. Editors manually create copies of project files at different points. Over time a single project accumulates dozens or hundreds of near-identical files with no system for understanding what changed, who changed it, or how to get back to a previous state.

### 2.2 Wasted Storage
Every manual copy potentially duplicates large amounts of project-associated data. A team of 4 editors on a single campaign can generate hundreds of GB of redundant storage with zero version history benefit.

### 2.3 Collaboration is Broken
- 60%+ of post-production is now remote or hybrid
- Teams email project files back and forth
- Two editors working on the same project simultaneously will overwrite each other's work
- No locking system, no conflict detection, no audit trail
- Directors and clients review via screen share or emailed exports — there is no structured approval workflow

### 2.4 No Undo Across Sessions
Native undo in every NLE (Premiere, Resolve, Final Cut) is lost the moment you close the project. If you realise a week later that you cut the wrong take, there is no way back unless you manually saved a copy.

---

## 3. The Core Insight

> **Raw footage is immutable. Editors never modify it. They only modify the instructions for how to arrange it.**

When you edit a video, you are not cutting the actual video file. Think of it like LEGO:

- **Footage files** = LEGO bricks. You never break or modify them.
- **Project file** = the instruction sheet. It says "use brick A from second 5 to second 12, then brick B from second 0 to second 8."

That instruction sheet (the `.prproj`, `.fcpxml`, or `.drp` project file) is just a text file in XML/JSON format. It is typically **5–10 KB** even for a 2-hour film project.

**This is what we version. Not the footage. The instructions.**

The result:
- 1,000 versions of an edit ≈ ~5 MB of total version history
- 100 GB of raw footage is stored exactly once, forever
- No re-uploading, no duplicating, no wasted storage

---

## 4. How It Works

### What a Project File Actually Looks Like

```xml
<timeline>
  <clip>
    <file>interview_raw.mp4</file>
    <start>00:00:05</start>
    <end>00:00:12</end>
  </clip>
  <clip>
    <file>broll_sunset.mp4</file>
    <start>00:00:00</start>
    <end>00:00:08</end>
  </clip>
</timeline>
```

When the editor trims 3 seconds off clip 1, only one line changes:

```xml
<end>00:00:09</end>   ← was 00:00:12
```

That single-line change is the entire "version." The 50 GB video files are untouched.

### What Gets Stored in the Cloud

| Item | Size | Versioned? |
|---|---|---|
| Raw footage (interview_raw.mp4 etc.) | 50–500 GB | ❌ Stored once, never touched again |
| Project file (timeline.prproj) | 5–15 KB | ✅ Every save = new version (nearly free) |
| Rendered exports (.mp4) | 1–10 GB | ❌ Throwaway artifact, regenerated when needed |

### The Mental Model

> You are not diffing video pixels. You are diffing the **instructions** of how to assemble those pixels.
>
> Like storing 10 different printed books vs. storing one book + 10 sticky notes saying what changed.
> The sticky notes are your XML versions. The book is your footage. One copy of the book. Always.

---

## 5. Storage Architecture

### Layer 1 — Asset Store (Footage, stored once)

Every raw footage file is hashed (SHA-256) and stored by that hash as its filename. This is **content-addressable storage (CAS)** — the same model Git uses for blobs.

```
footage/
  a3f8c2d1...  → interview_raw.mp4   (50 GB, stored ONCE)
  b7e91f44...  → broll_sunset.mp4    (8 GB, stored ONCE)
  cc02ab77...  → music_track.wav     (200 MB, stored ONCE)
```

- Two editors uploading the same footage → stored once, referenced twice
- Footage never changes → no re-upload ever needed
- **Storage provider: Cloudflare R2** — chosen specifically for $0 egress fees. AWS S3 charges ~$0.09/GB for downloads. A studio pulling 1 TB of footage = $90 in egress on S3. On R2 = $0. For video workflows, this is the difference between viable and unviable margins.

### Layer 2 — Version Store (Project files, versioned)

```
versions/
  project_abc/
    v1.xml   →  3 KB
    v2.xml   →  3 KB   (trimmed clip)
    v3.xml   →  4 KB   (added transition)
    v4.xml   →  3 KB   (color grade metadata)
```

- Only the project file is versioned
- Every version is a full snapshot (not a delta) — simple, fast, and cheap at this size
- 1,000 versions ≈ 5 MB. 10,000 versions ≈ 50 MB. Costs pennies.
- Branching is just a pointer to a version node — no data duplication

### Layer 3 — Render Cache (Exports, ephemeral)

```
renders/
  preview_v3_1080p.mp4   → deleted and regenerated freely
  export_final_4k.mp4    → output artifact, not a version
```

- Renders are never versioned — they are build artifacts
- Can be regenerated from Layer 1 + Layer 2 at any time
- Not stored long-term by default

### Advanced: Chunk-Level Deduplication

Beyond file-level dedup, chunk-level dedup (like Restic/Borg Backup) splits files into 4 MB chunks and deduplicates at that level. This means:
- Editor trims 10 seconds off a clip → only changed chunks re-stored
- Proxy files often share chunks with originals
- Camera duplicates across drives → deduplicated across the whole team

### Local-First Architecture

Editors cannot work off the cloud in real-time. A sync daemon runs in the background on the editor's machine:

```
Editor's local machine:
  /projects/nike_ad/
    footage/          ← full local cache (pre-fetched hot files)
    timeline.prproj   ← always local

Background daemon:
  - Watches for project file saves → auto-commits to cloud
  - Pre-fetches footage chunks likely needed next
  - Uploads new footage while editor works
  - Pulls teammate changes when editor is idle
```

The editor never thinks about sync. It just works.

### Real Storage Cost Math

| Scenario | Storage | Monthly Cost |
|---|---|---|
| 100 GB project on Cloudflare R2 | 100 GB footage | ~$1.50/mo |
| 500 versions of that project | ~2.5 MB | ~$0.00/mo |
| Team of 10, same footage | Still 100 GB (deduped) | ~$1.50/mo |
| 1,000 projects, shared assets | Depends on dedup rate | 60–80% savings typical |

---

## 6. The Diff Engine

The diff engine is CutBack's core technical innovation. It parses NLE project files and compares two versions at the XML level, outputting structured, human-readable change records.

### Output Format

```typescript
type DiffResult = {
  type: 'clip_trimmed' | 'clip_added' | 'clip_removed' | 'clip_moved'
      | 'audio_changed' | 'transition_added' | 'transition_removed'
      | 'color_grade_changed'
  description: string   // "interview_raw.mp4 trimmed by 3s at the end"
  timecode?: string     // "00:00:32"
  clipName?: string     // "interview_raw.mp4"
}
```

### Example Output

```
Version 2  →  Version 3
──────────────────────────────────────────
✂️  interview_raw.mp4 trimmed by 3s at the end
🎵  Background music volume reduced from 80% → 60%
✨  Color grade applied to clip 2
➕  New clip broll_sunset.mp4 added at 00:45
```

### NLE Format Support Plan

| Format | NLE | Structure | Documented? | Priority |
|---|---|---|---|---|
| `.fcpxml` | Final Cut Pro | XML | Yes (Apple) | Phase 1 — easiest |
| `.prproj` | Premiere Pro | XML (zip) | Partially | Phase 2 |
| `.drp` | DaVinci Resolve | Binary + JSON | No | Phase 3 |

Start with `.fcpxml` — Apple publicly documents it. Premiere and Resolve come later.

### The Merge Problem (Hardest Part)

For code, Git can auto-merge ~80% of conflicts because logic is linear. For video timelines, almost every conflict requires human judgment.

**Solution:** A **visual conflict resolver** — show two timelines side by side, let the lead editor pick what to keep. No auto-merge promises. Position this as intentional: "creative decisions need a human."

---

## 7. Feature Set

### Core Version Control
- **Save Checkpoint** — manual commit with an optional note (e.g., "Client feedback applied")
- **Auto-checkpoint** — detects saves in the NLE and prompts to checkpoint
- **Full version history** — scrollable log of all checkpoints with timestamps, author, and human-readable changelog
- **One-click restore** — load any previous version instantly

### Branching
- **Named cuts** — create a branch called "instagram-cut", "directors-cut", "client-v2"
- **Branch from any point** — diverge from any checkpoint in history, not just the latest
- **Switch branches instantly** — loads the project file for that branch
- **Visual branch graph** — see all branches and their relationship to the main timeline

### Diff View
- **Human-readable changelogs** — "Clip trimmed by 3s", not raw XML
- **Timecode-anchored changes** — every change shows where on the timeline it happened
- **Version comparison** — compare any two versions, not just adjacent ones

### Team Collaboration
- **Multi-user workspaces** — invite editors with roles (editor, director, client/reviewer)
- **Presence indicators** — see who has what project open right now
- **Sequence locking** — lock a sequence you're working on to prevent conflicts
- **Change attribution** — every version tagged with who made it

### Client Review Portal
- **Shareable link** — send clients a read-only link, no login required
- **Timecode-pinned comments** — clients leave feedback at specific moments ("change music at 00:32")
- **Approval workflow** — clients can approve/reject a version
- **Version comparison for clients** — show client what changed since the last version they saw

### Storage Management
- **Content-addressable deduplication** — footage stored once across all projects
- **Storage dashboard** — see actual storage used vs. what would be used without dedup
- **Tiered archiving** — auto-move inactive projects to cold storage

---

## 8. UX Philosophy

> The terminal is death for this audience.

Video editors are creative professionals. They have zero tolerance for friction. If the product requires understanding Git concepts, it will fail. Every Git concept must be translated:

| Git Concept | CutBack UI |
|---|---|
| `git commit` | "Save Checkpoint" button with a note field |
| `git branch` | "Start New Cut" — give it a name |
| `git checkout` | Click a version in history to load it |
| `git diff` | Automatic human-readable changelog |
| `git merge` | "Combine cuts" with a visual picker |
| `git push/pull` | Automatic background sync |

### Three UI Layers

**Layer 1 — Plugin inside the NLE (primary)**
The editor never leaves their tool. A panel appears inside Premiere or Resolve with: current branch name, recent history, "Save Checkpoint" button, sync status indicator. This is where 90% of interactions happen.

**Layer 2 — Desktop GUI App (project management)**
Like GitHub Desktop for video. Shows all projects, full branch graphs, who changed what, visual diffs. For editors who want more context than the in-NLE panel provides.

**Layer 3 — Web Dashboard (collaboration + client)**
For directors, producers, and clients. Review history, leave timecode comments, approve versions. No NLE required. Accessible from any browser.

### Design Tone
- Dark mode by default
- Dense, information-rich — editors are professionals, not casual users
- No marketing fluff inside the app
- Every interaction should feel as fast as hitting Cmd+S
- Inspired by: Linear (speed + polish) meets Frame.io (video-native) meets GitHub Desktop (version control clarity)

---

## 9. Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Frontend | Next.js 14 (App Router), TypeScript | Server components, fast, well-supported |
| Styling | Tailwind CSS + Shadcn UI | Rapid iteration, consistent design system |
| Auth | Clerk | Built-in teams, roles, org management — avoids building auth from scratch |
| Database | PostgreSQL + Prisma | Relational metadata, version graph, project tree |
| Storage | Cloudflare R2 | **$0 egress** — critical for video workloads |
| Background Sync | Node.js daemon + chokidar (file watcher) | Local-first, auto-checkpoint on NLE save |
| Plugin (Alpha) | Adobe UXP / CEP SDK | Premiere Pro — largest NLE market share |
| Plugin (Beta) | DaVinci Resolve Lua/Python API | Best-documented free SDK |
| Billing | Stripe | Industry standard, handles storage-based pricing |
| Diff Engine | TypeScript + fast-xml-parser | Parse and compare .fcpxml XML structures |
| Deployment | Vercel (frontend) + Railway/Render (backend) | Fast deploys, low ops overhead |

---

## 10. Build Strategy

### What Can Be Vibe-Coded vs. What Needs Real Engineering

| Component | Vibe-Codeable? | Notes |
|---|---|---|
| Web dashboard (history, UI, approvals) | ✅ Fully | Standard React + REST, AI is excellent here |
| Auth + billing + team management | ✅ Fully | Clerk + Stripe boilerplate |
| Cloudflare R2 storage layer | ✅ Fully | Well-documented SDK |
| .fcpxml XML parser | ✅ With review | AI writes first pass, needs edge case testing |
| Diff engine (XML comparison) | ✅ With review | Logical but needs heavy unit testing |
| Auto-sync daemon | ⚠️ Carefully | Race conditions can corrupt data — must be reviewed |
| Premiere Pro plugin (UXP/CEP) | ❌ No | Poorly documented, breaks between versions, needs a specialist |
| DaVinci Resolve plugin | ❌ No | Even more obscure SDK, AI hallucinates APIs |
| Timeline merge conflict UI | ❌ No | Novel problem, no prior art, needs careful design |

### The Right Order

Don't build the hard things before validating demand. Build the easy 80% first, prove people will pay, then hire for the hard 20%.

```
Validate → Build → Validate → Build
```

---

## 11. Market & Demand

### Market Size
- Global video editing software market: **$3.54 billion (2025)**
- Growing due to: remote production, streaming demand, creator economy
- Version control tooling for video: **entirely unserved segment**

### Why Now
- 60%+ of post-production is remote or hybrid → distributed teams need this
- Cloud storage is cheap enough to make this viable at scale
- Cloudflare R2 eliminated the egress cost that would have killed margins 3 years ago
- Creators are becoming more professional → they want professional tools

### Target Users

| Segment | Pain | Pay |
|---|---|---|
| Freelancers with clients | "Can we go back to Tuesday's version?" | High |
| Post-production studios | Multiple editors on same project | Very High |
| YouTube / media teams | A/B testing cuts before publishing | Medium |
| Advertising agencies | Dozens of approved versions per campaign | Very High |
| Film & TV | Legal audit trails, disaster recovery | Extremely High |

### Why Nobody Has Built This

Two reasons: developers don't understand NLE workflows, and video editors don't think in version control terms. The bridge has never been built. That bridge — hiding all Git complexity behind a visual UI that feels native to editors — is the product.

---

## 12. Competitors

### Direct Competitors (Recent, Serious)

**Turn Around** (February 2026)
- Desktop app, explicitly "Git for video editors"
- Works with DaVinci Resolve
- Has commits, branches, time-travel slider, timeline diffs, smart storage
- macOS-only, Resolve-only, no web layer, no team features, no client portal
- Open source and very early stage

**Vit** (GitHub project)
- Terminal-based Git commands for DaVinci Resolve (`vit commit`, `vit branch`, `vit merge`)
- Serialises Resolve timeline to JSON, uses GitHub as remote
- AI-powered semantic merge for conflict resolution
- Terminal-based = non-starter for actual video editors
- Resolve-only

### Adjacent Competitors (Don't Compete Directly)

**Frame.io / Adobe**
- Review and approval, not version control
- No branching, no timeline diff, no restore
- Shallow "versioning" = just saving files to the cloud

**LucidLink / Jellyfish**
- Shared storage infrastructure
- Not version control — just file sharing with fast access

**DaVinci Resolve 20** (August 2025)
- Added multi-user timeline editing and basic revision history
- Shallow, locked inside Resolve only
- Signal that incumbents are aware of the gap

### CutBack's Differentiation

| Feature | CutBack | Turn Around | Vit | Frame.io |
|---|---|---|---|---|
| GUI-first, zero terminal | ✅ | Partial | ❌ | ✅ |
| Multi-NLE support | ✅ | ❌ Resolve only | ❌ Resolve only | ✅ |
| Web dashboard | ✅ | ❌ | ❌ | ✅ |
| Client review portal | ✅ | ❌ | ❌ | ✅ |
| Team collaboration | ✅ | ❌ | Via GitHub | Partial |
| True branching | ✅ | ✅ | ✅ | ❌ |
| Timeline diff | ✅ | ✅ | ✅ | ❌ |
| Content-addressable storage | ✅ | ✅ | ❌ | ❌ |

The competitors validate the problem is real. The gap is still the GUI-first, multi-NLE, team+client layer. That's CutBack's moat.

---

## 13. Advantages & Disadvantages

### Advantages

**Completely uncharted territory (until very recently)**
No mature product owns this space. The `final_FINAL_v3` naming problem has been ignored for 30 years.

**Storage architecture is cheap**
Only versioning KB-sized XML files. Margins on storage are excellent because the heavy data (footage) is stored once and never touched.

**High switching cost once adopted**
Once a studio's project history is inside CutBack, leaving is painful — the version history is too valuable to migrate. Deep natural lock-in.

**Multiple revenue surfaces**
Charge editors, studios, and clients (review/approval). Three different buyer types, one product.

**Remote work tailwind**
60%+ of post-production is remote. Distributed teams editing the same project across cities need exactly this.

**Scales across industries**
Film, TV, advertising, YouTube, corporate video, news — version control is useful everywhere footage is edited professionally.

### Disadvantages

**The XML problem is messier than it sounds**
Premiere Pro, Final Cut, DaVinci Resolve all have different, proprietary, poorly-documented project file formats. Adobe changes `.prproj` structure between software versions. Every NLE update can break the parser. This is a serious ongoing engineering burden.

**The merge problem has no clean solution**
For code, Git can auto-merge 80% of conflicts. For timelines, almost every conflict requires human judgment. There is no algorithm that knows which creative decision was "right." The merge UI must be exceptional or editors will find it more frustrating than just calling each other.

**Users are not technical**
Video editors are creative professionals. Zero tolerance for friction. If the plugin crashes Premiere once, they uninstall. If any concept feels like "developer tooling," they bounce. The UX bar is extremely high.

**Platform dependency risk**
The plugin lives inside Adobe, Apple, or Blackmagic's ecosystem. Any of them can change their plugin API and break CutBack overnight, or build a basic version of this themselves and bundle it free.

**Enterprise sales is slow**
The customers who need this most buy software through long procurement cycles. A 50-person post-production studio might take 6–12 months to sign. Significant runway needed to survive that.

**Network effect bootstrapping is hard**
Collaboration features are only valuable when a whole team is on the platform. One editor at a studio does nothing — you need the whole team. "All or nothing" dynamic makes early growth slow.

**Initial upload problem**
The first upload of raw footage is still brutal. A new user with a 2 TB project has to upload 2 TB before getting full value. Many editors will give up before they see the product work.

**Defining "what counts as a save"**
Video editors hit Cmd+S constantly — sometimes 50 times an hour. If every save is a version, the history becomes noise. If committing is manual, editors forget. The auto-checkpoint logic is a harder UX problem than it sounds.

---

## 14. Pricing Model

Pricing aligns with the cost structure: storage scales with unique footage, not with edits or team size.

| Plan | Storage | Price | Target |
|---|---|---|---|
| **Alpha** | Unlimited (temp) | Free | Early adopters, feedback |
| **Solo** | 500 GB | $15/mo | Freelancers, independent editors |
| **Studio** | 5 TB | $79/mo | Small studios, agency teams |
| **Team** | 20 TB | $249/mo | Larger agencies, production companies |
| **Enterprise** | Custom | Custom | Broadcasters, film & TV |

**Add-on: Bring Your Own Storage (BYOS)**
Enterprise customers connect their own S3/R2 bucket. CutBack provides the version control layer only. Eliminates storage COGS for big customers, removes IT procurement friction around data residency.

**Why this pricing works:**
- Entry-level is cheap enough that a single freelancer can justify it after one "where's the old version?" client call
- Studio tier is cheap enough for a 5-person team to expense without budget approval
- BYOS option means the largest customers are never blocked by data sovereignty concerns

---

## 15. Phased Roadmap

### Phase 1 — Validate (Right Now)
- Ship the landing page (cutback.html — already built)
- Post on r/editors, r/videoediting, r/premiere
- Target: **500 waitlist signups in week 1 = validated demand, proceed**
- Target: **100–500 = refine messaging**
- Target: **<100 = re-examine positioning**

### Phase 2 — Web MVP (Months 1–3)
- Web dashboard: projects, version history, visual diff
- Manual upload: editor exports `.fcpxml`, drags to web (no plugin needed yet)
- `.fcpxml` parser and diff engine — Final Cut Pro only (best documented)
- Client review portal with timecode comments
- Auth (Clerk), storage (R2), database (Postgres)
- Goal: get 10 paying studios using it, even with manual workflow

### Phase 3 — Native Integration (Months 4–8)
- Hire one experienced Premiere Pro plugin developer
- In-NLE panel: checkpoint button, history view, branch switcher
- Background sync daemon — auto-checkpoint on NLE save
- DaVinci Resolve plugin (Lua API)

### Phase 4 — Collaboration Layer (Months 9–12)
- Real-time team presence — see who has what open
- Sequence locking — prevent two editors touching same sequence
- Conflict detection and visual merge resolver
- Enterprise tier: SSO, BYOS, audit logs, SLA

---

## 16. Risks

| Risk | Severity | Mitigation |
|---|---|---|
| Adobe/Apple changes proprietary format | High | Start with `.fcpxml` (Apple-documented). Abstract parser layer. Monitor NLE release notes obsessively. |
| Platform dependency on Adobe/Apple | High | Web-first architecture. NLE plugins are an enhancement layer, not the foundation. Value lives in the web layer. |
| Auto-merge impossible for timelines | Medium | Never promise auto-merge. Frame human-guided merge as intentional and correct — creative decisions need a human. |
| Editor UX rejection | High | Zero terminal concepts in any user-facing surface. Extensive beta testing with real working editors before any public launch. |
| Enterprise sales cycles too long | Medium | Solo/Studio plans as beachhead. Don't depend on enterprise revenue until Series A. |
| Bandwidth bottleneck on initial upload | Medium | Background upload daemon. Optimistic UI — version control works immediately, footage uploads asynchronously. |
| Competitors move fast (Turn Around, Vit) | High | Move faster. Differentiate on multi-NLE + GUI + client portal — none of which competitors have. |
| NLE incumbents build this natively | High | Lock-in through version history data. Once a studio's history is in CutBack, switching cost is enormous. |

---

## 17. Validation Plan

### The Landing Page (Already Built)

The `cutback.html` landing page is complete and ready to deploy. It contains:
- Hero: "Stop the final_v2_REAL_final madness"
- Problem section: folder of chaos vs. clean branch history
- 3-step workflow: Import → Edit → Branch
- Features bento grid
- Testimonials from 3 editor archetypes
- Waitlist CTA with live counter + pricing preview

### Where to Post
- `r/editors` — professional editors subreddit
- `r/videoediting` — general video editing community
- `r/premiere` — Adobe Premiere community
- `r/davinciresolve` — Resolve community
- `r/finalcutpro` — FCP community
- Twitter / X — tag video editor communities
- LinkedIn — target post-production professionals
- Product Hunt — for broader tech audience awareness

### What Success Looks Like

| Metric | Number | Decision |
|---|---|---|
| Waitlist signups (week 1) | 500+ | Validated — build the MVP |
| Waitlist signups (week 1) | 100–500 | Soft signal — refine messaging and retry |
| Waitlist signups (week 1) | <100 | Pivot — re-examine problem framing or target segment |
| Editors willing to do a 30-min call | 10+ | Enough qualitative signal to design confidently |
| Editors who say "I'd pay for this today" | 5+ | Build immediately |

### The Golden Rule

> Validate first. Build second. The version that wins this market won't be the cleverest technically — it'll be the one that feels so invisible and natural that editors forget it's even version control.

---

*CutBack — Editorial Precision for Kinetic Flow.*
*Document last updated: March 2026*
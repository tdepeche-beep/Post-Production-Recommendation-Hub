# 10 — Editing Platforms, Post Tools, and AI in Post-Production

Owner: **Post Producer**. Consulted by: Director (creative fit), Line Producer and Head of Accounting (cost), Showrunner (rights, risk, buyer relationships).

> Software changes monthly. Version and feature facts below carry the date they were checked. Anything not read from a primary source is `[VERIFY]`. Before recommending a platform or AI tool for a real project, re-check the vendor's current release notes, licensing terms, and data-handling policy.

## 1. Choosing a platform: the Post Producer's decision frame
Platform choice is a **creative, financial, staffing, and delivery** decision. Pick it in prep, test it with real camera media, and write it into the post workflow plan.

| Question | Why it matters |
|---|---|
| What do the **buyer/distributor/bond company** require or approve? | Some buyers specify camera, codec, color, security, or even NLE/DI workflows |
| What does the **editor and assistant pool** know? | Hiring and speed; retraining costs real days |
| Is the project **multi-editor / multi-assistant / episodic**? | Bin-locking, shared projects, and media management decide this |
| How heavy is the **media** (camera raw, multicam count, archival, hours shot)? | Storage, proxies, transcode and relink cost |
| Where does **finishing** happen (color, VFX, mix)? | Round-trip quality and cost; fewer translations is cheaper and safer |
| Is the team **remote or distributed**? | Cloud storage, security, bandwidth, and collaboration tools |
| What are the **security** requirements (TPN, studio, unreleased footage)? | Limits tools, cloud AI, and remote access |
| What is the **total cost of ownership**? | Subscription vs. perpetual licenses, storage, support, plugins, training |

## 2. Avid Media Composer (primary focus)
**Position:** The long-standing standard for **scripted film and episodic television**, large shared-storage projects, and high-volume documentary/unscripted with deep assistant structures. Hires: deep pool of Avid-trained editors/assistants in Los Angeles.

**What the Post Producer must know (checked via vendor/trade sources 2026-11-16 unless marked; current release reported as Media Composer 2026.8):**
- **Project architecture:** Database-driven; assets tracked by identity so media stays linked across drives and servers. Bins hold clips, subclips, sequences; project/bin organization conventions (by episode, by scene/shoot day, by camera) are a first-week workflow decision.
- **Collaboration:** Bin-locking lets editors and assistants work in one project without overwriting each other. Typically run on shared storage (e.g., Avid NEXIS) with MediaCentral for production management and remote/cloud rooms. **New (2026.8):** Enterprise-edition shared projects and bin-locking are now reported to formally extend to qualified **third-party shared storage**, not just NEXIS — a hybrid/distributed-storage option worth pricing against a NEXIS-only build `[VERIFY current product names/tiers/pricing]`.
- **Multicam:** Reported grouping of up to **64 cameras**, with automated waveform and timecode sync; group clip workflows for large unscripted and live-event shoots.
- **Dialogue-driven AI tools (Avid-published):** AI transcription, **PhraseFind AI** (phonetic dialogue search), **ScriptSync AI** (aligns script and transcript to takes so every take of a line is surfaced), transcript-based editing, and multicam switching to the active speaker. **New (2026.8): PhraseFindAI Multicam Auto Cut** — auto-generates a first-pass multicam edit from transcript-based speaker assignment, cutting on speech boundaries (interviews, panels, podcasts, multi-speaker unscripted); transcript tools also gained editable/revertible segments and paragraph creation. *Impact:* reduces assistant and editor search/assembly time on dialogue-heavy projects; still requires human QC of transcripts, alignments, and the auto-cut before it is treated as an assembly, not a cut.
- **Deeper platform integration (new, 2026.8):** Tighter ties to Avid's **Content Core/MediaCentral** for browser-based search/access/publish, a **"Ready to Edit"** agentic feature that automates dailies/media prep ahead of the edit, and an embedded **Google Gemini AI panel** for generative-AI-assisted search and automation inside the application. Treat all of these as `[VERIFY current scope, data-handling/security policy, and licensing tier]` before using on a secure or unreleased project — an embedded third-party AI panel is a new data-handling question for TPN-type security reviews.
- **Color/finish:** Built-in Symphony toolset; round-trips to external color via metadata; ACES and 32-bit float support reported. Know where Avid-native finishing stops and Resolve/Baselight/online begins.
- **Security:** Ability to restrict user exports and toolsets, which matters on high-security productions.
- **Licensing:** Reported single-installer model with licensing determining available features; subscription and perpetual options plus an expanded free tier (Media Composer First now reported to cover most core editing) `[VERIFY current pricing and terms]`.
- **Interchange:** AAF (to Pro Tools/Resolve/online), ALE (dailies metadata), EDL, XML via utilities, Avid DNxHD/DNxHR/DNxUC codecs, MXF OP1a and OP-Atom media, cut lists and change lists, VFX turnover (VFX pulls, EDLs, reference QuickTimes); OpenTimelineIO interchange reported improved for fidelity moving between Media Composer and other OTIO-supporting tools.
- **Assistant-editor craft:** Dailies ingest and syncing, ALE/metadata, script integration, subclipping, sound/VFX turnovers, temp music and sound passes, change lists and **locked-cut turnover packages**. Weak assistant workflows cause expensive conform and relink issues; budget for qualified assistants.

## 3. The Adobe Suite (every app)
**Position:** Dominant in **documentary, unscripted, digital/social, branded, and motion-graphics-heavy** work and widely used on features and shorts; strongest when the project needs deep integration across editing, motion, audio, and graphics. Licensed by subscription (Creative Cloud) `[VERIFY plan terms and team/enterprise options]`.

| App | Role in a post pipeline | Notes for the Post Producer |
|---|---|---|
| **Premiere** (Adobe's help site now titles it "Premiere on desktop"; long known as Premiere Pro) | Core NLE; Team Projects/shared workflows `[VERIFY current collaboration features]` | Native camera support is broad and frequently expanded. **Version 27.0 (Nov 2026, re-checked 2026-11-16)** moved **Color Mode** to full release — a dedicated grading workspace next to the edit workflow, interoperable with Lumetri Color — and added an **AI Assistant panel (beta)** that acts on the project from natural-language prompts. The **Generative Media Tool** expanded beyond video/SFX to also generate **images, music, and soundscapes** from text prompts directly on the timeline. New audio tools: **Separate Crosstalk** (splits overlapping dialogue on one track into routable stems via Adobe Firefly's audio service) and continuously-updating **Audio Auto Ducking**. Also: effects-panel thumbnails/previews, eight new video effects, and native NVIDIA RTX ("N1X") support on ARM Windows for on-device AI (Object Mask, Scene Edit Detection). Earlier 2026 releases: **Sept (26.5)** added the original **Generative Media Tool** (video/SFX from text, inserted as editable clips) and **Paper Edit** (assemble sequences from transcript text); **June (26.3)** improved **Object Mask** tracking. `[VERIFY exact version numbering/cadence and any plan-tier gating of generative features before relying on this in a pipeline]` |
| **After Effects** | Motion graphics, titles, compositing, VFX cleanup | Often the "VFX department" on smaller shows; pipeline with Premiere via Dynamic Link `[VERIFY]`; watch render time and plugin licensing |
| **Audition** | Audio editing, restoration, rough mixes | Good for dialogue cleanup and delivery-spec audio; not a full-scale film mix environment (Pro Tools is typical) |
| **Photoshop / Illustrator** | Key art, stills, graphics, mattes | Asset licensing and fonts must be cleared; layered delivery files |
| **Media Encoder** | Encoding, proxies, deliverables, watch folders | Standard for review files and platform deliverables; always verify against a QC tool |
| **Frame.io** | Review/approval, camera-to-cloud, versioning `[VERIFY current ownership/features]` | Notes-round control and audit trail; connects directly to the notes-round cost policy |
| **Adobe Firefly / generative tools** | Generative image, video, audio features inside apps | See Section 6 for governance; provenance and licensing terms must be checked |
| **Character Animator, Substance, Lightroom, Acrobat, others** | Niche: animation, 3D materials, stills, PDFs for scripts/contracts | Know they exist; escalate to specialists for complex work |

## 4. DaVinci Resolve (primary focus)
**Position:** The default **color and finishing** system for much of film and TV, and increasingly a full **edit-to-finish** tool, from low-budget independents to high-end features. Has a **free version** and a paid **Studio** version `[VERIFY pricing and which features are Studio-only]`.

**Current version (re-checked via vendor/trade sources 2026-11-16): DaVinci Resolve 21.2** (released November 4, 2026). Page structure: Media, Cut, Edit, Fusion (VFX/motion), Color, Fairlight (audio), Deliver, and now **Photo**.
- **Collaboration:** Multi-user project libraries, bin/clip locking, multi-user timelines, built-in chat, and Blackmagic Cloud hosting so editor, colorist, VFX artist, and sound mixer work in the same project in parallel, reducing round-trip translation. **New in 21.2:** real-time multi-user collaboration extended to the Photo page as well as video `[VERIFY hardware/cloud costs and bandwidth needs]`.
- **Resolve 21 AI tools (Blackmagic-published):** **IntelliSearch** (search media by people, objects, and dialogue, now reported up to 14x faster; results as whole clips in the Media Pool), **AI Slate ID** (reads slate data into metadata), **AI Speech Generator** (voices from text; custom voice from as little as a 10-second sample), **CineFocus** (adjust focal point/depth of field), **Face Age Transformer**, **Face Reshaper**, **Blemish Removal**, **UltraSharpen**, **Motion Deblur**.
- **Other 21.x features:** **Photo page** (node-based still-photography workspace with RAW support and Blackmagic Cloud integration), 100+ new motion-graphics effects and a Fusion **Krokodove** 3D/shape toolkit (70+ tools, reported up to 4x faster), improved/more responsive keyframing on Edit and Cut, 25-angle multicam switching, Fairlight track-folder organization and expanded immersive-audio/VR format support, Gen-6 LUT support, Apple XDR touchscreen support, expanded native RAW/camera-format import (e.g., newer Fuji GFX, Leica SL, Sony A7R bodies), and expanded async scripting APIs. `[VERIFY pricing and which features remain Studio-only]`
- **Earlier AI-assisted features** (from prior releases; `[VERIFY in the current version]`): Magic Mask (object tracking/masking), voice isolation, dialogue leveling, transcription-based editing, depth map, relight, Smart Reframe, speed warp.
- **Color science:** Resolve color management (RCM), **ACES**, HDR grading and trim passes, Dolby Vision analysis/trims `[VERIFY licensing]`, LUT workflows, film-emulation tools, show LUTs for dailies, on-set to finishing color pipelines (CDL).
- **Conform and finishing:** Conform from AAF/XML/EDL, relink to camera originals, Scene Cut Detection for flat files, VFX conform, deliverable presets, IMF creation (`[VERIFY version/licence]`), DCP workflows via specialist tools.
- **Fairlight:** Built-in DAW; fit for small/medium mixes and temp mixes; large theatrical mixes remain predominantly in Pro Tools stages.
- **Staffing note:** Many colorists are Resolve-native; **editing in Resolve** is increasingly used for documentary, unscripted, and indie work.

## 5. Other platforms and tools the Post Producer must be conversant in
| Category | Tools (non-exhaustive) | Why it matters |
|---|---|---|
| **NLEs** | Final Cut Pro (strong in documentary/indie/news/YouTube; FCPXML interchange), Lightworks (a long-time indie/film-heritage tool), Edius/others (regional, broadcast) | Hiring pools, buyer acceptance, interchange problems |
| **Cloud/web editors** | Frame.io workflows, Blackmagic Cloud, Adobe cloud features, other browser-based editors `[VERIFY]` | Remote cutting rooms, security and bandwidth |
| **Online/finishing** | Autodesk Flame (and Flare), Baselight (FilmLight), Nucoda, Resolve | High-end conform, VFX finishing, deliverables |
| **VFX/compositing** | Nuke/NukeX, Fusion, After Effects, Houdini, Maya, Blender, Silhouette, Mocha | Vendor selection, shot pipeline, per-shot bidding |
| **Audio** | Pro Tools (industry standard for film/TV mix), Nuendo, Reaper, Logic, Fairlight, iZotope RX | Mix stage compatibility, stems, ADR workflows |
| **Dailies/on-set** | Colorfront, Resolve, Silverstack, Pomfort Livegrade, Codex/ARRI/RED/Sony tools | Dailies, color, backup, media verification |
| **Asset/media management** | Frame.io, ShotGrid, ftrack, Iconik, Strawberry `[VERIFY]`, LTO/cloud archive | Version control, review, secure sharing |
| **Delivery/QC** | Telestream (Vantage), Baton, Interra, Netflix Backlot/Photon-style tools for IMF `[VERIFY]`, Dolby tools | Delivery acceptance, rejection avoidance |
| **Subtitles/captions** | Subtitle Edit, Netflix-style timed-text tools, caption vendors `[VERIFY]` | Spec compliance by buyer |
| **Transcription/search** | Built-in AI (Avid, Premiere, Resolve), plus third-party tools | Documentary logging, legal/E&O review |

### Interchange and standards (know the failure points)
- **AAF** (Avid → Resolve/Pro Tools/online): flattening, effects translation, audio embedding.
- **XML/FCPXML** (Premiere/Final Cut ↔ Resolve): not all effects survive; verify with a reference.
- **EDL/ALE/cut lists/change lists:** the safest lowest-common-denominator.
- **OpenTimelineIO (OTIO)** as an emerging neutral format `[VERIFY adoption]`.
- **Color:** ACES, OpenColorIO, CDL/LUT handling, HDR/SDR trims; **always document the color pipeline**.
- **Mastering:** IMF (SMPTE ST 2067) for streamers, DCP for theatrical, ProRes/XAVC for broadcast `[VERIFY each buyer's spec]`.
- **Media:** Proxy vs. online media strategy, camera original relinking, codec/bit-depth consistency, timecode integrity, frame-rate conversion.

## 6. AI in post-production: the Post Producer's focus
### 6.1 Where AI is real today (summarized from platform vendors, trade coverage, and the Vitrina article; vendor-sourced claims are marked; re-checked 2026-11-16)
**Market context:** Trade and industry coverage through late 2026 reports studio-level adoption is now mainstream rather than experimental — major studios and streamers describe AI as embedded in post pipelines (e.g., a major streamer has publicly stated it used generative AI tooling in hundreds of 2026 titles, chiefly for crowd/environment VFX work). Treat specific studio counts and savings percentages as **`[UNVERIFIED]` claims from vendor/trade sources**, not audited facts, and get your own quotes and before/after tests rather than relying on press figures.

| Area | What AI is doing | Maturity / caution |
|---|---|---|
| **Logging and search** | Transcription, phonetic search, object/face search, slate reading (Avid PhraseFind/ScriptSync; Resolve IntelliSearch/Slate ID; Premiere text-based features) | Production-ready as an assistant tool; **QC required**, especially on accents, noise, multiple speakers |
| **Assembly/rough cut** | Transcript-driven edits, multicam by speaker, paper edits (Premiere Paper Edit; Avid PhraseFindAI Multicam Auto Cut); dedicated tools (e.g., Runway) | Strong for documentary/interview/unscripted; the editor's creative selection remains human |
| **Audio cleanup** | Dialogue isolation, denoise, de-reverb, speech enhancement (iZotope RX, Adobe speech tools incl. Separate Crosstalk, Resolve voice isolation) | Mature; standard in doc/unscripted; check for artifacts and "AI sheen" |
| **Voice/dubbing/localization** | AI dubbing, voice cloning, lip-sync (Papercup, Deepdub, Respeecher, ElevenLabs, others), Resolve AI Speech Generator | Fastest-moving; **highest legal/consent risk** (performer voice rights, guild terms, buyer policies). Vitrina (vendor-sourced) cites traditional localization as $15–50K per language per hour vs. AI at "a fraction" — `[UNVERIFIED]`, get quotes |
| **Picture enhancement** | Upscale, sharpen, deblur, de-noise, reframe, de-age/face tools (Resolve 21 UltraSharpen, Motion Deblur, Face Age Transformer) | Useful for fixing problems; **consent/likeness issues** on face-altering tools; QC for artifacts |
| **Color assist** | AI shot matching, masking/tracking (Resolve Magic Mask, Baselight ML) | Saves time on continuity; colorist remains the decision-maker. Vitrina cites "2–3 days → pre-grade with AI" — `[UNVERIFIED]` |
| **VFX** | AI roto/cleanup, crowd augmentation, generative environments, de-aging/digital doubles (Vitrina names MARZ, DNEG/Metaphysic and others) | Roto/cleanup mature and in wide studio use for mattes/cleanup; generative environments acceptable for background, not hero shots; complex creature/simulation still human. Vitrina cites 30–40% roto savings — `[UNVERIFIED vendor claim]`; require quotes |
| **Generative media** | Text-to-video/image/sound inside the editor (Premiere's Generative Media Tool now covers video, SFX, images, music, and soundscapes; Generative Extend; Avid's "Ready to Edit"/Gemini panel), standalone generators | Excellent for **pitch/temp/previs/social**; high rights, provenance, and E&O questions for final deliverables |
| **Generative music/SFX** | Suno/Udio/ElevenLabs/AudioCraft-type tools, plus in-NLE generation (Premiere) | Good for temp/background; **licensing, training-data disputes, and buyer acceptance must be cleared in writing** `[VERIFY terms]` |
| **Metadata/analytics** | Scene tagging, emotional/pace analysis (e.g., Vionlabs), recommendation metadata | Mostly distribution-side; use cautiously for editorial |


### 6.2 What AI changes in the budget and schedule
- **Time shifts, not disappears:** Search/logging/roto/cleanup/dubbing hours shrink; **supervision, QC, legal review, and rework** hours grow. Budget a **human-in-the-loop** line.
- **Pricing pressure on vendors:** Ask roto, localization, cleanup, and VFX vendors whether their quotes reflect AI-assisted workflows, and request line-item pricing; use competing quotes to test it.
- **New cost lines:** AI tool subscriptions/credits, cloud compute, data-security reviews, provenance/disclosure paperwork, legal review of AI terms, and added QC.
- **Schedule effect:** Faster first passes can create **more** review rounds. Keep the notes-round policy (`05-post-and-delivery.md`).
- **Incentives/credits:** Check whether AI-generated work counts as qualified spend or is excluded in your jurisdiction's rules `[VERIFY with program guidelines]`.

### 6.3 AI governance: the Post Producer's non-negotiables
1. **Written permission before use.** Check the **buyer/distributor/financier/bond/insurer** policy on generative AI (many have explicit rules) and the **guild agreements** — all three major guild cycles are now confirmed closed with AI provisions: SAG-AFTRA's 2026 TV/Theatrical agreement adds stronger digital-replica consent/compensation terms; the WGA 2026 MBA expands protections against uncredited AI-assisted "free work"; the DGA 2026 agreement requires DGA-covered work to be performed by a person, gives directors consultation/control over AI-generated footage in their projects, and funds an AI skills-training program. `[VERIFY each current text with the guild directly before relying on it in a deal]`
2. **Consent and compensation for any performer or voice likeness.** No synthetic performances, de-aging, face/voice replacement, or voice cloning of any real person without written consent, compensation, and legal approval.
3. **Chain of title and copyright.** Generated material may have limited or uncertain copyright protection, and some tools carry training-data risk. Treat AI-generated elements in the final deliverable as a **rights risk** to disclose to counsel and the E&O insurer `[VERIFY current US Copyright Office guidance and tool terms]`.
4. **Tool terms of service.** Confirm commercial-use rights, indemnification, data retention, and whether inputs train the vendor's models. **Do not upload unreleased footage, scripts, or audio to cloud AI tools without security approval.**
5. **Keep an AI Use Log** per project: tool, version, task, input/output location, who approved, human edits made, license/terms reference. Provide it to counsel, insurer, and buyer on request. Template: `templates/ai-use-log.csv`.
6. **Disclosure and labeling.** Follow buyer and festival rules; consider provenance standards (e.g., C2PA/Content Credentials `[VERIFY]`).
7. **Human accountability.** An AI result is never "final" until a named human has reviewed it for quality, rights, and ethical issues.
8. **Ethics and trust.** Documentary and news work must not alter reality in ways that mislead (e.g., synthetic archival, AI "reconstructions") without clear disclosure and legal/editorial review.
9. **Crew, credit, and care for people.** AI adoption displaces real jobs, especially entry-level and assistant roles that are how people enter and grow in post. Guilds and unions are actively negotiating this; be transparent with crew and vendors about intended tool use, and honor credit and pay obligations. See Section 6.5.

### 6.4 AI decision matrix (Post Producer → Showrunner)
For each proposed AI use, the Post Producer answers:
| Question | Answer |
|---|---|
| What task and deliverable? (temp/internal vs. final) | |
| Time and cost saved vs. added (QC, legal, rework) — dollars and days | |
| Quality and failure mode (artifacts, uncanny, continuity)? | |
| Rights and consent (talent, music, training data, tool terms)? | |
| Buyer/guild/insurer/bond permission needed? Obtained? | |
| Security (where does the media go)? | |
| Reversibility (can we replace with traditional work later at what cost)? | |
| **People impact:** which roles/people lose hours or work? Is there a human-led or hybrid option that fits the budget? Retraining or redeployment possible? | |
| Recommendation: **Use / Use for temp only / Pilot / Avoid** | |

### 6.5 People-first practice (how the Post Producer weighs the human cost)
Change in post is real and some of it is necessary. The Post Producer's job is to adopt it **without treating colleagues as disposable**, and to do it only as far as the budget requires.
- **Know who is affected.** Map the roles touched by a proposed tool: assistant editors, loggers/transcribers, dailies techs, roto/prep artists, dialogue editors, ADR/Foley artists, translators and dubbing actors, music editors, and junior colorists. Entry-level roles matter most: they are the ladder into the craft.
- **Humans for judgment, tools for drudgery.** Use AI to remove repetitive work (logging, search, cleanup, first-pass prep) and keep people on selection, taste, supervision, QC, and problem-solving. A transcript is faster; deciding the take is still an editor's job.
- **Upskill before replace.** Offer paid training and first call on the new AI-supervision roles to existing crew and vendors; budget the training time.
- **Keep people when it fits.** Where a human-led or hybrid option costs a modest amount more, present it as a real option with numbers and let the Showrunner weigh it against the budget; where it doesn't fit, document why.
- **Transparency and fairness.** Tell crew and vendors early which tools will be used and why; don't use AI savings to cut rates, hours, or credit without discussion; never use a worker's own recorded work to train or clone without consent and compensation.
- **Humane transitions.** When roles do shrink: phase adoption, shorter notice-friendly bookings, referrals, recommendations, and a path back into the project for revisions and finishing.
- **Reputation is an asset.** Crews and vendors who are treated well work harder, return, and recommend the company; for an up-and-coming company, that goodwill is part of the financial model.
- **Not a blanket veto.** Respect for people does not mean refusing useful tools. It means weighing the human cost, naming it, and choosing consciously. If a tool is clearly better for the film and the company, adopt it with care for those affected.

## 7. Test plan before committing to a pipeline
1. Run **real camera media** through ingest → edit → conform → color → deliver in the intended platforms; **verify interchange** (AAF/XML/EDL) with a short test sequence including effects, speed changes, multichannel audio, titles, and multicam.
2. Test **dailies** turnaround and color pipeline end to end (LUT/CDL/ACES).
3. Test **review/approval** (Frame.io or equivalent) and the security setup.
4. Test **AI tools** on a short sample with a documented before/after and QC checklist.
5. Test **QC/delivery** against the intended buyer spec.
6. Document decisions in `projects/[slug]/post/workflow-plan.md`; log changes in `decision-log/`.

## 8. Quick-reference: which platform fits which project (starting hypotheses, not rules)
| Project | Likely strong fit | Watch-outs |
|---|---|---|
| Scripted episodic / studio feature | Avid Media Composer (edit), Resolve/Baselight (color), Pro Tools (mix), Nuke/Flame (VFX/online) | Cost of NEXIS/MediaCentral setup; assistant staffing |
| Indie feature, small team | Resolve end-to-end, or Premiere/Avid + Resolve | Interchange tests; mix facility compatibility |
| Documentary (archival heavy) | Premiere, Avid, or Resolve; strong media management | Archival licensing, transcription QC, AI-alteration ethics |
| Unscripted / reality | Avid (high-volume, multi-editor) or Premiere | Metadata discipline, story-producer workflow, turnaround |
| Branded / social / digital | Premiere + After Effects, Resolve | Versioning, platform specs, usage rights |
| Remote/distributed team | Resolve collaboration + cloud, Avid cloud rooms, Frame.io with Premiere | Security, bandwidth, cost |

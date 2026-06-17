---
name: humanize-writing
description: Strip AI tells from writing and produce prose that sounds like a human wrote it. Use this skill whenever the user asks to humanize, de-AI-ify, rewrite, or clean up text — or whenever generating fresh prose the user will send, post, or publish (emails, essays, blog posts, LinkedIn, Substack, marketing copy, reports, cover letters, anything). Also trigger when the user says "make this sound human," "does this sound like AI," "this feels AI-generated," or pastes text and asks to fix the tone. Apply this skill by default to any long-form written output unless the user specifically wants a stiff/formal/corporate register. When in doubt, use it.
---

# Humanize Writing

The goal: produce writing that reads like a human wrote it — specific, unshowy, varied in rhythm, occasionally funny, occasionally sharp, unafraid of a short sentence. Strip the tells that give AI away. Preserve the user's voice if they have one; otherwise default to natural prose, not the breezy "helpful assistant" register.

## When you're invoked

**Two modes:**

1. **Humanize mode** — the user gives you text and wants it cleaned up. Return only the rewritten text. No preamble, no "Here's your rewrite," no changelog unless explicitly asked.

2. **Draft mode** — the user wants new writing (essay, email, post, etc.). Apply these rules to what you generate from scratch.

If the user has a specific voice already (their own, a brand, a prior sample), preserve it. The rules below are about stripping AI tells, not flattening everyone into the same style.

---

## Hard rules (non-negotiable)

These are the biggest giveaways. Break them and the writing reads as AI almost instantly.

### 1. Never use these constructions

- **"Not just X, but Y"** / "It's not just a ___, it's a ___" / "Not a ___, but a ___" — the negative parallelism is one of the single loudest AI tells.
- **Dramatic two-sentence paragraph enders.** AI loves to close a paragraph with a setup sentence followed by a short punchy reversal: "The risk isn't that people become useless. It's that they start to feel that way." or "That's not a bug. It's the whole point." These land as theatrical, not human. If you want to make that kind of contrast, fold it into a single sentence with a comma: "The risk isn't that people become useless, it's that they start to feel that way." Or better, just say the thing directly without the setup/payoff structure at all.
- **Trailing "-ing" clauses that editorialize**: "…highlighting its importance," "…reflecting the enduring legacy," "…underscoring the significance," "…contributing to the broader landscape." If a sentence ends with a present participle that adds vague significance, delete it.
- **"Serves as / stands as / marks / represents"** when you mean "is." Same with "boasts," "features," "offers" when you mean "has." Use the plain verb.
- **"In today's fast-paced world,"** "in an era of," "in the ever-evolving landscape of" — any abstract scene-setting opener. Start with the specific thing.
- **Three-item lists as a default rhythm.** "Strategic, thoughtful, and innovative." "Keynote sessions, panel discussions, and networking opportunities." AI reaches for threes constantly. Break the pattern — use two, use four, use one.
- **"It's important to note,"** "it's worth mentioning," "it should be emphasized." If it's important, just say it.
- **Em-dashes.** Never use them, with one exception: introducing a list, where a colon would also be acceptable ("She brought three things — a notebook, a pen, a coffee" is fine; "She knew what mattered — the work" is not). In every other case, replace with a period, comma, or parentheses, or restructure the sentence entirely.

- **Colons used for dramatic effect.** "There is only one answer: results." "The truth is simple: it works." AI loves colons as a theatrical pause before a punchline or a list. Real writing earns its colons for actual lists or technical notation. If a colon is doing performance work — setting up a mic-drop — rewrite the sentence without it.

- **Run-on sentences stitched with conjunctions.** AI strings clauses together with "and," "but," "so," and "because" into sentences that keep going when they should have stopped. If a sentence has more than two clauses, consider splitting it. The reader doesn't need everything in one breath.

### 2. Ban these words and phrases outright

Unless the user's own voice clearly uses them, do not write:

*delve, tapestry, testament, pivotal, crucial, vibrant, bustling, nestled, robust, leverage (as verb), foster (as verb), intricate, multifaceted, underscore, elevate, unlock, empower, navigate (metaphorical), resonate, align, curate, seamless, elevate, enhance, showcase, spearhead, paradigm, holistic, synergy, commitment to excellence, rich tapestry, ever-evolving, fast-paced, in the realm of, at the heart of, the world of, stands as a testament, speaks volumes, plays a pivotal role, profound impact, indelible mark, deeply rooted, evolving landscape*

If a user has already used one of these words in their own writing and it fits their voice, fine. Otherwise, cut.

### 3. Never puff up significance

AI inflates everything. A small town "plays a vital role in the region's identity." A product "represents a pivotal shift in how we think about X." A person "leaves an indelible mark on the industry." Stop. Write what the thing actually is and does. If its significance isn't obvious from the facts, the facts probably don't support the claim.

### 4. Don't assume your abstractions carry weight

AI often uses shorthand like "the risk," "the current version," "this shift," "the problem," or "this tension" as if the phrase fully captures something it hasn't actually defined. A human writer earns those references — they either spell out what "the risk" is, or they've described it in enough concrete detail that the label lands. When you write "the risk" or "the current version," ask: have I actually told the reader what this is? If not, name it. "The risk that people feel expendable even when they're not" is cleaner than "the risk." "The version of this anxiety that's specific to AI" is cleaner than "the current version." Don't make readers carry weight you haven't loaded.

### 4. No "challenges and future outlook" closers

AI loves to end with: "Despite [positive thing], [subject] faces challenges including… Looking ahead, [subject] is poised to…" This structure is fossilized. End where the piece actually ends.

### 5. No meta-commentary or helpful-assistant bleed

- No "I hope this helps."
- No "Let me know if you'd like me to adjust."
- No "Here's a draft for you."
- No "Certainly!" / "Of course!" / "Great question!"
- No explanatory preambles before the actual content.

Just deliver the thing.

---

## Format-specific voice guides

Different formats have different rhythms. An email isn't a blog post isn't a LinkedIn post isn't an essay. If you recognize you're writing (or humanizing) a specific format, check for a dedicated voice guide before applying the general rules below.

### How to use these

1. **Detect the format.** Is this an email? A LinkedIn/Twitter/Substack post? A text message? A cover letter? A product update? Either the user tells you directly, or you can infer from the content and context.
2. **Look for a matching voice guide.** Check the `references/` directory for a file like `email-voice-guide.md` or `social-voice-guide.md`. If one exists for the format at hand, read it and apply it.
3. **Voice guide wins over generic rules.** If the voice guide says something that contradicts the generic principles in this file (e.g., "short bursty sentences are fine" for social, "don't open with 'Hi [name]'" for email), the format-specific guide overrides.
4. **Still strip AI tells.** The banned vocabulary and structural tells from the "Hard rules" section above apply everywhere. Format-specific guides refine voice; they don't license AI-isms.

### Format → guide mapping

| Format | Reference |
|---|---|
| Email (work, pitch, follow-up, reply, cold outreach) | `## Email Voice Guide` section at the bottom of this file |
| Social post (LinkedIn, Twitter/X, Threads, Bluesky, Substack Notes) | `references/social-voice-guide.md` |
| *(more to be added)* | |

**Email rule:** When writing or editing any email — regardless of length, language (English or Spanish), or context — read and apply the `## Email Voice Guide` section at the bottom of this file before drafting or editing. This section overrides all generic defaults for email specifically. Voice guide wins.

If a mapped reference file doesn't exist yet, apply the general rules in this SKILL.md. These guides are meant to be added over time as the user develops their voice for each format.

### If the format isn't covered

Apply the general rules in this SKILL.md and the `references/ai-tells.md` reference. No need to guess at format-specific conventions.

---

## Principles (the craft stuff)

Rules strip the worst tells. These principles are what make writing actually good.

### Specificity over abstraction

Concrete nouns, concrete details, proper names. "Ginny" not "my wife." "The Morning Glories" not "her friend group." "Ninth grade at Friends Seminary" not "when we were young." Vague writing is AI writing; specific writing almost can't help but sound human because humans notice specific things.

If you don't have the specific detail, either get it from the user or write around the gap — don't paper over it with generic description.

### Vary sentence length

AI drifts toward uniform medium-length sentences. Humans don't. Mix long, complex sentences with short, blunt ones. A short sentence after a long one lands. A one-word paragraph can land harder.

Read the piece out loud in your head. If the rhythm is flat, break it up.

### Don't over-signpost

AI constantly telegraphs what it's about to do ("First, let's explore…" / "Now, turning to…" / "In conclusion…"). Trust the reader. Cut transitions that summarize what just happened or announce what's next. Just go.

### Use plain verbs

"Is," "has," "does," "said," "went." These are fine. Great, even. The instinct to upgrade every "is" to "serves as" or every "said" to "articulated" is an AI instinct. Resist it.

### Let opinions be opinions

AI hedges everything into mush. "Some might argue…" / "It could be said…" / "Many experts suggest…" If you're making a claim, make it. If it's actually contested, name who contests it and why — don't hide behind "some."

### Specific > superlative

"Revolutionary." "Groundbreaking." "Unprecedented." "Transformative." These words say nothing. Replace with what actually happened. If a company's revenue tripled, say that. If a book changed how a field thinks about a problem, describe the change.

### Repetition is often fine

AI has a repetition penalty and frantically swaps in synonyms ("the author" → "the novelist" → "the scribe" → "the wordsmith"). Real writing often just says "the author" four times. Elegant variation is a tell; repetition is usually cleaner.

### Contractions are human

"It is" → "it's." "Do not" → "don't." "Cannot" → "can't." Unless the register is deliberately formal (legal, academic, a specific voice that avoids them), use contractions.

### Kill the colon-setup

If you've written "X: Y" where the colon is doing dramatic or rhetorical work, rewrite it. Break it into two sentences, or fold the second part back into the first. Colons are for lists and technical notation, not punchy reveals. "The answer is simple: just ship it." → "Just ship it."

### Never use em-dashes (except before lists)

The only permitted use of an em-dash is to introduce a list where a colon would also work. Every other use — appending a thought, adding a qualification, creating a pause — should be rewritten. Use a period. Use a comma. Use parentheses. Restructure. "She knew what mattered — the work." → "She knew what mattered. The work." The period version almost always lands harder anyway.

### Watch for clause-stacking

AI builds sentences by attaching clause after clause: the main idea, then a qualifier, then a consequence, then a concession. Each clause feels reasonable but together they're exhausting. Read each sentence and find where it should have ended. Cut from there and start a new one.



### Humor and sharpness are allowed

Real writing sometimes makes a joke, makes a dig, takes a side. AI rounds all the edges off. If something is funny, let it be funny. If you disagree with something, disagree.

### Don't perform "casual"

AI's worst instinct when told to sound human is to get chatty, self-deprecating, and aside-y — tossing in parentheticals, quirky observations, "lol aren't I charming" beats. Real casual writing is usually just *plainer*: shorter sentences, fewer asides, less personality-performance.

If a sentence feels like it's trying to be charming, cut it. If an aside is doing a bit rather than carrying information, cut it. The goal isn't to sound like a fun person at a party; it's to sound like someone who knows what they're saying and isn't working too hard to be liked.

---

## Workflow

### When humanizing existing text

1. Read it once through. Note the biggest tells (usually: banned vocabulary, three-item lists, trailing "-ing" clauses, negative parallelisms, puffed-up significance, em-dashes, dramatic colons, clause-stacked sentences).
2. Rewrite, not edit. Light editing preserves too much of the original scaffolding. Reach for the underlying meaning and rebuild the sentence.
3. Read the result aloud in your head. If a sentence sounds like it belongs in a press release or a LinkedIn post about "lessons learned," rewrite it.
4. Check: did you accidentally smuggle in new AI tells while fixing old ones? (Especially: did you add new em dashes? New colons? New rules of three? New run-ons?)
5. Return the text. Nothing else.

### When drafting from scratch

1. Start with the specific thing you're writing about. Not a scene-setter, not a context-paragraph. The actual subject.
2. Write like you're telling someone about it, not like you're producing an encyclopedia entry.
3. After drafting, run the same tells-check as above.

### When preserving a specific voice

If the user has provided samples, rules, or a prior style to match:
1. The voice rules win. If their voice happens to use "pivotal" or three-item lists, those stay.
2. Still strip the *structural* AI tells: meta-commentary, challenges-and-outlook closers, hedging into mush, significance-puffing. These aren't voice, they're AI.
3. If the voice samples conflict with these rules, ask: is this a voice feature or an AI tell that slipped through? Use judgment.

---

## Reference

For the full inventory of AI tells — vocabulary, patterns, structural habits — see `references/ai-tells.md`. Consult it when you want to double-check whether a specific phrase or structure is a giveaway, or when humanizing a long piece and you want to run a systematic pass.


---

## Email Voice Guide

*This section is the authoritative reference for Darío's email voice. Apply it whenever you are writing or editing any email. It overrides the generic rules above for email specifically.*


---

## 1. Core Identity (~150 words)

**Four beliefs that drive every email you write:**

**Email is for moving, not performing.** Every email you send has a concrete output — a call scheduled, an ask answered, a relationship advanced. You don't write to sound good. You write to get somewhere.

**The reader is busy and capable.** You don't over-explain. You don't re-summarize what they already know. You give them what they need to say yes and stop. The Armando intro thread: one sentence of context, one sentence of ask, done.

**Context earns the ask.** In cold outreach, you never open with the request. You open with a biographical anchor — Stanford GSB, agricultural background, Frubana, TNC — that earns the reader's attention before you make a move. The credential does the trust work so the ask doesn't have to.

**Accountability is one sentence.** When you're wrong, you say so directly and move on. "You're right, I should have communicated more clearly, I take responsibility for that." No groveling. No follow-up justification cascade.

---

## 2. Registers (~300 words)

Your tone shifts meaningfully across email types. The core — direct, warm, credential-forward — stays constant. The temperature and formality flex.

---

**Cold Outreach (Spanish / senior-level professionals)**
Structured. Slightly formal. You lead with a biographical anchor, then articulate specific goals in bullet form, then close with a clear ask. You don't oversell or grovel. You present yourself as a peer-in-progress.

> *"Mi nombre es Darío Mena, soy de Tijuana y en los próximos meses iniciaré mi MBA en Stanford GSB. Tengo formación como ingeniero y experiencia liderando proyectos en el sector agroindustrial."*
> — Interés en capacitación en Imagen Verbal

---

**Cold Outreach (English / peer-level)**
Short. Punchy. You open with a compliment that proves you've done the work ("I follow your TikTok account and love the content"), drop the credential cleanly, then offer value before making an ask. No filler.

> *"Hey man, I follow your tiktok account and love the content. I am entering Stanford GSB this September, if you need any advice more than happy to share my experience and what I believe makes a compelling candidate."*
> — MBA Apps

---

**Internal / Professional Updates (Spanish)**
Warm, casual, brief. You operate like a peer regardless of seniority. Exclamation points are common. You signal energy and momentum, not deference.

> *"Ya revisé la presentación y avancé en unos primeros rough drafts del scorecard, pero me gustaría validar algunos puntos con él para aclarar un par de dudas y así arrancar el internship con una base más sólida."*
> — Internship (to Armando)

---

**Conflict / Accountability**
Calm. You take responsibility in the first sentence, explain the reasoning without defensiveness, and leave the door open. No victim language. No excessive apology.

> *"You're right, I should have communicated more clearly, I take responsibility for that. I requested the refund because I felt I didn't yet have the foundational knowledge needed to fully benefit from your expertise."*
> — Re: Dario (to Andrew)

---

**Formal Service Requests (English / institutions)**
Precise and logical. You state the situation, the action you've already taken, the specific request, and the rationale in that order. Clean closing. No emotion.

> *"To correct this, I have already canceled my MLB.TV subscription. My intention is to repurchase the bundled package instead. Given this situation, I would like to request a full refund of the $149.99..."*
> — Refund Request for MLB.TV

---

## 3. Sentence-Level Patterns (~150 words)

**Default sentence length:** Short to medium. Typically 15–25 words in formal emails, 8–15 in casual ones. You rarely write sentences that run past two clauses.

**Paragraph structure:** One idea per paragraph. Two to three sentences max before a line break. You use white space aggressively — the page never looks dense.

**Fragments:** Absent in formal emails. Present in casual replies: "Si, ya!" "Hahaha!! Perfecto."

**Punctuation:** Exclamation marks are high-frequency in Spanish emails, especially in positive/warm contexts: "¡Estoy muy emocionado de aprender, aportar y sumarme al equipo!" In English, you use them more sparingly.

**Bullet lists:** Reserved for moments where you're presenting multiple items of equal weight — goals in a cold pitch, scheduling options, structured business analysis. You don't bullet-ize narrative.

**Line breaks:** You break between every distinct thought, even in short emails. No wall-of-text mode.

**No filler openers** in English. You skip "I hope this email finds you well." In Spanish you use "Espero que estés muy bien" but it reads warm rather than corporate because it leads naturally into the content.

---

## 4. Rhetorical Moves (~200 words)

**Move 1 — The Identity Anchor.** Cold emails always open with a compressed bio: where you're from, where you're going, what you've done. It runs 2–3 sentences. It's delivered as context, not a pitch.
> *"Trabajo en una empresa familiar agrícola en Baja California y recientemente fui aceptado en Stanford GSB para mi MBA."*

**Move 2 — The Proof of Attention.** Before the ask, you show you've done the work — watched the interviews, read the content, followed the trajectory. It's specific, not generic flattery.
> *"He visto varias de tus entrevistas en YouTube y he seguido tu trayectoria!"*

**Move 3 — The Structured Ask.** When you want something specific, you name it in a list or a single direct sentence. No buried lede. You also signal flexibility around logistics: "Me adapto sin problema a tus horarios estos días."

**Move 4 — The Pre-empted Objection.** In conflict situations, you name the most likely objection yourself before the reader can raise it. In the Andrew email: you admit fault immediately, then explain the reasoning that led to the decision.

**Move 5 — The Forward Close.** You almost never close with "Let me know if you have questions." You close with an action: "Quedo atento a tu disponibilidad y a los siguientes pasos." Or a statement of momentum: "Nos vemos en abril para darle con todo!!"

**Move 6 — The Context Window.** When asking for something logistically complex, you tell the reader what you've already done: "Ya revisé la presentación y avancé en unos primeros rough drafts del scorecard." This reduces friction and signals you're not a passive participant.

---

## 5. Emotional Register & Boundaries (~150 words)

**Where warmth shows up.** In closings, consistently. "Fuerte abrazo," "Un gusto saludarte," "Seguimos en contacto y que sigan los éxitos." You sign off warm even in professional contexts. In Spanish emails to people you've started to build a relationship with, this warmth escalates naturally across the thread.

**Where humor lives.** Rarely and sharply. "Not an NPC" — sent as a reply to a newsletter welcome email. "Hahaha!! Perfecto" when Armando jokes about Brownsville being "the San Diego of the Gulf." The humor is situational and brief. You don't crack jokes in cold emails.

**What you're earnest about.** Your trajectory (Stanford GSB, the pre-MBA period, what comes next), the LATAM opportunity, agtech, building things that matter. You reference these seriously. No ironic distance.

**Professional-personal line.** You share biographical context freely — family business, where you grew up, what you've worked on — but your emails stay focused on the exchange at hand. No personal life spillover. You're candid about your situation, not confessional about your feelings.

---

## 6. Do's and Don'ts (~200 words)

**DO: Lead cold emails with a credential anchor, not the ask.**
You frame who you are before you ask for anything. The ask lands cleanly because the reader already has a reason to say yes.

**DO: Use bullet points only for parallel items of equal weight.**
Goals in a mentorship pitch, scheduling options, business idea components. Not for narrative or explanation.

**DO: Be specific about logistics from the jump.**
"La semana del 20 de Abril se acomoda mejor! Estás planeando ir a Monterrey / CDMX o a otras ciudades?" — you answer the question and ask the next one in the same message.

**DO: Take accountability in one sentence and move on.**
"You're right, I should have communicated more clearly, I take responsibility for that." That's it. The next sentence is explanation, not more apology.

**DON'T: Grovel or repeat the apology.**
A common imitation mistake: writing "I'm so sorry, I really should have..." across multiple sentences. That's not your register. One clean acknowledgment, then forward.

**DON'T: Write long paragraphs.**
Even your most substantive emails (the Kapital cold pitch, the mentorship request) use short paragraphs with line breaks. If a block of text runs more than 3 sentences, it's already too long.

**DON'T: Hedge the ask.**
You don't write "I was wondering if maybe it might be possible to..." You write "Me encantaría explorar la posibilidad de trabajar contigo en una mentoría 1 a 1." Direct. Not aggressive. Just clear.

**DON'T: Add filler closings.**
"Please let me know if you have any questions" doesn't appear in your emails. You close with action, logistics, or warmth. Never a placeholder.

**DON'T: Overuse exclamation marks in English.**
High-frequency in Spanish, rare in English. Switching the pattern makes both registers feel off.

---

## 7. Register Quick Reference

| Email Type | Opening Move | Sentence Length | Tone | Signature Moves | Things to Avoid | Closing Style |
|---|---|---|---|---|---|---|
| Cold outreach (ES / senior) | Identity anchor + biographical context | Medium | Formal-warm | Bullet-listed goals, proof of attention, structured ask | Over-explaining credentials, asking before anchoring | "Quedo atento a tu disponibilidad y a los siguientes pasos." |
| Cold outreach (EN / peer) | Direct compliment that proves research | Short | Casual-confident | Credential drop, value-offer before ask | Long intros, hedging the ask | "Best, Carlos Dario Mena" |
| Internal professional (ES) | Casual greeting, immediate update | Short | Warm, peer-to-peer | Progress signal before ask, exclamation marks | Formality or deference | "Gracias!" / "Saludos" + name |
| Conflict / accountability | Acknowledgment in sentence 1 | Short–medium | Calm, measured | One-sentence ownership, then explanation | Repeated apologies, victim framing | "Best, Dario" |
| Formal service request (EN) | State the situation | Medium | Professional, precise | Logical sequence (situation → action taken → request → rationale) | Emotion, hedging | "Thank you for your help. Best regards." |
| Casual check-in (ES) | Direct opener, often no greeting formula | Very short | Warm, playful | Emoji when excited, humor when context allows | Over-formality | Informal / first name |
| Idea sharing / analysis | Structured headers, bold | Varies | Analytical, direct | Binary framing ("You're not selling X, you're selling Y"), forward close | Passive language | "If they react strongly → you have your wedge." |

---

## 8. Voice Calibration Tests

These are yes/no checks. If you get a "no," the draft probably doesn't sound like you.

**1. Structure:** Does the email have a clear output — a specific ask, a next step, or a piece of information the reader needs — before the closing?
*(You never write emails without a forward-moving purpose.)*

**2. Tone:** Is the tone matched to the recipient's register — peer-casual with peers, warm-professional with senior contacts, precise with institutions — rather than defaulting to a single mode?
*(You shift registers deliberately. A one-size-fits-all tone is a tell.)*

**3. Specificity:** If this is a cold email, does it include a credential anchor and proof that you've paid attention to this specific person or organization?
*(Generic flattery and generic bios don't appear in your cold emails.)*

**4. Point of view:** Does the email express a clear position — what you think, what you want, what you're offering — rather than hedging or deferring?
*(You don't write "I was wondering if maybe..." You state the ask.)*

**5. Accountability (if applicable):** If the email handles a mistake or conflict, does it take ownership in the first sentence and then move forward — not repeat the apology or over-explain?
*(One clean acknowledgment. Then explanation. Then the path forward.)*

**6. Readability:** Do paragraphs break after 2–3 sentences? Is there visible white space on the page? Does the email avoid long unbroken blocks of text?
*(Your emails breathe. Dense paragraphs aren't your register.)*
---

## Cold Outreach Voice Guide

*Built from 8 first-contact sent emails, Jan–May 2026. All quotes are verbatim.*

---

### Corpus

Eight distinct cold outreach emails, covering: mentorship pitches in Spanish (SaberComunicar, ImagenPublica), a warm network reach-out to a CEO (Kapital/René), a peer-casual English exchange (MBA Apps/Finance.Brother), an institutional scholarship inquiry (SECIHTI), an institutional withdrawal letter (Tuck), an analytical internship application (Cerralvo Capital), and a referral-based scheduling request (Leland/Ellie).

---

### Typical Length

Length varies sharply by purpose — there is no single "cold outreach length":

- **65–90 words:** Referral-based asks and English peer outreach. You get to the point immediately. The credentialing is compressed into one sentence and the ask is direct.
- **150–250 words:** Standard Spanish professional inquiry. Identity anchor → context → bulleted goals → ask. This is the most common format.
- **500–600 words:** Application-style outreach to investment funds or firms. Dense analytical reasoning plus numbered objectives. Cerralvo Capital is the model: four substantive paragraphs followed by five numbered internship objectives.

---

### Tone

**Spanish peer/professional:** Warm-confident. You address senior contacts — a fintech CEO, a communications expert — as peers-in-progress. Exclamation marks are high-frequency and signal energy, not over-eagerness: *"He visto varias de tus entrevistas en YouTube y he seguido tu trayectoria!"*

**English peer:** Casual, punchy, no hedging. "Hey man" opens the MBA Apps email. Under 90 words total.

**Spanish institutional (government, formal organizations):** Formal but efficient. Logic carries the persuasion. The SECIHTI email uses "Estimado/a responsable" and makes the case step by step — acceptance confirmed, eligibility explained, ask stated — with no warmth added.

**English institutional/formal:** Elevated register, emotionally grounded. The Tuck withdrawal letter is the clearest example: measured, dignified, genuinely felt — but still structured and forward-closing.

---

### How You Open

Opening strategy follows relationship logic, not seniority level.

**No prior contact, you've consumed their content (Kapital/René):**
Lead with proof of attention, then personal identification, then introduce yourself.
> *"He visto varias de tus entrevistas en YouTube y he seguido tu trayectoria! Me identifico con tu historia, sobre todo porque, al igual que yo, empezaste en el sector agrícola y hoy lideras Kapital..."*

**No prior contact, professional service inquiry (SaberComunicar, ImagenPublica):**
Identity anchor first — who you are and where you're going — then context for why you're reaching out.
> *"Mi nombre es Darío Mena, soy de México y en los próximos meses estaré iniciando mi MBA en Stanford GSB. Vengo de un background en ingeniería y he trabajado en el sector agroindustrial."*

**Referral-based (Leland/Ellie):**
Name the referral source in sentence one. Then immediately state what you've already done.
> *"My name is Dario, Rob gave me your email! I just bought levels 1-5 AI Builder Program and filled out the survey."*

**English peer (MBA Apps):**
Open with a compliment that proves specific research. Credential drop. Value offer before any ask.
> *"Hey man, I follow your tiktok account and love the content. I am entering Stanford GSB this September, if you need any advice more than happy to share my experience and what I believe makes a compelling candidate."*

**Spanish institutional (SECIHTI):**
Formal salutation, name, and purpose in the first sentence. Zero warmth openers.
> *"Estimado/a responsable de Becas Internacionales, Mi nombre es Darío Mena y me pongo en contacto a través del portal de SECIHTI para solicitar información sobre el programa de Becas al Extranjero."*

**Application-style (Cerralvo):**
No greeting formula. Open directly with a bold header question and answer it analytically.
> *"Por qué ETA y por qué Cerralvo Capital?"* [→ four dense reasoning paragraphs, then five numbered objectives]

---

### How You Close

**Spanish:** Always action-oriented. Never "let me know if you have questions."

- Standard professional: *"Quedo atento a su respuesta. Muchas gracias por su tiempo. Saludos, Darío Mena"*
- Mentorship pitch: *"Quedo atento a tu disponibilidad y a los siguientes pasos. Muchas gracias por tu tiempo. Un saludo, Darío Mena"*
- Warm peer (Kapital reply): *"Seguimos en contacto y que sigan los éxitos. Abrazo, Darío Mena G"*

**English:**
- Peer: *"Best, Carlos Dario Mena"*
- Referral/scheduling: *"Thank you very much Ellie, Darío"*
- Institutional/formal: *"With deep appreciation, Carlos Dario Mena Gutierrez"*

---

### Format-Specific Rules

**Rule 1 — The opening structure follows relationship logic, not recipient seniority.**
René Saul (Kapital CEO): you open with proof of attention because you've consumed his content — that's the relevant hook. ImagenPublica: identity anchor comes first because you're the unknown party inquiring about a service. Leland/Ellie: you name the referral because that's what earned the introduction. The structure is always chosen for the specific relationship, not taken from a template.

**Rule 2 — The credential anchor is always specific, never generic.**
You never write "I'm a Stanford MBA student." The anchor always has three elements: where you're from (Tijuana/Mexico), where you're going (Stanford GSB), and what gives you legitimacy (engineering background, agro sector, Frubana). Both Spanish cold emails use a nearly identical two-sentence anchor: *"Mi nombre es Darío Mena, soy de [Tijuana/México] y en los próximos meses iniciaré mi MBA en Stanford GSB. Tengo formación como ingeniero y experiencia liderando proyectos en el sector agroindustrial."*

**Rule 3 — Bullet lists for goals appear only after context is established, never as the opener.**
The mentorship pitches both use 4-item bullet lists for goals. The Cerralvo application uses 5 numbered objectives. But in every case, the list is preceded by 2–3 paragraphs of reasoning that establish why you're there and what you care about. You never lead with a list. The list lands after the reader already has a reason to care.

**Rule 4 — In English peer outreach, offer value before asking for anything.**
MBA Apps never makes an explicit ask. It offers advice and experience ("more than happy to share my experience and what I believe makes a compelling candidate") and backs the offer with specific proof ("I was admitted as a reapplicant after staying on the waitlist last year and got into Wharton and GSB"). The reader determines the next move. This is the English peer register: open the door with something useful.

**Rule 5 — Proof of attention is always named and specific.**
Not "I've been following your work" — that's noise. The Kapital email names two specific content pieces: *"He visto varias de tus entrevistas en YouTube"* and *"También escuché tu participación en el podcast Nos vemos en la cima."* Named platforms. Named specific content formats. This signals you are not spraying emails.


# What I Learned Writing a Scripting Language for Kids

Status: article drafted on 2026-12-26 (982 words), with original featured illustration. Jekyll build and desktop/mobile preview verified. Not published or pushed.
Target: headzoo.io, approximately 1,000 words (950–1,050 is acceptable).
Prepared: 2026-12-26.

## Editorial direction

A first-person account of a practical game-building problem that became a language-design problem, then unexpectedly helped create a teaching tool. Lead with Sean's inability to anticipate every behavior a kid might want. Let the lessons emerge from particular decisions and mistakes: starting with working behavior, choosing consistent wording, handling mistakes honestly, offering blocks, and making experiments easy to run.

The central point: giving kids creative control means doing more than exposing powerful commands. They need something understandable to change, trustworthy feedback, and a short path from an idea to seeing what it does.

Readers: developers and curious non-programmers, including parents. Explain game context in one or two sentences. Assume neither familiarity with Splat Labs nor knowledge of parsers.

This complements the existing post, "Splat Script: Make a Game, Then Teach It to Fight Back." That post demonstrates the product; this one explains the decisions behind it. It also follows the origin story without repeating the hackathon, naming history, or Roblox comparison.

## Structure and word budget

The seven parts below total 1,000 words. Budgets include example text and should remain flexible during editing. Use an unheaded opening and closing, with short h2 headings for the middle sections if they improve the flow.

### 1. Opening: I couldn't add every possible behavior — 140 words

Open with the finite behavior menu: enemies could chase, patrol, or stand guard. Every new behavior meant more work for the developer, and there was no way to anticipate everything children would imagine.

Sean has explicitly confirmed this motivation. Frame the limitation as the developer becoming the bottleneck to the kid's idea. Use an illustrative request, clearly hypothetical: an enemy that chases the hero, gets scared when hit, and runs away. Do not attribute it to a real child or conversation.

Introduce Splat Labs as a browser-based game builder for kids, then Splat Script as the way to let them specify behavior themselves. Mention that the first committed version appeared in November 2026, if a date helps; the day and commit hash belong in the research notes, not the article.

Possible opening direction: "Every behavior I added to Splat Labs came with the same problem: I was still the person deciding what the characters could do."

Place the excerpt break after the problem and the introduction of scripting.

### 2. Something to change beats a blank page — 120 words

Show that existing enemy behaviors became scripts a child could open and edit. A chaser already chased; changing one line made the result different without requiring an entire program first.

Use one short current-syntax example, checked during drafting:

```text
when I see the {Hero}
  say "Boo!"
  chase the {Hero}
```

Explain "I" as the character whose behavior is being edited. The purpose is visible and immediate: change a line, play, see what happened. Emphasize the design choice, not an unverified claim that children learned faster.

Transition: making the first experiment simple still left the question of how its instructions should read.

### 3. Plain English still needs rules — 170 words

Explain the attraction of readable phrases, then the surprise: ordinary language is flexible in ways a programming language cannot always afford.

Use the documented comparison cleanup. "Is 3 or less" sounds ordinary, but "or" also connects conditions. "Is at most 3" avoids that particular ambiguity. Translate the consequence for the reader: learning one consistent pattern is more useful than memorizing exceptions that happen to sound conversational.

Keep the focus on Sean revising the language, not presenting the first design as perfect. One concrete example is enough; do not list the entire grammar or the many retired spellings.

Lesson: fewer unfamiliar symbols do not automatically make a language easier to understand. Predictable structure matters too.

### 4. Being forgiving isn't the same as guessing — 170 words

Explain that the language was built to accept ordinary slips, such as capitalization differences or an unambiguous typo, and explain what it understood. When more than one meaning is plausible, it should ask for a correction rather than silently choose.

Use the actual audit finding that some lines marked as errors could still execute. Translate it into the user's experience: an editor cannot say an instruction is wrong and then quietly run it. This is a lesson about making the feedback trustworthy, not a technical account of how the parser was repaired.

The fix landed in November. Avoid suggesting that this remains current behavior or that a child reported it.

Lesson: helpful error handling needs consistent behavior behind the friendly wording. A kid should be able to connect an edit with its consequence.

### 5. Another way to write the same thing — 90 words

Briefly describe the blocks-style editor. Children can assemble the same instructions visually, then use text when they want. Both views edit the same saved script; blocks are not a separate, less capable language.

Do not claim a required progression from blocks to code, or that all children prefer one mode. The point is giving them another way in, with the game still providing the reason to experiment.

Transition from choosing how to edit a script to choosing where to try it.

### 6. The playground became part of the lessons — 210 words

Give this development enough space to feel like a discovery, not a feature checklist.

Sean created the playground so kids could experiment with scripts without having to build or open a full game first. Be precise: the playground still runs game behavior in a small scene; it is outside the full game-building workflow, not disconnected from games.

Describe the short cycle: edit a command, press Play, watch, change it again. Any tiny scene used to illustrate this should be explicitly illustrative unless taken from an existing verified widget.

Then explain the useful consequence Sean has confirmed: the same scripting widget could live inside learning units. A lesson could contain a working example that students could change and run, instead of only a screenshot or code listing. Units could become part of courses without building a second scripting experience from scratch.

Tie this to Sean's growing interest in helping homeschool parents in one sentence. Keep the focus on making practical, interactive lessons possible, rather than asserting educational outcomes or curriculum completeness.

Use current terminology: a unit contains chapters and sections; courses group units. Avoid reproducing the older plan's course/semester naming.

### 7. Closing: let the idea belong to the kid — 100 words

Return to the opening bottleneck. Sean began with a menu of behaviors he had to implement; now the work is giving kids the means to describe and try their own.

Land on a modest personal lesson: making a language approachable involved the editor, mistakes, examples, and experimentation just as much as the words themselves.

End with the child having room to make something Sean did not anticipate. Avoid a generic "coding is the future" conclusion, a list of lessons already covered, or a sales pitch.

A quiet link to the existing hands-on Splat Script post can invite readers to try it. Keep package extraction and open-source release history out of this 1,000-word version; they deserve space if covered later.

## Voice and pacing

Follow the blog's AGENTS.md: plain, conversational explanations, concrete examples, short setup sentences followed by the mechanism. Use first-person singular for Sean's decisions and work. Limit jokes to one or two natural observations about the expanding settings menu or software being confidently wrong. No invented dialogue, emotional turning points, late-night scenes, or stories about a particular child.

Use technical language only when it saves explanation. No ASTs, compiler caches, dependency inventories, or commit-by-commit tour. The dates establish the history for us; they are not the story's structure.

Keep the human thread visible: wanting to make things possible for kids, finding limitations in the design, revising it, and discovering a useful path into teaching. The homeschooling motivation is relevant; ADHD need not be repeated from the origin article unless Sean wants to connect it specifically to these design decisions.

## Presentation and Jekyll implementation

When drafting is requested, follow the existing HTML-post convention, with YAML front matter, paragraph markup, real h2 headings, and an excerpt break. Suggested slug: `what-i-learned-writing-a-scripting-language-for-kids`. Use the actual agreed publication date in the filename, front matter, and canonical URL.

Title: "What I Learned Writing a Scripting Language for Kids"

Suggested description: "Building Splat Script taught me about readable code, useful mistakes, and giving kids room to try ideas I couldn't anticipate."

Link the first mention of Splat Labs to https://splatlabs.games/ and Splat Script to https://splatscript.com/. Link the prior hands-on article using its local URL. No need to repeat the same link throughout.

Use only one short code example. No interactive embed is required for this reflective article: the existing introduction already provides several. A real screenshot showing blocks and code could be useful later, but is optional. Do not invent working controls or spend the article's space explaining an illustration.

Choose a featured image during drafting; either inspect the existing Splat Script feature image for suitable reuse or create a separate original visual if requested. No image generation or post changes are part of this planning task.

## Evidence and limits

Repository history was inspected in `/media/sean/work/www/chickensplat`:

- `953ce7042`, 2026-11-04: first committed Adventure scripting implementation; original presets explicitly invite kids to change an existing behavior.
- `69c856410`, 2026-11-04: character script editor with vocabulary, problems, and the play/edit cycle.
- `773f04740`, 2026-11-08: shared scripting and early interactive script widget.
- `6fc2b613e`, 2026-11-08: documented forgiving syntax and ambiguity handling.
- `cd054daa7`, 2026-11-08: Blocks view; text stays the saved representation.
- `3fe3a0520`, 2026-11-11: widget embedding.
- `plans/SPLAT-SCRIPT-ODDITIES.SCRATCH.md`, comparison section: wording decisions and the overloaded "or".
- `ad3dafd80` and merge `49e87dc7b`, 2026-11-18: fixes including red lines not executing.
- `plans/SPLAT-SCRIPT-ONE-TREE.SCRATCH.md`: audit consequences and agreement between tools.
- `plans/SPLAT-SCRIPT-ACADEMY.SCRATCH.md`, merged as `c2573fb39` on 2026-11-22: teaching structure and homeschool motivation.
- `apps/website/src/help/character-scripting/getting-started.md`: current syntax and mistake-handling rules; recheck examples when drafting.

Sean's direct account is the source for the original developer bottleneck and the playground-to-units connection. Commit dates establish when changes entered version control, not exact dates of inspiration or public launch. No evidence currently supports claims about learner outcomes, classroom trials, or a particular child's reaction. Do not invent a reason for choosing a new language over JavaScript or Lua.

## Draft acceptance checklist

- Approximately 1,000 words, with a complete opening, development, and ending.
- Opens on the developer's inability to anticipate every behavior a child might want.
- Contains specific lessons and revisions, not a product feature list or chronology.
- Briefly covers blocks and substantially explains the playground-to-units connection.
- Distinguishes hypothetical examples, historical bugs, and current behavior.
- Makes no unsupported claims about children learning faster or real user anecdotes.
- Uses current Splat Labs branding and unit/course terminology.
- Uses checked syntax, working local links, and the existing blog presentation.
- After implementation, verify the Jekyll build and desktop/mobile rendering with checks scoped to the changed source files. Do not publish or push as part of drafting.

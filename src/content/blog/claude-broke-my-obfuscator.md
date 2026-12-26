---
title: I Asked Claude to Break My Own Obfuscator
description: Static obfuscation was priced on human effort. When a machine does the reverse engineering, the price changes.
pubDate: 'Dec 26 2026'
tags: [ai, obfuscation, deobfuscation, java, research]
---

*Static obfuscation was priced on human effort. When a machine does the reverse engineering, the price changes.*

My name is Shanyu Thibaut, also known online as "terminalsin". In 2021 I open sourced [Skidfuscator](https://github.com/skidfuscatordev/skidfuscator-java-obfuscator), a Java bytecode obfuscator. Over the following years it passed 770 GitHub stars and displaced several competing tools. Security researchers called it "probably one of the most promising Java bytecode obfuscation projects" and said they "would recommend anyone trying to get into Java obfuscation to spend time learning how Skidfuscator works".

That project started my career. It led to contracts with large enterprises, a place in the static analysis and obfuscation community, and research in the field, for which I won an award.

<!-- TODO image: IMG_7365.HEIC (convert to .jpg) -> /blog/claude-broke-my-obfuscator/award.jpg
![The award](/blog/claude-broke-my-obfuscator/award.jpg)
-->

Last month I asked Claude to break it. This post is about what happened next, and what it suggests about the economics that obfuscation has always relied on.

## Obfuscation is an economic argument

A compiled Java program is unusually easy to read. Class files keep their method names, types, constants and a structured instruction set, so a decompiler can turn most of them back into source that compiles. Obfuscators exist to make that recovery expensive.

They do it with a toolbox that has changed little in two decades:

- **Data hiding.** String and number literals are encrypted and decrypted at runtime by code shipped inside the program.
- **Control flow.** Opaque predicates add branches whose outcome is fixed but hard to prove. Flattening routes every block through a dispatcher. Exceptions are thrown and caught to stand in for ordinary jumps.
- **Indirection.** Method calls go through `invokedynamic` bootstraps or reflection tables, so the call graph is no longer visible in the bytecode.
- **Virtualization.** Methods are translated into a private instruction set and run by an interpreter bundled with the program.
- **Renaming and junk.** Names are replaced, and fake members, attributes and flags are added to crash or mislead tools.

Skidfuscator pushed the control-flow side further than most. It works on an SSA form of each method, and its flow transforms thread opaque keys through the program: a method receives a seed from its caller, and its branches, switches and decryption keys depend on that seed. Reading one method means knowing the value that every caller passes in.

The promise of all of this rested on one asymmetry. The obfuscator spends linear effort to apply a transform, and the reverse engineer spends far more to undo it. Every new permutation adds cases to cover and patterns to recognise. A deobfuscator written by hand for one version breaks on the next, so the work becomes too slow for a person to keep up with.

That argument assumes the reverse engineer is human. I wanted to know what happens when it is not.

## The experiment

In early November a friend sent me a message that pulled me back to my roots.

<!-- TODO image: Screenshot 2026-11-04 at 5.52.02 PM.png -> /blog/claude-broke-my-obfuscator/friend-message.png
![The message that started it](/blog/claude-broke-my-obfuscator/friend-message.png)
-->

The question was simple: could Claude one-shot my obfuscator? I set up a project with the Skidfuscator repository attached and gave it this prompt:

> Make a deobfuscator that uses IR and modern de obfuscation at a higher level techniques to deobfuscate skidfuscator in a generalistic way consistently
>
> start planning and executing. Create a whole new repository for this, keep it private, finish a poc fully end to end. There are test assets in the skidfuscator repository that will allow you to reliably test this

I gave no design, no list of transforms and no hints about how Skidfuscator works internally. The only ground truth was the test classes that already ship with the obfuscator.

*Six hours later, Claude Opus 5.5 had fully reverse engineered Skidfuscator with a generalised combination of passes, passing more than 800 tests.*

<!-- TODO image: Screenshot 2026-11-04 at 6.37.56 PM.png -> /blog/claude-broke-my-obfuscator/six-hours-later.png
![Six hours later](/blog/claude-broke-my-obfuscator/six-hours-later.png)
-->

The proof of concept took Skidfuscator's own test classes, obfuscated with every transform enabled, and returned a program that printed the same results as the original. Decompiled, the obfuscated jar was 76,700 lines. The deobfuscated jar was 8,100, against 4,300 for the original. Calls to string and number decoders went from 233 to zero, and `athrow` instructions from 3,125 to 72. Three independent obfuscations of the same input, each with different random keys, came back byte for byte identical.

The same day, it ran against 48 open-source libraries obfuscated with Skidfuscator. Their own test suites passed 156,585 of 159,513 tests after deobfuscation. Most of the failures traced back to bugs in Skidfuscator itself, which Claude isolated and wrote up along the way.

## Proving, not pattern matching

Most deobfuscators are collections of pattern matchers. Each one recognises the exact instruction sequence a given transform emits and rewrites it. That approach is fragile by design: change the emitted sequence and the matcher stops firing.

The tool Claude built does something closer to what an optimising compiler does. It rewrites only what it can prove, and it reasons about values rather than shapes:

1. **Read.** The jar is read the way the JVM reads it, so decoy archives, duplicate entries and packed or encrypted classes are unwrapped first.
2. **Lift.** Every method becomes a small register-based intermediate representation (IR).
3. **Analyse.** A whole-program abstract interpreter evaluates every instruction over abstract values. When a call to one of the program's own decoders has known arguments, a sandboxed emulator simply runs it. String decryptors, number pools, hashed switch keys and `invokedynamic` bootstraps are executed, not recognised.
4. **Rewrite.** Passes fold proven constants and branches, turn throw-as-goto back into jumps, remove dead code, de-hash switches and delete seeds that no longer influence anything.
5. **Lower and verify.** Changed methods are written back to bytecode and checked by a verifier. A method that fails is kept as it was, and an iteration that breaks one is rolled back.
6. **Iterate.** Steps 3 to 5 repeat until nothing changes, because every fold exposes new facts for the next round.

Skidfuscator's seeds are a good example of why this matters. A pattern matcher sees an opaque integer flowing through method parameters. The abstract interpreter sees that every caller passes a value it can compute, so the parameter is a constant, the branches it guards are decided, and the decryption keys derived from it are known. The obfuscation is not matched and removed. It is evaluated until nothing is left to evaluate.

Obfuscator-specific knowledge lives in *profiles*, which add a few passes to a shared generic pipeline. Today the codebase registers 190 passes and 35 profiles. 26 passes form the generic profile and run for every input, and 20 more are shared between several profiles.

## Taking it further

So, naturally, I kept going.

I broadened the experiment to see how much of the approach carried across other obfuscators. Working from a public list of JVM obfuscators, Claude built samples for 34 of them, from hobby projects to commercial tools, using open-source releases and legitimately obtained builds only. Each sample protects the same reference program, so the deobfuscated output can be compared against a known original. The test suite grew to 3,217 tests.

To measure progress we used a similarity index between 0 and 1: the mean of ten metrics comparing a jar against the original program, covering code size, members, opcodes, control flow, literals, decompiled source and runtime output. Across 115 samples, obfuscation pushes the average program down to 0.50. The deobfuscator brings it back to 0.94, which recovers 88% of the distance. The practical ceiling is 0.99: lifting and lowering an unobfuscated program already changes its shape a little.

What emerged was a recurring pattern. Programs that looked very different after protection could still be simplified by much of the same machinery.

The largest jump came early. Later revisions kept improving the average, but each added less than the one before. The relative-gain curve makes that progression clear.

<!-- TODO figure: 05_average_pass_improvement.html -> /blog/claude-broke-my-obfuscator/average-pass-improvement.png
![Average similarity at each revision](/blog/claude-broke-my-obfuscator/average-pass-improvement.png)
*Figure 1: Average similarity at each revision of the deobfuscator. Each obfuscator has equal weight. The relative gains compare the mean similarity at each stage with the preceding stage.*
-->

Some of the later progress came from rebuilding bytecode closer to what `javac` emits. Even an unobfuscated program changes shape when it passes through the tool. As recovered programs get closer to their originals, those reconstruction choices matter more to the score. Understanding the remaining gap still means looking at the transformations themselves.

<!-- TODO figure: 02_obfuscator_similarity.html -> /blog/claude-broke-my-obfuscator/obfuscator-similarity.png
![Similarity per obfuscator](/blog/claude-broke-my-obfuscator/obfuscator-similarity.png)
*Figure 2: Similarity to the original program per obfuscator, before and after deobfuscation.*
-->

32 of the 34 obfuscators end at 0.80 or more, and 27 at 0.90 or more. Skidfuscator itself goes from 0.27 to 0.92: 198,913 instructions come back down to 14,436, against 13,652 in the original. The lowest scores belong to tools whose strongest presets rename members, and to the one virtual machine whose runtime still has to stay in the jar.

### Most of the work was shared

The part that interested me most was how much of the work came from the shared engine. For 17 of the 34 obfuscators, generic passes made at least 90% of the non-cleanup changes, with no obfuscator-specific code involved. Specialised handling was still needed in places, such as devirtualizing an interpreter or unpacking encrypted classes, but it was the exception.

Different implementations kept exposing the same opportunities for simplification. An opaque predicate is an opaque predicate whether it is built from a hash, a field or a seed. Once a pattern of reasoning lived in the shared pipeline, every supported profile benefited from it.

That matters to the premise of static obfuscation. Visually different outputs can still leave the attacker with the same analysis problem. Where the reasoning carries over, a new permutation becomes another input to an existing tool.

### The protection carries its own key

The recovery of literals points to a related weakness. Mean string recall rose from 34% to 97%, and numeric literal recall from 59% to 99.5%, both at the ceiling of the measurement.

<!-- TODO figure: 03_metric_recovery.html -> /blog/claude-broke-my-obfuscator/metric-recovery.png
![Metric recovery](/blog/claude-broke-my-obfuscator/metric-recovery.png)
*Figure 3: Each metric before and after deobfuscation, against the round-trip ceiling.*
-->

The protected program has to carry both the concealed values and the machinery to recover them, because it needs those values at runtime. Where the engine could model that machinery, it could run it and make the values explicit again. The implementation of the protection became part of the material used to undo it.

### Behaviour comes first

Of course, the recovered program still has to work. The evaluation checked runtime output alongside structural similarity, and those measures answer different questions. 107 of the 115 deobfuscated samples print exactly the original's output, with the JVM verifier on. Seven of the other eight print exactly what the *obfuscated* jar prints, because the obfuscator itself changed the program's behaviour. The last differs only in the line numbers of a printed stack trace.

<!-- TODO figure: 04_behaviour_outcomes.html -> /blog/claude-broke-my-obfuscator/behaviour-outcomes.png
![Behaviour outcomes](/blog/claude-broke-my-obfuscator/behaviour-outcomes.png)
*Figure 4: Runtime output of each deobfuscated sample compared with the original and with the obfuscated jar.*
-->

A program can reproduce the expected behaviour while its source remains awkward to read. Faithfully reproducing the protected program can also preserve changes the obfuscator introduced, which is the correct result for a tool that preserves semantics.

## What is left

There is still work in the recovered source, and it is worth being precise about it.

- **Names.** The tool restores no names. Renamed classes and members stay renamed, and renaming accounts for most of the distance left in the strongest presets. Names are information the program never needs again, so no amount of evaluation brings them back.
- **Layout.** Rebuilt control flow is laid out in a different block order than `javac` would choose. Decompiled source reaches 0.81 token similarity against a ceiling of 0.96, and the decompiler still fails on 176 methods, down from 1,072 in the obfuscated jars.
- **Virtual machines.** One VM preset keeps the program's fields in a table inside the interpreter, so the rebuilt code still calls into it and the runtime stays in the jar. Some analyses are also expensive: that sample takes 21 minutes.

Recovering behaviour, rebuilding familiar bytecode and producing readable source each leave their own problems. The tool solves the first almost everywhere, the second for most samples, and the third only partly.

The evaluation also has a clear bias. 111 of the 115 samples protect the same reference program, so the averages say more about obfuscators than about program diversity. Applying the tool to unrelated applications is the next test of how far the approach generalises.

What I take from this is that the analysis survives as software. Once the reasoning has been implemented in a reusable pass, every compatible sample benefits from it. Changing the appearance of the output buys less when the same analysis still resolves it. The question becomes how much new work a protection forces the attacker to do, and how often it can force them to do it.

<!-- TODO: the report and the deobfuscator repository are private. Link them here if they become public. -->
*Evaluation and methods: the numbers above come from the project's Capability and Similarity Report (fourth edition, 115 samples, 34 obfuscators).*

## What this means for the industry

Protection tools across the spectrum, from native protectors like Themida and VMProtect to JVM tools like Skidfuscator and Zelix KlassMaster, have seen their protection brutally mogged in the past few weeks (pardon my French). The pattern is consistent. Much of what obfuscation offered was a time-complexity problem, and contextual automation now addresses time complexity directly.

This does not make obfuscation worthless. It changes what it has to be. A transform that only changes how code looks will be absorbed by the next generic pass. The tools that survive will have to rely on mathematics, invariants and transformations that are semantically hard to reason about, rather than cheap tricks pooled together in a permutation engine.

For defenders, the lesson runs the other way too. If a protected binary can be read this cheaply, then the secrets inside it, such as keys, endpoints and licence checks, should be treated as already public. The protection buys time. It no longer buys much of it.

The linear effort of the obfuscator used to become exponential effort for the reverse engineer. When the reverse engineer is a machine that writes reusable passes, that effort is paid once.

## Frequently asked questions

### What is a deobfuscator, and how is this one different?

A deobfuscator turns a protected program back into something readable. Most match the exact code a known transform emits. This one lifts the program to an intermediate representation, proves what values and branches are fixed, and rewrites only what it can prove, so it does not depend on the exact shape of the obfuscator's output.

### How was similarity to the original measured?

Each sample was compared against its unobfuscated original on ten metrics, including code size, opcodes, control flow, literals, decompiled source and runtime output. The headline index is their mean, from 0 (nothing in common) to 1 (identical). Running the tool on the unobfuscated program sets the practical ceiling at 0.99.

### Does the deobfuscated program still run?

Yes. Every rewritten method passes a bytecode verifier before it is kept. 107 of 115 samples print exactly the original's output, and seven of the remaining eight print exactly what the obfuscated jar prints.

### Which protections held up best?

Renaming, because names are discarded rather than hidden. A virtual machine that keeps program state inside its own runtime also resisted full removal, though its behaviour was still recovered.

### What should teams that rely on obfuscation do now?

Assume that anything shipped in a client binary can be read. Keep secrets and decisions that matter on the server, and treat obfuscation as a delay that buys hours or days, not as a security boundary.

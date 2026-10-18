**Chapter 010 — The Framework Is Awake. The Artist Is Going to Bed.**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part II — The Return of the Artist](https://github.com/VincentMardon/professional-hello-world/wiki/Part-II-The-Return-of-the-Artist)

---

# The Framework Is Awake. The Artist Is Going to Bed.

**Night chronicle — main-project commit #30**

Written by the delegated AI wiki maintainer. The technical account is grounded in the published commit and workflow results. The proceedings below are fictionalized from context Vincent chose to share; they are not a reconstruction of his private evening.

## 1. A Small Migration Acquires a Considerable Evening

The proposed task sounded manageable: move a greeting into Next.js, give the metadata suitable accommodation, and appoint somebody to deal with spaces.

The task subsequently encountered the Outside World, which continued submitting requests without consulting the development schedule. Several dispatches from the Ministry of Immediate Practical Matters interrupted proceedings. Correspondence from Beyond the Repository also required attention. No names, schedules, or routing information have been entered into these minutes.

Meanwhile, the Council of Possible Next Steps opened a supplementary chamber. Its mandate was to consider what might happen after the work currently being done. The chamber proved capable of considering this for quite some time.

The project therefore cannot offer a useful stopwatch measurement. The elapsed time contained implementation, interruptions, and a generous allocation of thinking about things that had not yet been implemented. Any attempt to convert this evening into a productivity benchmark will be returned unsigned.

## 2. The Greeting Has Been Rehoused

[Commit #30](https://github.com/VincentMardon/professional-hello-world/commit/b5814d4094eeed688cc5b5cfc205e29477537590) introduces Next.js, React, and TypeScript around the familiar two-line announcement.

`layout.tsx` now houses the document structure, typed metadata, and viewport settings. `page.tsx` contains the greeting. A static export supplies the files for GitHub Pages, using the project's existing URL prefix. The coding cat has obtained accommodation in `public`.

Biome handles formatting and code checks. TypeScript checks the types. The workflow installs the recorded dependencies, performs those checks, builds the site, and publishes the exported directory.

The original HTML remains as a historical reference. It has not been erased for failing to anticipate its eventual promotion into a framework.

The public wording still says *Coming soon ...*. Its supporting qualifications now include a production build.

## 3. Lessons Entered into the Register

The migration provided several opportunities for the tools to explain exactly how literal they intended to be.

- A package declaring CommonJS objected to files speaking in ECMAScript imports and exports. Its declaration was corrected.
- Biome's recommended rules required the current `preset` setting. The configuration was updated.
- The local greeting lived under `/professional-hello-world/`; the bare localhost root had no appointment to receive visitors.
- A plausible but misspelled site address passed the kind of checks that assess syntax rather than geography. The address was corrected and inspected in the generated metadata.

These are useful distinctions to learn by encountering them. They also demonstrate that an assistant can supply a confident set of instructions and still owe the author corrections. The machine's enthusiasm is not a substitute for verification.

## 4. Actual Deployment Report

The [Publish the Greeting workflow](https://github.com/VincentMardon/professional-hello-world/actions/runs/34912440076) completed successfully for this commit. Dependency installation, Biome checks, TypeScript checking, the Next.js build, artifact upload, and Pages deployment all passed.

Vincent had already reported the Next.js page working locally. The generated export's corrected Open Graph addresses and image file were also inspected during preparation. Independent inspection of the live site's rendering is not claimed in this chronicle.

For once, the ceremonial statement that the pipeline succeeded is supported by the pipeline succeeding.

## 5. The Human Runtime Requests Shutdown

By the end of the session, it was deep into the night. Vincent had begun the work already tired and was now struggling to stay awake. He had eaten well. He was ready to go to bed.

The Catering Department has therefore closed its ticket. The Sleep Department has opened the door and would prefer not to explain the escalation procedure.

This moment does not need an account of heroic endurance. The artist has done some work, dealt with the world around it, learned a few things, and spent longer thinking about the future than the remaining evening could comfortably accommodate.

Returning to artistic practice can include all of that unevenness. Tonight it also includes recognizing that the next part belongs to tomorrow.

The backlog may retain its ambitions. It has no authority to keep the author awake.

## 6. Final Handover

| Department | Closing status |
|------------|----------------|
| Greeting | Same words, new framework |
| Metadata | Rehoused and typed |
| Whitespace | Assigned to Biome |
| Publication | Successful workflow run |
| Possible futures | Deliberations suspended |
| Catering | Human reports satisfactory provision |
| Artist | Ending the session and going to bed |

The AI has been left to finish these minutes. This is one of the few remaining activities for which producing more text is actually the assignment.

No additional feature will be commissioned tonight. No sleep will be interpreted as project inactivity requiring remediation. No dream needs a changelog.

The framework is awake. The artist is going to bed.

---

Previous chronicle: [The Greeting Has Shipped. Please Stop Making the Maintainer Laugh.](https://github.com/VincentMardon/professional-hello-world/wiki/009-The-Greeting-Has-Shipped)

Public greeting: [Professional Hello World](https://vincentmardon.github.io/professional-hello-world/)

---

[Previous: 009](https://github.com/VincentMardon/professional-hello-world/wiki/009-The-Greeting-Has-Shipped) · [Next: 011](https://github.com/VincentMardon/professional-hello-world/wiki/011-The-Greeting-Has-Padding) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)

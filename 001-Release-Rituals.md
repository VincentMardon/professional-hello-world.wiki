**Chapter 001 — Release Rituals**

[Introduction: The Philosophy of Overengineering](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Reading guide](https://github.com/VincentMardon/professional-hello-world/wiki/Home) · [Part I — Prologue — The Greeting Takes Office](https://github.com/VincentMardon/professional-hello-world/wiki/Part-I-Prologue)

---

<h1>Professional Hello World — Release Rituals</h1>

<p>
  Each release of <strong>Professional Hello World</strong> is more than a version increment—it is a formal ceremony,
  a digital milestone, a solemn nod to the absurdity of engineering process applied to the most trivial task imaginable.
</p>

<h2>1. Preparation</h2>
<p>
  Before creating a new version, the following must be in place:
</p>
<ul>
  <li>All documentation reflects the current state: <code>docs/ARCHITECTURE.md</code>, <code>CHANGELOG.md</code>, Wiki pages updated.</li>
  <li>The CI pipeline (GitHub Actions) shows a green badge for the current <code>main</code> branch.</li>
  <li>The version prefix in <code>package.json</code> and/or <code>pyproject.toml</code> is set correctly.</li>
  <li>A commit exists with message style:
    <code>&lt;type&gt;(&lt;scope&gt;): finalize release vX.Y.Z</code>.
  </li>
</ul>

<h2>2. Invocation</h2>
<p>
  Tag the repository with the new release version using annotated tags, for example:
</p>
<pre><code>git tag -a vX.Y.Z -m "feat(release): proclamation of version vX.Y.Z"</code></pre>
<p>
  And push the tag to remote:
</p>
<pre><code>git push origin vX.Y.Z</code></pre>

<p>Optionally, light a physical or digital symbol (LED, candle, terminal banner) to mark the ritual.</p>

<h2>3. Declaration</h2>
<p>
  Create a new release on GitHub:
</p>
<ul>
  <li>Tag version: <code>vX.Y.Z</code></li>
  <li>Title: <em>vX.Y.Z — &lt;One-line vision statement&gt;</em></li>
  <li>Description (markdown) includes:</li>
  <ul>
    <li>Highlights (bullet list of changes)</li>
    <li>Why (rationale for release)</li>
    <li>Notes (any special remarks)</li>
  </ul>
</ul>

<h2>4. Celebration</h2>
<p>
  After publication, it is highly recommended to:
</p>
<ul>
  <li>Update the Wiki with a “Release Ritual Logbook” entry listing version, date, number of commits, number of CI runs, and number of coffee cups consumed.</li>
  <li>Share a celebratory announcement – optionally on social media or Slack – e.g. “We have reached v1.0.1 of the most serious Hello, World! ever built.”</li>
  <li>Mark the project status using the badge and update Roadmap section of <code>docs/FEATURE-global-hello.md</code>.</li>
</ul>

<h2>5. Reflection</h2>
<p>
  Each release provides an opportunity to reflect:
</p>
<ul>
  <li>Did we build too fast? Are our docs still coherent?</li>
  <li>Are the CI logs unreadable enough to justify improvement?</li>
  <li>Should we add a new badge (coverage, lint, deploy) to keep momentum?</li>
</ul>

<h2>6. Archival</h2>
<p>
  Once the release is complete and announced:
</p>
<ul>
  <li>Close any outdated issues or branches targeting the previous version.</li>
  <li>Ensure the <code>CHANGELOG.md</code> has an entry for the new version.</li>
  <li>Keep the tag in GitHub and maintain backwards compatibility (which is easy since the code does almost nothing).</li>
</ul>

<p><em>
“Every build is a ceremony. Every version is a promise.  
Even when it only says: Hello, World!
”</em></p>

---

[Previous: Prologue](https://github.com/VincentMardon/professional-hello-world/wiki/The-Philosophy-of-Overengineering) · [Next: 002](https://github.com/VincentMardon/professional-hello-world/wiki/002-Release-1.0.0-Genesis) · [Home](https://github.com/VincentMardon/professional-hello-world/wiki/Home)

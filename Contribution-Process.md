<h1>Professional Hello World — Contribution Process</h1>

<p>
  This page describes how to contribute to the
  <strong>Professional Hello World</strong> initiative in a way that is consistent
  with its deliberately over-engineered and slightly satirical nature.
  Even though the feature set is intentionally minimal, the contribution workflow
  should remain <em>professionally disproportionate</em>.
</p>

<h2>1. Principles</h2>
<ul>
  <li><strong>Clarity over speed</strong> — take the time to explain why you did something.</li>
  <li><strong>Documentation first</strong> — code without context will be treated as suspicious.</li>
  <li><strong>Satire-aware</strong> — remember that the project makes fun of excess, but still values quality.</li>
</ul>

<h2>2. Fork &amp; Clone</h2>
<ol>
  <li>Fork the repository on GitHub: this preserves the public, open spirit.</li>
  <li>Clone your fork locally:
    <pre><code>git clone https://github.com/&lt;your-username&gt;/professional-hello-world.git</code></pre>
  </li>
  <li>Set the original repository as <code>upstream</code> (optional but recommended):
    <pre><code>git remote add upstream https://github.com/VincentMardon/professional-hello-world.git</code></pre>
  </li>
</ol>

<h2>3. Commit Message Format</h2>
<p>
  We follow a variant of <a href="https://www.conventionalcommits.org/en/v1.0.0/">Conventional Commits</a>
  adapted to the project’s tone.
</p>

<pre><code>&lt;type&gt;(&lt;scope&gt;): &lt;summary&gt;

Rationale:
- why this change exists

Changes:
- what was modified

Impact:
- effect on users / docs / CI
</code></pre>

<p>Examples:</p>
<pre><code>docs(readme): display actual CI workflow badge

Rationale:
- Make the real pipeline status visible.

Changes:
- Added GitHub Actions badge to README.

Impact:
- Faster assessment of repo health.
</code></pre>

<pre><code>ci(github): add placeholder step for future tests

Rationale:
- Prepare CI for upcoming backend/frontend jobs.

Changes:
- Updated .github/workflows/ci.yml.

Impact:
- None for users, CI now extensible.
</code></pre>

<h2>4. Branching</h2>
<p>
  There is no strict GitFlow enforced yet, but we recommend:
</p>
<ul>
  <li><code>main</code> — always in a presentable state (CI passing)</li>
  <li><code>feature/&lt;name&gt;</code> — for new capabilities (e.g. <code>feature/global-hello-session</code>)</li>
  <li><code>docs/&lt;name&gt;</code> — for documentation-only changes</li>
</ul>

<h2>5. Pull Requests</h2>
<p>
  When opening a PR, please include:
</p>
<ul>
  <li>a short description of the change,</li>
  <li>a note on whether CI passes,</li>
  <li>a link to any relevant wiki or <code>docs/</code> file you updated,</li>
  <li>and, if possible, a humorous remark confirming that you know this is all extremely over the top.</li>
</ul>

<h2>6. Code Style &amp; Tooling</h2>
<p>
  As the project grows, the following tools may be enforced:
</p>
<ul>
  <li><strong>ESLint / Prettier</strong> for the frontend</li>
  <li><strong>Black / isort</strong> for the backend</li>
  <li><strong>Commitlint</strong> for commit messages</li>
</ul>
<p>
  Contributors are encouraged to run linters locally before pushing, even if the change only adds
  “Hello, World!” in a different place.
</p>

<h2>7. Non-Functional Requirements for Contributions</h2>
<ul>
  <li>Every new feature should be at least <em>partially</em> documented in <code>docs/</code> or the Wiki.</li>
  <li>Every change to the CI should explain why the pipeline must look more serious.</li>
  <li>Every visual change should aim for elegance, even for a single word.</li>
</ul>

<h2>8. Tone Guidelines</h2>
<p>
  This project mixes real engineering with playful exaggeration.
  Contributions that keep this balance are highly appreciated:
</p>
<ul>
  <li>Do: “Expose metrics endpoint for hello throughput.”</li>
  <li>Do: “Add dashboard for documenting community greetings.”</li>
  <li>Don’t: “Rewrite entire stack to say hi in 3ms.” (unless it’s funny)</li>
</ul>

<h2>9. Conclusion</h2>
<p>
  By contributing, you accept the core philosophy of <strong>Professional Hello World</strong>:
  <em>no code is too small to deserve CI, docs, and a public announcement.</em>
</p>
<p>
  Thank you for helping us make greeting the world a more bureaucratically satisfying experience.
</p>

<html><head></head><body><h1>Git, GitHub, and Software Development Practices</h1>
<h2>Table of Contents</h2>
<ol>
<li><a href="">Git and GitHub</a></li>
<li><a href="">GitHub Repository Features</a></li>
<li><a href="">Git Branching Strategies</a>
<ul>
<li><a href="">Git Flow</a></li>
<li><a href="">GitHub Flow</a></li>
<li><a href="">GitLab Flow</a></li>
<li><a href="">Environment Branching</a></li>
<li><a href="">Trunk-Based Development</a></li>
<li><a href="">Release Branching</a></li>
<li><a href="">Feature Branching</a></li>
<li><a href="">Forking Workflow</a></li>
</ul>
</li>
<li><a href="">Test-Driven Development vs Behaviour-Driven Development</a></li>
<li><a href="">Reflections</a></li>
<li><a href="">References</a></li>
</ol>
<hr>
<h2>1. Git and GitHub</h2>
<p>Before understanding GitHub, it helps to first understand Git. <strong>Git</strong> is a version control system that allows developers to track changes to their code over time and collaborate on projects by maintaining different versions of a codebase.</p>
<p><strong>GitHub</strong> builds on Git by providing a cloud-based, user-friendly web interface that extends its collaboration capabilities. Developers can create or clone repositories on GitHub and use Git commands to push or pull code as changes are made by themselves or their teammates.</p>
<hr>
<h2>2. GitHub Repository Features</h2>
<p>A repository (or <strong>repo</strong>) is the core unit of a GitHub project. It has several built-in features, each serving a distinct purpose:</p>

Feature | Purpose
-- | --
Wikis | Documentation hub. Think of it as an extended README covering not just what the project does, but also the technical decisions made during development.
Issues | Tracks ideas, bugs, feedback, and tasks. More structured and task-oriented than Discussions.
Discussions | A forum-like space for Q&As, announcements, and general conversation about the project.
Pages | Hosts and publishes a public-facing website directly from the repo using HTML, CSS, and JavaScript files.

</body></html>

### Gists

**Gists** are a lightweight alternative to full repositories. They are designed for sharing small code snippets and support forking, cloning, and version control. However, Gists are **not** appropriate for sharing sensitive or confidential content such as scripts, configuration files, passwords, secrets, or API keys.

---

## 3. Git Branching Strategies

Branches allow developers to work on code in isolation before merging changes back into a shared codebase. Several branching strategies exist, each suited to different team sizes, project complexities, and release cycles. The right choice depends on your context. There is no universal answer.

### Git Flow

Git Flow uses five branch types: `main`, `develop`, `feature/*`, `release/*`, and `hotfix/*`.

- `main` holds production-ready code
- `develop` is the integration branch for ongoing development
- `feature/*` branches off `develop` for individual features, and merges back when complete
- `release/*` branches off `develop` to prepare a production release, allowing final testing and minor fixes
- `hotfix/*` branches off `main` to patch production issues

**Reflection:** During my internship at DEFEND, we used Git Flow. It does a good job of protecting the main branch, but it can be challenging for teams that are not yet comfortable with Git, particularly around resolving merge conflicts without proper CI/CD pipelines in place. For a solo 6-week project in phase 2, the `develop` branch layer may also be more overhead than it's worth.

---

### GitHub Flow

GitHub Flow is minimal, using only two branch types: `main` and `feature/*`. Feature branches are created from main and merged back once complete.

**Reflection:** Looking back, this is the approach I was naturally using when I first started pushing to GitHub, without being aware it had a name. It is simple and approachable, but the main branch is less protected. One way to improve this would be to introduce a testing branch between `feature/*` and `main`.

---

### GitLab Flow

GitLab Flow uses a production branch alongside an environment-based branching model, making it a good fit for projects with CI/CD pipelines already in place.

**Reflection:** This strategy could be an opportunity to deepen my CI/CD knowledge, but it carries a real risk of being time-consuming to set up. If I were to consider it, the project scope would need to be kept simple enough that the complexity of the strategy itself remains the focus and not the features.

---

### Environment Branching

This strategy maintains separate branches for different environments: development, testing, staging, and production.

**Reflection:** This does not suit a solo project. The overhead of managing separate environment branches makes the most sense in larger teams with distinct deployment environments.

---

### Trunk-Based Development

Trunk-based development uses a single `main` branch. Developers commit small, tested, and incremental changes directly and frequently. For this to work well, a solid automated testing setup and familiarity with CI/CD tools are essential.

**Reflection:** This strategy is often recommended for teams practising test-driven development. It is worth considering for Phase 2, as it encourages a disciplined, test-first approach to building features.

---

### Release Branching

A `release` branch is created from `main` and used for updates, fixes, and deployments. The `main` branch, in turn, holds development work and features feeding into the release branch.

**Reflection:** This strategy does not align well with my Phase 2 goals, as it is not oriented around testing or CI/CD workflows.

---

### Feature Branching

Feature branches are created from `main` for each individual feature. Code must be tested within the feature branch before merging back. This is similar to GitHub Flow but with a stronger emphasis on testing within the branch.

**Reflection:** This could work for Phase 2 with the addition of a testing branch. However, I am still uncertain how to structure a test-driven development workflow within this strategy, which is something worth researching further.

---

### Forking Workflow

In this approach, developers fork an existing open-source repository, implement a feature or bug fix in the fork, and submit a pull request back to the original repository.

**Reflection:** This does not apply to my Phase 2 project, which will be a new repository rather than a contribution to an existing one.

---

## 4. Test-Driven Development vs Behaviour-Driven Development

While reviewing Git branching strategies and thinking about how to incorporate testing into Phase 2, I started exploring two prominent development methodologies.

### Test-Driven Development (TDD)

TDD follows a strict cycle: write a **unit test** first (a test that checks a single function in isolation), run it to confirm it fails, then write just enough code to make it pass. Repeating this cycle incrementally builds out the entire project. TDD gives you precise failure information and tells you exactly which function broke and why.

### Behaviour-Driven Development (BDD)

BDD uses **behavioural tests** written in plain English, describing a specific requirement in terms of its context, the triggering event, and the expected outcome. This makes tests readable to non-technical stakeholders as well as developers. BDD testing tools like **Cucumber** use `.feature` files to capture these scenarios. Unlike TDD, BDD tests can be written before, during, or after development. When a test fails, BDD indicates that something is wrong with a behaviour, but does not pinpoint the exact line of code responsible.

### Key Difference

| | TDD | BDD |
|---|---|---|
| **Test type** | Unit tests | Behavioural tests |
| **When tests are written** | Always before code | Before, during, or after |
| **Failure feedback** | Precise: points to the failing function | High-level: indicates a broken behaviour |
| **Audience** | Developers | Developers and non-technical stakeholders |

---

## 5. Reflections

The Git Flow branching strategy was the most thought-provoking part of this module. It raised a question that stayed with me: why isn't there a dedicated testing branch? That question led me to realise I had spent most of my university years focused on learning languages and frameworks, without giving much thought to how my code holds up under testing.

That changed during my master's programme, where a course on maintainable code introduced me to concepts like Clean Code, SOLID principles, code smells, refactoring, and test-driven development. It shifted how I think about software developmen, from ticking off tools and technologies to thinking more carefully about quality, structure, and testability.

Coming back to these topics now, I also recognise that I never had practical experience with TDD. Discovering BDD while researching TDD added another layer to this. There is clearly a broader ecosystem of development methodologies worth understanding before deciding on an approach for Phase 2.

Choosing a branching strategy for Phase 2 still feels unresolved. Each option has trade-offs and the right answer likely depends on how testing fits into the workflow. That is the thread I want to pull on next.

---

## 6. References

| # | Source | Description |
|---|---|---|
| 1 | [Introduction to GitHub](https://learn.microsoft.com/en-us/training/modules/introduction-to-github/) | Module covering GitHub fundamentals including repositories, Gists, and Git Flow |
| 2 | [The Ultimate Guide to Git Branching Strategies](https://blog.prateekjain.dev/the-ultimate-guide-to-git-branching-strategies-6324f1aceac2) | Overview and comparison of multiple Git branching strategies |
| 3 | [Test Driven Development](https://www.youtube.com/watch?v=H4Hf3pji7Fw) | Video introduction to TDD concepts and practices |
| 4 | [Behavior Driven Development](https://www.youtube.com/watch?v=VS6EEUVZGLE) | Video introduction to BDD concepts and practices |
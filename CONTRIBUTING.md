# Contribution Guidelines

This contribution process applies to the SteveTheKiller fork. The original project's guidance is retained below for technical and licensing requirements. Its invitations to contribute refer to upstream and do not replace this fork's approval process.

I handle most development myself. Bug reports and feature requests help me decide what to work on, but opening an issue does not assign the implementation to its author.

## Before you start

Search the existing issues first. Put feature requests in an issue and explain the problem, the intended workflow, and why the current behavior falls short. Wait for me to approve the scope and invite implementation before starting feature work or opening a feature PR.

The same approval is required for architectural changes, new dependencies, substantial UI rewrites, changes to data preservation or compatibility, and work intended for a future milestone. A draft PR is still a PR; please discuss the proposal first.

You do not need advance permission for:

- A focused bug fix that preserves the intended behavior
- A regression test
- Translation work
- A documentation correction
- A small theme, layout, or accessibility fix that preserves the established design

If a small fix grows into a redesign, pause and discuss the larger change in an issue. Unrequested features, speculative rewrites, and large chains of dependent PRs may be declined without a full code review. Approval to work on an issue does not guarantee that a PR will be merged.

## Keep changes focused

Address one coherent problem per PR. Keep unrelated formatting, cleanup, file moves, dependency updates, and refactoring separate.

Preserve behavior outside the approved scope. Reuse the existing architecture, controls, styles, spacing, and resources. Explain the specific problem before changing an established design or a boundary between components.

Do not bump versions, change release dates, prepare packages, or rewrite release notes unless the contribution is specifically approved release work. Ask which branch to target before starting an approved feature.

## Testing

Follow the repository's build and test instructions. Add a focused regression test for a reproducible bug when there is a useful test boundary.

Test the actual workflow affected by the change. A successful build alone does not prove that a UI, save path, installer, or hardware interaction works. For visible changes, check keyboard and mouse use, supported themes, scaling, and narrow windows where applicable. Include before-and-after images when they help explain the change.

State which checks passed and which paths you could not test. Use fabricated or safely redacted fixtures, and keep private data and credentials out of issues, logs, and test files.

Translation-only and documentation-only changes do not need a full application build unless they affect generated files or runtime behavior. Preserve resource keys and format placeholders, and follow the repository's translation guide when one exists.

## Dependencies and data safety

Discuss new or replacement dependencies before adding them. Explain why they are needed, their license, maintenance status, platform support, size, native requirements, and security or update impact.

Do not suppress vulnerability warnings or weaken validation to make a sample pass. Preserve existing files and user data when an operation fails, and explain any compatibility or data-loss risk.

## Pull request descriptions

Include:

- The problem and the related issue
- What changed and why
- How you verified it
- Images or small sample files when relevant
- Known limitations and untested behavior
- The approval for feature work or other substantial changes

Avoid automatic issue-closing keywords in PR descriptions and commits. Bug reports stay open for reporter confirmation when practical.

Be prepared to revise an approved contribution after review. Contributions must be compatible with the repository's existing license; these guidelines do not change that license.

## Upstream guidance


## New entry format

* Use the following format: \[LIBRARY\]\(LINK\) - DESCRIPTION
* The link should be the name of the package or project
* Keep descriptions concise, clear and simple
* New categories, or improvements to the existing ones are also welcome

## Pull requests workflow

* **Submit one link per pull request.** If you want to add several links, create a PR for each one, unless all of the proposed projects belong to the same category. Pull requests should have a meaningful project description, why do you want to add it to the list and any other relevant information. This will help maintainers with the review process.
* **Include a link to the added project in the PR description.** This will greatly improve email messages received by everyone watching this repository.

## Quality standard

To stay on the list, projects should follow these quality standards:

* Generally useful to the community
* Actively maintained (even if that just means acknowledging open issues when they arise)
* Stable
* Documented
* Tests

## Research projects

If you are to include a research or academic project, please use the `**[Research]**` tag.

## Proprietary/commercial software notice

We have additional requirements for proprietary and commercial projects:

* Publicly available community forum or other place for discussions and support
* At least 1 year on the market
* Free trial or preview
* You should add `**[$]**` tag to the end of the description block (in bold)
* If project is proprietary but still free to use, instead if `**[$]**` tag, please add `**[Proprietary]**` and `**[Free]**` tags.
* If project has free for OSS version, please add `**[Free for OSS]**` tag to the end of the description (in bold)

Thanks to all [contributors](https://github.com/quozd/awesome-dotnet/graphs/contributors), you're awesome and wouldn't be possible without you!

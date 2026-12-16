---
name: generate-project-docs
description: >
  Create or refresh human-readable READMEs, onboarding guides, architecture notes
  and runbooks from repository evidence. Use for project documentation covering
  local setup, configuration, deployment or maintenance. Use generate-agents-md
  for coding agent instructions in AGENTS.md.
compatibility: Requires read access to relevant repository files and write access for in-place updates.
license: MIT
metadata:
  author: Enterwell
  version: "1.0.0"
---

# Generate project documentation

Write for the people who develop, run or maintain the project. Respect the
requested audience, component, language and output format. For a review-only
request, report gaps and proposed corrections without editing files.

## Find where the guidance belongs

- Read the root and component READMEs, contributing guides, docs navigation,
  decision records and runbooks that cover the requested scope. Follow local
  instructions and match the target document's language, terminology, layout
  and link style. For new pages, follow nearby docs or the user's language.
- Identify the languages, runtimes and package boundaries from manifests,
  lockfiles, build targets and source entry points. Check which conventions and
  commands apply at the root and which apply only to a component.
- Find the maintained home for each topic. Update it in place and link to it
  from other relevant pages. If no docs exist, start with a concise README.
  Add a separate guide only when warranted and link it from the usual entry point.
  For generated pages, edit the source and follow its regeneration instructions.

## Document what the repository supports

Choose the topics that serve the request. Link key claims and procedures to
the files that establish them. Use paths relative to the document unless the
documentation system has its own source-link convention.

- **Architecture.** Explain the project's purpose and trace a representative
  request, job or data flow from its entry point through the main components.
  Cite decisions for design rationale. Directory names alone cannot establish it.
- **Local setup.** Give prerequisites, dependencies, services, setup and start
  commands in order, with the working directory and a way to confirm success.
  Check task definitions and CI for exact commands and version constraints.
- **Configuration.** Check example files against loaders and validation rules.
  Explain what each setting controls and when it is required. List safe defaults
  and use placeholders for sensitive values. Skip private environment files.
  Never copy credentials, tokens or private endpoints, even from examples or logs.
- **Deployment.** Trace triggers, artifacts, targets and approval steps through
  release workflows and infrastructure definitions. A build or published image
  alone does not establish a deployment. Include health checks and rollback only
  where supported.
- **Maintenance.** Cover relevant tests, upgrades, migrations, regeneration or
  troubleshooting. Point to existing procedures and call out prerequisites,
  destructive effects and recovery steps where known.

When sources disagree, check the version, environment and component before
correcting stale text. Change only the affected passages. Preserve human
explanations, historical decisions and unrelated edits. If a material gap
remains, state what needs verification and where the evidence ends. Leave out
speculative commands and empty sections.

## Check the result

Walk through the instructions from the stated starting directory. Check links
and anchors, and run available safe local documentation checks. Do not deploy,
change data or contact live services to validate a guide.

Review the diff for sensitive values, lost context and repeated instructions.
With unchanged evidence, a repeat run should leave accurate sections and links
untouched. Report the pages changed, checks performed or skipped and unresolved
questions.

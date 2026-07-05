# Project Integration Template

Use this reference only when adapting the Alibaba ICBU publishing skill to a local repository that already contains product data, image maps, upload templates, or workbook-generation scripts.

## First Read

Before writing new scripts, inspect the local project for:

- existing Alibaba upload generators
- verified import-success templates
- category plans or keyword plans
- image source maps
- company profile blocks
- previous import error notes
- output directory conventions

## Prefer Existing Automation

Patch existing generators when they already encode:

- row generation
- title and keyword patterns
- tiered price logic
- lead-time tiers
- company copy
- image-group separation
- upload-order naming

Create a new script only when no reusable local pattern exists.

## Local Configuration

If project-specific behavior is needed, keep it in local config files rather than the public skill, for example:

- supplier categories
- target countries
- pricing defaults
- MOQ defaults
- freight templates
- image URL pools
- verified workbook paths

Do not hard-code private absolute paths, customer names, credentials, phone numbers, emails, or internal document names into a public skill.

## Delivery Shape

When the user asks for direct upload, usually deliver:

- ordered `.xlsx` files
- a short upload-order note
- row counts
- category names
- known import risks
- post-upload checks

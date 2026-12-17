# Module 2.10 — Help Center & Knowledge Management

**Status:** In progress  
**Platform:** Zendesk Help Center / Knowledge Base  
**Project area:** `zendesk/module-2.10-knowledge-management/`

## Objective

Build and document a customer-facing crypto-wallet knowledge base, including its information architecture and a first help article. The exercise also explores article-level HTML customisation to improve the customer reading experience.

## Work completed so far

### 1. Knowledge base information architecture

Created the category **Crypto Wallet Support** with four sections:

1. Wallet Setup & Recovery
2. Transactions & Deposits
3. Security & Scam Prevention
4. Troubleshooting & Technical Issues

All four sections were created under the category, with language set to English (US). Article ordering and subsection ordering were set to **Manually**.

### 2. First knowledge base article — draft in progress

- **Title:** How to Create a New Crypto Wallet
- **Category:** Crypto Wallet Support
- **Section:** Wallet Setup & Recovery
- **Author shown in editor:** Sameeya Ranjan
- **Visibility selected:** Everyone
- **Management permissions selected:** Administrators

The article content covers an introduction, preparation, wallet installation, wallet creation, recovery-phrase safety, wallet verification, common mistakes, FAQs and further help.

**Security principle included:** Support staff must never ask customers to disclose recovery phrases, private keys or passwords.

### 3. HTML-based FAQ interaction

An HTML `<details>` / `<summary>` pattern was added through the article editor's HTML mode to make FAQ answers expandable and collapsible. The preview showed the FAQ controls rendering and an answer expanding.

This demonstrates article-content customisation using HTML. It should not be described as full Zendesk theme development.

## Current status and next actions

- [x] Create the knowledge base category and four sections.
- [x] Prepare the first article content.
- [x] Add expandable FAQ markup and confirm it renders in preview.
- [ ] Confirm all FAQ items expand and collapse correctly.
- [ ] Save the article as a draft and confirm the saved state.
- [ ] Review article labels/tags, comments, promotion and attachments settings.
- [ ] Review the complete article preview and capture final evidence.
- [ ] Publish only after the review and explicit confirmation.
- [ ] Continue the remaining Module 2.10 lessons and assessment.

The article is **not recorded as published**. Its final saved state still needs confirmation.

## Evidence

Upload screenshots and recordings to the `screenshots/` folder in this directory.

Suggested filenames:

| Filename | Evidence |
|---|---|
| `KM-01_Article-Editor-Walkthrough.mov` | Screen recording of the article editor |
| `KM-02_Article-Editor-and-Settings.png` | Main editor and right-side settings |
| `KM-03_Article-Preview.png` | Article preview (do not label as published unless it is published) |
| `KM-04_HTML-Collapsible-FAQ-Preview.png` | Expandable FAQ rendering |
| `KM-05_Knowledge-Base-Category-and-Sections.png` | Category and four-section structure |

Use only filenames that match the actual evidence captured. Do not imply publication or functionality that has not been verified.

## Detailed findings

See [findings.md](findings.md) for the configuration record, observations, security considerations and outstanding verification.

## Learning outcomes to demonstrate

- Organising a customer-facing knowledge base with categories and sections.
- Structuring support content for discoverability and self-service.
- Writing clear wallet setup and recovery guidance.
- Applying basic HTML content customisation in a Help Center article.
- Recognising security-sensitive information that support teams must never request.
- Validating article visibility and publication state before release.

## Scope and evidence standard

This is a practical learning project in a Zendesk environment. Document only configurations actually made and results actually observed. Distinguish between configured, previewed, saved, tested and published states.

# Module 2.10 — Help Center & Knowledge Management

**Status:** Completed — final consolidation assessment passed 4/4  
**Platform:** Zendesk Help Center / Knowledge Base  
**Project area:** `zendesk/module-2.10-knowledge-management/`

## Objective

Build and maintain a customer-facing crypto-wallet knowledge base, including its information architecture, article authoring, content formatting, visibility, discoverability and maintenance practices.

## Work completed

### 1. Knowledge base information architecture

Created the category **Crypto Wallet Support** with four sections:

1. Wallet Setup & Recovery
2. Transactions & Deposits
3. Security & Scam Prevention
4. Troubleshooting & Technical Issues

All four sections were created under the category, with language set to English (US). Article ordering and subsection ordering were set to **Manually**.

### 2. Customer-facing article

- **Title:** How to Create a New Crypto Wallet
- **Category:** Crypto Wallet Support
- **Section:** Wallet Setup & Recovery
- **Author shown in editor:** Sameeya Ranjan
- **Visibility:** Everyone
- **Management permissions:** Administrators
- **Publication:** User confirmed publication; the public Help Center article was opened and verified as accessible.

The article covers preparation, wallet installation and creation, recovery-phrase safety, wallet verification, common mistakes, FAQs and further help.

**Security principle:** Support staff must never ask customers to disclose recovery phrases/seed phrases, private keys or passwords.

### 3. HTML-based FAQ interaction

An HTML `<details>` / `<summary>` pattern was added through the article editor's HTML mode. The preview rendered three expandable FAQ questions; expansion/collapse behaviour was tested.

This demonstrates article-content customisation using HTML. It should not be described as full Zendesk theme development.

### 4. Formatting and semantic structure

The article was reviewed for heading hierarchy and readable structure:
- Main content headings use H2; subordinate wallet-creation guidance uses H3.
- Preparation and recovery-phrase checklists use semantic unordered lists.
- The wallet creation procedure uses an ordered list.
- FAQ entries retain the expandable `<details>` / `<summary>` structure.
- The preview was checked for spacing, hierarchy, lists, warning content and the closing help section.

### 5. Article permissions and visibility

The article is configured for **Everyone** visibility while management permissions are restricted to **Administrators**. The public Help Center view was opened successfully. These are separate controls: public readers can access the article while article management remains restricted.

### 6. Search and discoverability

The published Help Center was tested using:
- The exact article title: `How to Create a New Crypto Wallet`
- The keyword: `recovery phrase`

Both searches returned the intended article.

### 7. Maintenance and feedback

The article's **Turn on comments** setting was inspected and confirmed **enabled**. The maintenance exercise established a review routine:
- Monitor reader comments for unresolved questions, corrections and reports of outdated guidance.
- Recheck wallet setup instructions when the relevant product workflow changes.
- Preserve security warnings and never introduce requests for recovery phrases, private keys or passwords.
- Update and republish content after review when changes are needed.
- Retest title and keyword search after substantive edits.

Comments remain enabled; no change to the setting was made.

## Lesson progress

| Lesson | Topic / exercise | Status |
|---|---|---|
| 2.10.1 | Knowledge Management assessment | Completed |
| 2.10.2 | Knowledge Base structure | Completed |
| 2.10.3 | Create first customer-facing article | Completed |
| 2.10.4 | Formatting and troubleshooting | Completed |
| 2.10.5 | Article permissions and visibility | Completed |
| 2.10.6 | Search, discoverability and organisation | Completed |
| 2.10.7 | Knowledge Base maintenance | Completed |
| Final consolidation check | Four-question knowledge management assessment | Passed — 4/4 |

### Final consolidation assessment

A four-question knowledge check covering information architecture, article permissions, wallet-security guidance and maintenance practices was completed with a score of **4/4**. This was a consolidation assessment for the completed learning work, not a claim that Zendesk's official curriculum labels it as lesson 2.10.8.

**Module 2.10 learning-track status: Completed.**

## Evidence

Evidence is stored in the `screenshots/` and `recordings/` folders.

Relevant evidence includes:
- `KM-01_Article-Editor-Walkthrough.mov` — editor walkthrough recording in `recordings/`.
- `KM-02_Article-Editor-and-Settings.png` — article editor and settings.
- `KM-03_Published-Article-Help-Center.png` — public Help Center article view.
- `KM-04_HTML-Collapsible-FAQ-Preview.png` — expandable FAQ preview.
- `KM-05_Article-Editor-Content-Layout.png` and `KM-06_Article-Editor-FAQ-and-Content.png` — content and layout review.
- `KM-07_Knowledge-Base-Category-and-Sections.png` — category and section structure.
- `KM-08_Saved-Draft-State.png` — earlier saved-state evidence; it represents the state at the time captured, not the final publication state.
- `KM-09_Article-Final-Saved-State.png` — final saved article state.
- `KM-10_FAQ-and-Need-More-Help.png` — FAQ and closing help section.

The public Help Center view and the editor's saved state are distinct evidence points. Do not treat a saved-state screenshot alone as proof of publication. Search testing and comment-setting verification were completed as practical checks; no additional screenshot was required for those exercises.

## Learning outcomes demonstrated

- Organising a customer-facing knowledge base with categories and sections.
- Writing and formatting self-service wallet guidance.
- Applying basic HTML customisation to article content.
- Configuring public article visibility with restricted management permissions.
- Testing Help Center search using an exact title and a relevant keyword.
- Identifying a feedback channel and defining a maintenance review routine.
- Preserving security-sensitive guidance in non-custodial wallet support content.

## Scope and evidence standard

This is a practical learning project in a Zendesk environment. Document only configurations actually made and results actually observed. Distinguish between configured, previewed, saved, tested and published states. This work demonstrates article authoring and knowledge-base administration exercises, not full theme engineering or production deployment.

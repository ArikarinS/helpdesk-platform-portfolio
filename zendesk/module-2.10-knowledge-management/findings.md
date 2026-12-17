# Module 2.10 — Configuration Findings

**Record status:** Working notes; update as the remaining lessons are completed.

## 1. Knowledge base structure

| Level | Name | Observed configuration |
|---|---|---|
| Category | Crypto Wallet Support | Created |
| Section 1 | Wallet Setup & Recovery | Created under the category |
| Section 2 | Transactions & Deposits | Created under the category |
| Section 3 | Security & Scam Prevention | Created under the category |
| Section 4 | Troubleshooting & Technical Issues | Created under the category |

Shared settings observed:
- Language: English (US)
- Article ordering: Manually
- Subsection ordering: Manually

## 2. First article configuration

| Field | Selected / observed value |
|---|---|
| Title | How to Create a New Crypto Wallet |
| Category | Crypto Wallet Support |
| Section | Wallet Setup & Recovery |
| Author | Sameeya Ranjan |
| Visible to | Everyone |
| Management permissions | Administrators |

The article editor included a title field, body/content editor, formatting toolbar, HTML editing option, Preview and Save controls. The right-side settings panel included management permissions, section, author, visibility, content tags, labels, comments, promotion and attached media.

The content was entered in multiple plain-text portions because pasting the rich-formatted draft did not retain formatting reliably.

## 3. Article content coverage

The draft content was structured around:
- Introduction
- Before you begin
- Installing a wallet
- Creating a new wallet
- Recovery phrase safety
- Verifying the wallet
- Common mistakes
- Frequently asked questions
- Further help

### Security requirement

The guidance explicitly reinforces that support agents must never request a customer's:
- Recovery phrase / seed phrase
- Private keys
- Wallet password

This is a core security and customer-protection requirement for non-custodial wallet support.

## 4. HTML FAQ customisation

An expandable FAQ pattern using HTML `<details>` and `<summary>` elements was inserted through the editor's HTML mode.

**Observed result:** The article preview rendered three FAQ questions with expandable controls. A screenshot showed the third item expanded with its answer visible.

**What this demonstrates:** Basic HTML-based customisation of knowledge-base article content to make long help content easier to scan.

**What this does not demonstrate:** Full Help Center theme development, custom CSS deployment or a complete branded theme implementation.

Outstanding check: test each FAQ item in the current editor/preview and confirm the saved article retains the interaction.

## 5. Current state — do not overstate

The article has been configured and previewed. The current project record does not yet confirm that the article was saved as a draft or published. Treat publication as **not completed / not verified** until the editor confirms otherwise.

Before publication:
1. Confirm all FAQ toggles work.
2. Save as draft.
3. Reopen or refresh the draft to confirm persistence.
4. Review labels/content tags, comments, promotion and attached media settings.
5. Preview the full article and check formatting and links.
6. Capture evidence.
7. Publish only after an explicit review decision.

## 6. Evidence checklist

Place evidence in `screenshots/`.

- [ ] Article editor walkthrough recording
- [ ] Article editor with right-side settings
- [ ] Category and section structure
- [ ] Article preview
- [ ] Expandable FAQ preview
- [ ] Saved draft state (once confirmed)
- [ ] Published Help Center article (only if later published)

## 7. Lessons and observations

- Information architecture should mirror the types of customer problems agents need to solve.
- A clear category and focused sections make support content easier to browse.
- Recovery-phrase and private-key safety must be explicit in wallet documentation.
- HTML can add simple interactive elements inside article content when the editor supports it.
- Previewing is not the same as saving, and saving a draft is not the same as publishing.
- Portfolio claims should match the actual scope: article authoring and HTML content customisation, not full theme engineering.

## 8. Remaining Module 2.10 work

Continue the guided curriculum from the current article-authoring lesson. Record each subsequent exercise, configuration, validation result and limitation here or in a separate lesson note as appropriate.

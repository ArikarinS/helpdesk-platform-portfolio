# Module 2.10 — Configuration Findings

**Record status:** Module 2.10 learning track completed; final consolidation assessment passed 4/4.

## 1. Knowledge base structure

| Level | Name | Observed configuration |
|---|---|---|
| Category | Crypto Wallet Support | Created |
| Section 1 | Wallet Setup & Recovery | Created under the category |
| Section 2 | Transactions & Deposits | Created under the category |
| Section 3 | Security & Scam Prevention | Created under the category |
| Section 4 | Troubleshooting & Technical Issues | Created under the category |

Shared settings:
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
| Comments | Enabled |

The article is publicly accessible in the Help Center. The user confirmed it was published, and the public article view was opened successfully.

## 3. Article content and security requirements

The article covers:
- Introduction and preparation
- Wallet installation and creation
- Recovery phrase safety
- Wallet verification
- Common mistakes
- Frequently asked questions
- Further help

The guidance explicitly reinforces that support agents must never request a customer's:
- Recovery phrase / seed phrase
- Private keys
- Wallet password

This is a core security and customer-protection requirement for non-custodial wallet support.

## 4. HTML FAQ customisation

An expandable FAQ pattern using HTML `<details>` and `<summary>` elements was inserted through the editor's HTML mode.

**Observed result:** The preview rendered three FAQ questions with expandable controls. Expansion/collapse behaviour was tested.

**What this demonstrates:** Basic HTML-based customisation of knowledge-base article content to make long help content easier to scan.

**What this does not demonstrate:** Full Help Center theme development, custom CSS deployment or a complete branded theme implementation.

## 5. Formatting and semantic structure

The article was reviewed and refined:
- Heading hierarchy was normalised, using H2 for main content sections and H3 for subordinate guidance.
- The pre-creation checklist and recovery phrase safety checklist were converted to semantic unordered lists.
- The wallet creation steps use an ordered list.
- FAQ entries retain their expandable HTML structure.
- The preview was checked for heading hierarchy, spacing, lists, warning content, FAQ presentation and the closing help section.

## 6. Permissions and publication

The article visibility is set to **Everyone** and management permissions are set to **Administrators**. These controls serve different purposes: the article is readable by public Help Center visitors, while management access is restricted.

The public Help Center article was opened successfully. An earlier saved-draft screenshot is historical evidence of the state at that time and should not be confused with the later published state.

## 7. Search and discoverability checks

The public Help Center search was tested with:
1. Exact title: `How to Create a New Crypto Wallet`
2. Keyword: `recovery phrase`

Both searches returned the intended article.

## 8. Maintenance and feedback exercise

The article's **Turn on comments** setting was inspected and confirmed **enabled**.

Maintenance routine defined in the exercise:
- Review reader comments for unanswered questions, corrections and reports of outdated instructions.
- Recheck wallet setup instructions when product workflows change.
- Preserve recovery-phrase, private-key and password safety warnings.
- Update and republish reviewed content when necessary.
- Retest search discoverability after substantive content changes.

Comments were left enabled; no configuration change was made during this exercise.

## 9. Evidence record

Evidence files are in the repository's `screenshots/` and `recordings/` folders.

- `KM-01_Article-Editor-Walkthrough.mov` — editor walkthrough recording.
- `KM-02_Article-Editor-and-Settings.png` — editor and settings.
- `KM-03_Published-Article-Help-Center.png` — public Help Center article view.
- `KM-04_HTML-Collapsible-FAQ-Preview.png` — expandable FAQ preview.
- `KM-05_Article-Editor-Content-Layout.png` — article content layout.
- `KM-06_Article-Editor-FAQ-and-Content.png` — FAQ and content view.
- `KM-07_Knowledge-Base-Category-and-Sections.png` — category and section structure.
- `KM-08_Saved-Draft-State.png` — earlier saved-state capture, not evidence of final publication.
- `KM-09_Article-Final-Saved-State.png` — final saved article state.
- `KM-10_FAQ-and-Need-More-Help.png` — FAQ and closing help section.

Search testing and comment-setting verification were completed without requiring additional screenshots.

## 10. Lessons and limitations

- Information architecture should mirror the types of customer problems agents need to solve.
- Clear categories and focused sections make support content easier to browse.
- Recovery-phrase and private-key safety must be explicit in wallet documentation.
- HTML can add simple interactive elements inside article content when the editor supports it.
- Previewing, saving and publishing are distinct states and should be documented separately.
- Public visibility does not mean public edit permissions.
- Reader comments can provide feedback but require periodic review and maintenance.
- Portfolio claims should match the actual scope: article authoring and HTML content customisation, not full theme engineering.

## 11. Final consolidation assessment

A four-question assessment covering knowledge-base organisation, public visibility versus management permissions, wallet-security guidance and maintenance practices was completed with **4/4 correct**.

This was a consolidation assessment created for this learning track. It is not represented as an official Zendesk lesson or certification exam.

**Module 2.10 learning-track status: Completed.**

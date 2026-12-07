# Agentic AI at CDT: opportunity map and risk assessment

A single web page that helps the California Department of Technology (CDT) decide which tasks to give to an AI agent, and how much freedom that agent should have. Built for a Carnegie Mellon Policy Innovation Lab project with CDT.

## What is in the page

| Tab | What it does |
|---|---|
| Proposed agents | 17 tasks where an agent could support CDT's work, each with the point where a person takes over |
| Risk assessment | A form with the 11 risk questions and 31 controls from the assessment template. It places the project on the risk matrix and lists the gaps |
| Compare projects | All finished assessments on one matrix, with shared risks and gaps |
| WEF functions, Sources | The reference material behind the opportunity map |

## How to use

1. Open `index.html` in a web browser. It works offline.
2. Open the **Risk assessment** tab and select **New project** for a blank form. To start from an example, choose one of the 17 proposed agents listed below it.
3. Answer the questions. Results update as you go.
4. Use **Download a copy** to move an assessment to another computer, or **Print or save as PDF** to share the results.

Answers are saved only in your browser. Do not enter confidential information, personal data or security details.

## Files

| File | What it is |
|---|---|
| `index.html` | The combined page |
| `agentic-ai-risk-assessment-template-v3.xlsx` | The Excel template the form and scoring follow |
| `Agentic_AI_Risk_Dashboard.html` | The earlier dashboard that reads completed workbooks (template V2) |

## Notes

The page applies the same scoring rules as the template, with one difference: it shows no risk zone until all 11 risk questions are answered. The template treats blank answers as No.

The scoring rules are the team's proposal, not CDT policy. Example scores are illustrative and are not CDT's assessment. The tool does not replace SIMM 5305-F, legal review or security review.

## Credits

The opportunity map and risk assessment are the work of the Policy Innovation Lab team (Rahul Tejannavar, Vi Nguyen, Diyouva Novith and Elizabeth England), from the team repository [CDT-AgenticAI](https://github.com/rahultejannavar/CDT-AgenticAI). Released under the [MIT License](LICENSE).

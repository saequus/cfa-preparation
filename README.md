# CFA Level I practice questions

Daily CFA Level I exam-style practice questions, archived one file per week, plus offline HTML quizzes organized by topic.

Each question has three options (A–C), an explanation, and the correct answer. The daily sets have three questions and rotate through the ten Level I topics: Ethics, Quantitative Methods, Economics, Corporate Issuers, Financial Statement Analysis, Equity Investments, Fixed Income, Derivatives, Alternative Investments and Portfolio Management. Extra questions are added from time to time. The first set is dated 2026-10-08.

**Coverage:** the questions available here cover **Level I only**.

## Disclaimer

- This project is **not affiliated with, endorsed by or related to CFA Institute**.
- CFA® and Chartered Financial Analyst® are trademarks owned by CFA Institute.
- The questions are **mostly AI-generated**, and **errors may occur**. Check anything that looks wrong against the official curriculum.
- In [Week 11](lvl1/week-11-2026-12-17_to_2026-12-23.md) and the corresponding HTML quizzes, 90 questions that came from a closed forum for students were replaced, and one duplicate was removed. The replacements are AI-written and were reviewed by the owner.

## What the quizzes look like

Each topic has its own HTML quiz that runs in the browser, with no installation, account or internet connection needed.

### Answering questions

![Corporate Issuers quiz: a question with three answer options, a running score, and a color-coded question navigator](media/screenshot_1.png)

- Pick an answer with the mouse or the `A`, `B` and `C` keys, and move between questions with the arrow keys.
- The navigator on the right shows which questions you got right (green) or wrong (red), and lets you jump to any question.
- Filter by category, or tick **Review Missed Only** to go back over your mistakes.
- The score updates as you go, and **Results** opens a summary.
- Questions are shuffled each time you open the file. **Shuffle & Restart** clears your answers and starts again.

### Checking the explanation

![Quantitative Methods quiz: a wrong answer marked in red, the correct one in green, and a worked explanation below](media/screenshot_2.png)

After you answer, the correct option turns green, a wrong pick turns red, and the explanation appears below. Some hypothesis-testing questions, like this one, break the solution into steps: hypotheses, critical value, calculation, decision and a common exam trap. The Quantitative Methods quiz also has a hypothesis-testing formula sheet.

## Repository structure

```
lvl1/          Level I material
  week-*.md    Weekly question files (Markdown)
  htmls/       Offline practice quizzes, one HTML file per topic
media/         Screenshots used in this README
```

### `lvl1/`: weekly files

Weeks run Thursday to Wednesday, counted from 2026-10-08.

- [Week 1: Oct 8, 2026 to Oct 14, 2026](lvl1/week-01-2026-10-08_to_2026-10-14.md)
- [Week 2: Oct 15, 2026 to Oct 21, 2026](lvl1/week-02-2026-10-15_to_2026-10-21.md)
- [Week 3: Oct 22, 2026 to Oct 28, 2026](lvl1/week-03-2026-10-22_to_2026-10-28.md)
- [Week 4: Oct 29, 2026 to Nov 4, 2026](lvl1/week-04-2026-10-29_to_2026-11-04.md)
- [Week 5: Nov 5, 2026 to Nov 11, 2026](lvl1/week-05-2026-11-05_to_2026-11-11.md)
- [Week 6: Nov 12, 2026 to Nov 18, 2026](lvl1/week-06-2026-11-12_to_2026-11-18.md)
- [Week 7: Nov 19, 2026 to Nov 25, 2026](lvl1/week-07-2026-11-19_to_2026-11-25.md)
- [Week 8: Nov 26, 2026 to Dec 2, 2026](lvl1/week-08-2026-11-26_to_2026-12-02.md)
- [Week 9: Dec 3, 2026 to Dec 9, 2026](lvl1/week-09-2026-12-03_to_2026-12-09.md)
- [Week 10: Dec 10, 2026 to Dec 16, 2026](lvl1/week-10-2026-12-10_to_2026-12-16.md)
- [Week 11: Dec 17, 2026 to Dec 23, 2026](lvl1/week-11-2026-12-17_to_2026-12-23.md)
- [Week 12: Dec 24, 2026 to Dec 30, 2026](lvl1/week-12-2026-12-24_to_2026-12-30.md)
- [Week 13: Dec 31, 2026 to Jan 6, 2027](lvl1/week-13-2026-12-31_to_2027-01-06.md)

### `lvl1/htmls/`: offline quizzes by topic

Download a file and open it in a web browser. Each quiz works without an internet connection. Questions are shuffled each time the file is opened, and the explanation appears after you answer.

Start from [lvl1/htmls/index.html](lvl1/htmls/index.html), which links to all ten quizzes.

| Topic | File | Questions |
|---|---|---|
| Ethics | [lvl1/htmls/01-ethics.html](lvl1/htmls/01-ethics.html) | 54 |
| Quantitative Methods | [lvl1/htmls/02-quantitative-methods.html](lvl1/htmls/02-quantitative-methods.html) | 75 |
| Economics | [lvl1/htmls/03-economics.html](lvl1/htmls/03-economics.html) | 39 |
| Corporate Issuers | [lvl1/htmls/04-corporate-issuers.html](lvl1/htmls/04-corporate-issuers.html) | 35 |
| Financial Statement Analysis | [lvl1/htmls/05-financial-statement-analysis.html](lvl1/htmls/05-financial-statement-analysis.html) | 53 |
| Equity Investments | [lvl1/htmls/06-equity-investments.html](lvl1/htmls/06-equity-investments.html) | 24 |
| Fixed Income | [lvl1/htmls/07-fixed-income.html](lvl1/htmls/07-fixed-income.html) | 25 |
| Derivatives | [lvl1/htmls/08-derivatives.html](lvl1/htmls/08-derivatives.html) | 28 |
| Alternative Investments | [lvl1/htmls/09-alternative-investments.html](lvl1/htmls/09-alternative-investments.html) | 23 |
| Portfolio Management | [lvl1/htmls/10-portfolio-management.html](lvl1/htmls/10-portfolio-management.html) | 24 |
| **Total** | | **380** |

The weekly files contain 378 questions. The Quantitative Methods quiz also keeps 2 questions from the original offline quiz that are not in the weekly files, so the HTML quizzes hold 380 questions in total.

## Dataset for LLMs

The same kind of questions is published as an evaluation dataset for large language models: [saequus/cfa-level1-eval on Hugging Face](https://huggingface.co/datasets/saequus/cfa-level1-eval).

## License

This repository is licensed under the **MIT + No Claude License (MITNC-1.0)**. See [LICENSE](LICENSE).

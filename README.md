# Do I need agentic AI?

A design question for teams deciding whether one agent should handle a task or several agents should divide it. This repository contains the project idea and its [MIT license](LICENSE). There is no implemented decision engine yet.

## Try the question on paper

Consider a weekly digest of new articles.

1. **Identify what is fixed.** Sorting articles by date and removing exact duplicates can follow explicit rules.
2. **Isolate the judgment call.** Choosing which articles explain a particular trend requires a criterion for relevance. Try one reviewer with the article list and a short rubric.
3. **Name a reason to split the work.** A second reviewer might check each claim against the cited article. The handoff would need the claim, the source and the supporting passage.

Compare the designs on the same articles. Count unsupported claims and missed relevant articles, then record review time and cost. If an extra review step catches no additional errors, the simpler workflow is easier to justify.

This is a worked design exercise. It does not score a project or report benchmark results.

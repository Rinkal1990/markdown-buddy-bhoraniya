# Appendix: AI Prompts and Key Responses

## Tool: Muse (Meta AI).

## Step 1 Prompts

Seed: "Explain what sections a good GitHub README for an R data analysis project should include." Key response: Title/Description, Installation, Usage, Data, Author, License.
Refinement: "Revise the sections list so it's concise and uses Markdown headers and bullet formatting." Key response: concise outline with # title and ## sections.
Critique: "Check the Markdown syntax for correctness and readability." Key response: syntax correct, space after # signs, blank lines between sections.
Verification: Compared with tidyverse dplyr README, which has Overview, Installation, and MIT License sections.
## Step 2 Prompts

Seed: "Generate a professional README.md file using Markdown" for Stock Price Analysis in R. Key response: README draft with Description, Installation, Usage, Author.
Refinement: "Add sections for Installation, Example Code, and License. Keep tone concise and professional." Key response: added Example Code and License sections.
Critique: "Review the Markdown for syntax errors and suggest 2 improvements for clarity." Key response: no errors; add Data section and number Usage steps.
## Step 3 Prompts

Seed: "Here's my R script description. Suggest Markdown formatting and code block examples." Key response: YAML header plus Purpose, Inputs, Outputs, code chunk.
Refinement: "Add syntax highlighting and improve section organization." Key response: use {r} code chunk for highlighting.
Critique: "Is the Markdown consistent with RMarkdown best practices?" Key response: yes, YAML header, clear sections, runnable chunk.
Verification: I ran the R code myself in RStudio: mean 152.8, median 152, standard deviation 3.70.

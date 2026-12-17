# Slay the Spire 2 Dread Mode win rates, interactive version

An interactive duplicate of a static Epoch AI chart. Hovering shows the exact win rate, 90% confidence interval, wins and runs. A button shows the original and interactive charts side by side.

- `index.html`: the whole page. It uses the original chart image unchanged and places the hover on top.
- `chart.png`, `data.csv`: Epoch AI's chart image and data.

To run it locally: `python3 -m http.server`, then open http://localhost:8000.

## Credit

Chart and data: Benjamin Ou and Simon Chen (2026), ["GPT-6.3 Astra beats average human players in Slay the Spire 2's Dread Mode, but trails the top human"](https://epoch.ai/data-insights/slay-the-spire-2-dread-mode), Epoch AI, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes: hover details and the comparison view. The hover design follows Epoch AI's [data center build times chart](https://epoch.ai/data-insights/ai-data-center-build-times).

This is not an Epoch AI project. The Messina Sans font loads from epoch.ai and is not included here.

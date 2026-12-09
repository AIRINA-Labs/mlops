# MLOps — AIRINA Labs

A Quarto-based course site for **MLOps**, hosted by [AIRINA Labs](https://airina-labs.github.io/AIRINA-Labs/).

- **Live site**: <https://airina-labs.github.io/mlops/>
- **Catalogue entry**: <https://airina-labs.github.io/courses/applied/mlops/>
- **Sister sites**: [TDA](https://airina-labs.github.io/tda/) · [Linear Algebra with Julia](https://airina-labs.github.io/linear-algebra-julia/) · [Machine Learning](https://airina-labs.github.io/machine-learning/)

## Structure

```
.
├── index.qmd
├── about.qmd
├── lectures/     # What MLOps solves, tracking, pipelines, deployment, monitoring
├── labs/         # Config-driven training pipeline (add: serving, monitoring)
├── resources.qmd # Canonical refs, tool reference, patterns
├── assets/styles.css
├── _quarto.yml
└── .github/workflows/publish.yml
```

## Local development

```bash
pip install quarto-cli
quarto preview   # live reload
quarto render    # one-shot
```

## Licence

Content: CC BY 4.0 · Code: MIT

## Citation

```bibtex
@misc{airina2026mlops,
  title        = {MLOps},
  author       = {{AIRINA Labs}},
  year         = {2026},
  howpublished = {\url{https://airina-labs.github.io/mlops/}}
}
```

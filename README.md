# DMZ YouTube Comment Topic Modeling

Korean YouTube comment analysis on the DMZ landmine incident using BERTopic, Sentence Transformers, UMAP, HDBSCAN, and KeyBERTInspired.

북한 지뢰 사건 관련 한국어 유튜브 뉴스 댓글을 대상으로 주요 관심사를 탐색한 자연어 처리 프로젝트입니다.

## Pipeline

```mermaid
flowchart TD
 A[YouTube Data API] --> B[Regex preprocessing]
 B --> C[Ko-SRoBERTa]
 C --> D[UMAP]
 D --> E[HDBSCAN]
 E --> F[c-TF-IDF]
 F --> G[KeyBERTInspired]
 G --> H[Topic labeling and visualization]
```

## Recorded results (historical)

The figures below were recorded from the author's executed notebook. The published notebook contains no stored outputs, so they cannot be regenerated or checked from this repository alone. Only the top-10 topic table is backed by [`results/topic_summary.csv`](results/topic_summary.csv).

| Metric | Value |
|---|---:|
| Collected comments | 4,950 |
| Preprocessed comments | 4,511 |
| Topics (excluding noise) | 32 |
| Noise | 1,572 (34.85%) |

| Experiment | n_neighbors | n_components | min_cluster_size | min_samples | Topics | Noise (%) |
|---|---:|---:|---:|---:|---:|---:|
| Baseline | 15 | 5 | 30 | 5 | 33 | 35.93 |
| Exp1 | 30 | 5 | 30 | 5 | 29 | 38.13 |
| Exp2 | 50 | 5 | 30 | 5 | 32 | 43.03 |
| **Exp3** | **30** | **5** | **30** | **3** | **32** | **34.85** |
| Exp4 | 30 | 5 | 40 | 3 | 24 | 37.97 |
| Exp5 | 30 | 3 | 30 | 3 | — | — |
| Exp6 | 30 | 10 | 30 | 3 | — | — |

Exp5 and Exp6 code is present, but their numerical outputs are absent in the submitted notebook. Exp3 was selected based on the author's recorded qualitative assessment of topic coherence and noise.

| Topic | Count | Share | Label |
|---:|---:|---:|---|
| 0 | 316 | 7.01% | 국군 장병에 대한 응원과 희생정신 |
| 1 | 197 | 4.37% | 21사단 복무 경험과 부대 자부심 |
| 2 | 172 | 3.81% | 대북 대응 수위와 전쟁 확산 우려 |
| 3 | 171 | 3.79% | 국방부·국방장관 대응에 대한 비판 |
| 4 | 157 | 3.48% | 정부 발표와 정보 공개에 대한 불신 |
| 5 | 135 | 2.99% | 대북 정책과 북한 지원에 대한 비판 |
| 6 | 133 | 2.95% | 지뢰 사고 원인과 북한 책임 논쟁 |
| 7 | 130 | 2.88% | 대북 지원 및 북한 군사위협 우려 |
| 8 | 119 | 2.64% | 사고 피해와 장병에 대한 안타까움 |
| 9 | 113 | 2.50% | 정부 전반의 안보 대응에 대한 불만 |

The denominator is the historical corpus of 4,511 comments, including noise. The largest individual topic concerns support for military personnel; other topics include military service experiences, security policy, government response and incident responsibility. These findings do not represent the entire population.

## Verification status

| Item | Status |
|---|---|
| Pipeline: `jhgan/ko-sroberta-multitask` embeddings, UMAP, HDBSCAN, c-TF-IDF, KeyBERTInspired | Verifiable in the notebook code |
| Baseline settings (`n_neighbors=15`, `n_components=5`, `min_cluster_size=30`, `min_samples=5`) | Match the notebook code |
| Experiment runner for Exp1-Exp6 | Present in the notebook; per-experiment outputs are not stored |
| Collected and preprocessed comment counts (4,950 and 4,511), topic count (32), noise (1,572; 34.85%) | Recorded only; not verifiable here. Separately supplied CSVs hold 3,962 raw and 3,631 cleaned records |
| Top-10 topic counts, shares and manual labels | Match `results/topic_summary.csv` (labels are manual) |
| Exp5 and Exp6 results | No numerical output in the submitted notebook |
| Flan-T5 labeling experiment | Described in the report; no implementation in the notebook |

## Setup

```bash
python -m pip install -r requirements.txt
```

Set the environment variable `YOUTUBE_API_KEY` before launching Jupyter (the notebook raises a `RuntimeError` if it is unset), then open the notebook and run cells sequentially.

Environment: Jupyter notebook with a `python3` kernel. The exact Python version used for the recorded run is not documented, and the packages in `requirements.txt` are unpinned. The notebook has not been re-run end to end since the recorded analysis. New API collections can differ from historical results; review manually assigned topic labels after rerunning.

## Repository

- [Analysis notebook](notebooks/topic_modeling.ipynb)
- [Analysis report (Korean)](docs/report.md)
- [Historical topic summary](results/topic_summary.csv)

## Reproducibility and limitations

- Results above are historical outputs from the submitted notebook, not a new model execution.
- The separately supplied CSV files contain 3,962 raw and 3,631 cleaned records, whereas the notebook records 4,950 and 4,511. Exact reproduction requires the corresponding original corpus.
- KeyBERTInspired was applied in the recorded analysis. The report describes an unsuccessful Flan-T5 experiment; the final notebook does not contain its implementation.
- Raw comments, notebook execution outputs and credentials are excluded from the public repository. The API key is read from an environment variable.
- Dependencies are not a locked environment; end-to-end execution has not been revalidated.

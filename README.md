# Paired CTNet and GRN evaluation

Reproducibility materials for *Global Response Normalization in a Convolutional Transformer Network for Cross-Session Motor Imagery EEG*.

[Download the evidence archive](ctnet-grn-review-evidence.zip) and verify its [SHA-256 checksum](SHA256SUMS) before extracting it. The manuscript cites [commit 15a334e25c23](https://github.com/ChiShengChen/ctnet-grn-embc-evidence/tree/15a334e25c2359fbe8ff1c00d324f897a28eb213) as the fixed evidence revision.

```sh
sha256sum -c SHA256SUMS
unzip ctnet-grn-review-evidence.zip -d evidence
cd evidence
```

This archive supports the EMBC manuscript's paired comparisons, fixed-response replay, sensor perturbations, and masked-reconstruction pilot. It includes subject and run tables, exact strict fitting and validation indices, data receipts, and experiment code. Obtain EEG recordings and labels from the competition organizers. The code generates the prepared trial arrays, model weights, and per-trial predictions.

## Check the archived results

```sh
sha256sum -c SHA256SUMS
python verify_evidence.py
```

The offline check recomputes Tables I and II from archived run-level scores and replay counts. It also checks the artifact-sensitivity contrasts, IV-2b ensemble contrasts, and probability-score contrasts. It uses the participant as the statistical unit for paired effects, confidence intervals, and sign-flip tests. Install NumPy and SciPy from `requirements.lock` for this check. Replaying models from EEG and checkpoints uses the training environment below.

| Manuscript result | Evidence in this archive |
|---|---|
| Table I, strict IV-2a and IV-2b, rotating IV-2a, full-T IV-2a | `archived_results/{strict_1000e,strict_2b_1000e,proposal_1000e,refit_full_t_grn}/summary/` |
| Log loss and multiclass Brier scores on the 270 strict runs | `archived_results/probability_scores/` |
| Artifact-sensitivity analysis and zero-based T split indices | `archived_results/artifact_sensitivity/` |
| Figure 2 and Table II, response replacement, margin condition, and observed class flips | `archived_results/grn_margin_analysis/` and `archived_results/grn_affine_residual/` |
| Table III, electrode gain and missing channels | `archived_results/grn_inference_followups/` |
| Masked reconstruction, 72 paired pilot runs | `archived_results/grn_masked_pilot/` |
| Five-model ensembles and fit schedules | `archived_results/{ensemble_strict_1000e,ensemble_strict_2b_1000e,ensemble_refit_full_t,refit_full_t,refit_full_t_grn}/` |

`configs/preregistration.md` preserves the internal analysis plans, including the plan recorded before IV-2b training. Data receipts give hashes of the official inputs and the original experiment manifests. Their local source directories have been omitted. Run logs record the training code hash. The corresponding `source/` directories preserve snapshots where available. The replay scripts use the checkouts at the archive root.

## Train models and replay analyses

Use Python 3.11 and the dependencies in `requirements.lock`. The training archive was produced with deterministic PyTorch on a GeForce RTX 3090. Set `gdf_2a`, `labels_2a`, `gdf_2b`, and `labels_2b` to the paths of the GDF directories and true-label ZIPs from the official competition page. [BCI Competition IV](https://www.bbci.de/competition/iv/)

```sh
python ctnet_data.py --gdf "$gdf_2a" --labels "$labels_2a"
python scripts/prepare_bcic2b.py --gdf "$gdf_2b" --labels "$labels_2b"
python scripts/run_benchmark.py --data data/bcic2a --protocol strict \
  --variants baseline grn affine --out results/strict_1000e
python scripts/run_benchmark.py --data data/bcic2b --protocol strict \
  --variants baseline grn affine --out results/strict_2b_1000e
python scripts/run_benchmark.py --protocol proposal \
  --variants baseline grn --out results/proposal_1000e
python scripts/run_refit.py --variant baseline --out results/refit_full_t
python scripts/run_refit.py --variant grn --out results/refit_full_t_grn
```

Each benchmark command defaults to nine subjects, five seeds, and 1,000 epochs. The commands above use the bundled cross-dataset runner. Older snapshots preserved for provenance can require a runner from the same revision. Prepared manifests include the local GDF path, so newly created manifest and run identifiers can differ from the archived identifiers.

```sh
python scripts/artifact_sensitivity.py --gdf-2a "$gdf_2a" --gdf-2b "$gdf_2b"
python scripts/ensemble_2b.py
python scripts/probability_scores.py
python scripts/grn_margin_analysis.py
python scripts/grn_affine_residual.py
python scripts/grn_inference_followups.py --device cpu
python scripts/grn_masked_pilot.py --device cpu
```

The first six analyses use the locally generated strict runs. The last command trains the 30-epoch warm-up and 60-epoch fine-tuning pilot. Local replay writes under `results/`, preserving the archived tables. CTNet parity checks additionally use [upstream CTNet at the pinned revision](https://github.com/snailpt/CTNet/tree/fb83814abc55bafaea6e71cc18475bf331c8d28b).

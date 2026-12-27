# prd-maker-evals

Eval records for [prd-maker](https://github.com/jcmaker/prd-maker), a skill that interviews you and writes a PRD. They are kept here so that installing the plugin does not download them.

The files in `results/` were moved, unchanged, from `evals/results/` in prd-maker at commit [`65d3c84e3f4cda8052eddf2b091ead93d090ae94`](https://github.com/jcmaker/prd-maker/tree/65d3c84e3f4cda8052eddf2b091ead93d090ae94/evals/results). Their older history is in that repository.

The personas, the scripts and the scoring rules stay in prd-maker, in [`evals/`](https://github.com/jcmaker/prd-maker/tree/main/evals).

## How to read the folders

- `results/<ref>/`: interviews run on one version of the skill (a tag, a branch or a commit). `--<model>` at the end means the skill ran on another model. `no-skill` is the same interview without the skill.
  - `summary.md`: all runs side by side. Start here, or with `README.md` if there is one.
  - `<persona>/run-<N>/`: one interview, with the PRD, the transcript, the judge's answers and the scores. [What each file holds](https://github.com/jcmaker/prd-maker/blob/main/evals/README.md#run-one-interview).
  - `triggers.json`: how often the skill started when it should.
- `results/<topic>/`: a study of one question, such as `question-count` or `mark-once`. Its `README.md` has the method and the findings.
- `results/controls.md`: what the runs without the skill and on a smaller model showed.

The users in these interviews are played by a model. No real person's answers are in here.

The records still use their old paths. Read `evals/results/` as `results/`. A few links point to files that stayed in prd-maker, such as `marks.py`; open those at [the commit above](https://github.com/jcmaker/prd-maker/tree/65d3c84e3f4cda8052eddf2b091ead93d090ae94/evals).

## Counting rules

How questions, marks and tokens are counted is in the [eval README of prd-maker](https://github.com/jcmaker/prd-maker/blob/main/evals/README.md#counting-rules).

## Add new results

1. Run the evals as the [eval README](https://github.com/jcmaker/prd-maker/blob/main/evals/README.md) says. The scripts write to `evals/results/<ref>/` in your prd-maker folder.
2. Copy that folder to `results/<ref>/` here and open a pull request. Link the prd-maker pull request it belongs to.
3. Keep failed runs, and do not edit old records.
4. Do not add raw session logs. Check that there are no secrets, email addresses or local paths in the files.

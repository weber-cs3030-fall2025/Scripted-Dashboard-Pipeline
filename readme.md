# Module 7 — Scripted Dashboard Pipeline

## Description
In this lab you'll combine Bash and Python to create a Scripted Dashboard Pipeline. You'll collect system or file data, visualize it with Matplotlib, and verify one function with a small unit test (AI assistance welcome). You'll also work inside a reproducible Conda environment, just like professional developers.

## Objectives
By the end of this module, you will be able to...
* Build and run a reproducible project inside a Conda environment.
* Integrate Bash + Python into a single, automated pipeline.
* Collect, process, and visualize local or network data.
* Schedule and export a dashboard as `dashboard.png`.
* Write and run one simple unit test (with or without AI support).

## Setup Branch - Environment Preparation

### 1. Create and Activate Your Conda Environment

```bash
conda create -n module7 python=3.11
conda activate module7
conda install matplotlib pytest
```

**Tip:** run `conda env export > environment.yml` when you're finished. Commit `environment.yml` to GitHub so others can recreate your setup.

### 2. Clone Your Repo and Create Branches
To stay organized, complete each phase in its own branch.

| Branch | Purpose | Merge When Complete |
|--------|---------|---------------------|
| branch-01-collect | Bash data-collection script (`collect.sh`) | After raw data file works |
| branch-02-visualize | Python visualization script (`dashboard.py`) | After `dashboard.png` renders |
| branch-03-test | Unit test and AI reflection (`test_dashboard.py`, `reflection.md`) | After test passes |
| branch-04-main-integration | Merge all pieces + README cleanup | Before submission |

Use clear commit messages such as: `git commit -m "Collect script writes metrics.txt"`

## Branch 01 — Data Collection (Bash)
Choose from the tasks from the list below and automate their collection. 
In Canvas you can find a list of search options for each of the categories below. You are free to also use your own ideas and searches.

**Pick 2 tasks from these categories and complete 2 visualizations from each.**
Since there are multiple visualizations you will either want to use subplots output multiple files.

| Category | Example Command | Output Type |
|----------|----------------|-------------|
| System Metrics | `df -h`, `free`, `grep 'cpu' /proc/stat` | Usage % |
| File Insights | `find . -type f -exec du -h {} +` or `sort -rh` | |
| Network Health | `ping -c 3 google.com` or `curl -s -o /dev/null -w "%{http_code}"` | Latency/status |
| Recent Activity | `find . -type f -mtime -7` | Count or list |
| Custom | Reuse SQLite or scraper data | Open choice |

### Script Requirements
* Save to `metrics.txt` or `metrics.csv`.
* End by calling `python3 dashboard.py`.
* Optional: add a `sleep` loop or commented `cron` line for practice scheduling.

## Branch 02 - Visualization (Python)
Inside your active Conda environment:

```bash
python3 dashboard.py
```

### Requirements
* Parse your data file.
* Create corresponding visuals for your data (bar, line, or pie) - you can decide what you want to display. 
* Save as `dashboard.png` (for more than one plot you can use subplots or multiple pngs ex:dashboard_2.png).
* Print confirmation: `Dashboard saved as dashboard.png`.

## Branch 03 — Testing and Reflection
Create a test file (`test_dashboard.py`) and use AI to help you pick a function to test.

1. Ask AI: "What function in my script is best to test and why?"
2. Write a simple test with `pytest` or `unittest`.
3. Run it:

```bash
pytest -v test_dashboard.py
```

4. Answer `Reflection.md` questions and summarize your experience. Then, finally, your record video demo/overview.

## Branch 04 — Integration and Submission
Merge your branches into `main`. Ensure these files are present and functional:

| File | Description |
|------|-------------|
| `src/collect.sh` | Bash data collector + runner |
| `src/dashboard.py` | Visualization script |
| `output/dashboard.png` | Generated image(s) |
| `tests/test_dashboard.py` | Unit test |
| `reflection.md` | Pipeline + AI reflection |
| `environment.yml` | Exported Conda environment |

Push all branches and merge into main. Your PNG should render directly in GitHub. 

See Canvas assignment for Rubric and Submission instructions.




This repo focuses on two practical problems:

1. notebooks that only run on one person's computer because of file paths
2. confusion about which version is the latest


## What Is Here

- [notebooks/relative_paths_walkthrough.ipynb](/Users/tydevito/Desktop/git-relative-paths-teaching/notebooks/relative_paths_walkthrough.ipynb): the main example
- [data/input/sample_measurements.csv](/Users/tydevito/Desktop/git-relative-paths-teaching/data/input/sample_measurements.csv): a small shared input file
- `data/output/`: where the notebook writes example output files
- [requirements.txt](/Users/tydevito/Desktop/git-relative-paths-teaching/requirements.txt): a place to list shared packages later
- [.gitignore](/Users/tydevito/Desktop/git-relative-paths-teaching/.gitignore): files Git should usually ignore

## Main Idea

If everyone clones the same repo, the folder structure is the same even if each person's computer is different.

That means code like this is usually a good idea:

```python
input_file = "../data/input/sample_measurements.csv"
```
Code like this is usually a bad idea in shared notebooks:

```python
"/Users/your-name/Desktop/project/data/input/sample_measurements.csv"
```

or:

```python
r"C:\Users\your-name\Desktop\project\data\input\sample_measurements.csv"
```

Those are absolute paths, so they often break on someone else's machine.

## What the Notebook Shows

The notebook demonstrates two normal ways to work with relative paths:

1. Save the path in a variable first.

```python
summary_file = repo_root / "data" / "output" / "summary.txt"
summary_file.write_text("hello")
```

This is useful when you want to reuse the path or print it out.

2. Write directly to the relative path inline.

```python
(repo_root / "data" / "output" / "names_only.txt").write_text("hello")
```

This is fine when the path is short and you only use it once.





# I don't want to over-explain, but if you would find this helpful, here is some general Git and GitHub guidance...



## WHEN WORKING, ADD THIS TO YOUR ROUTINE (if you haven't already)

The easiest way to make sure everyone is working on updated files is:

1. Always pull from GitHub before you starts.
2. Do your work.
3. Periodically, commit and push to sync your changes.


## Terminal Version

At the start of a work session, in the terminal, cd into the repo first:

```bash
cd path/to/repo
```
Then git pull to sync any changes pushed to GitHub from others...

```bash
git pull
```

When you've finished working...

```bash
git add .
git commit -m "Short description of what you did"
git push
```

Quick meanings:

- `git pull`: get the latest version from GitHub
- `git status`: see what changed
- `git add .`: stage changes
- `git commit -m "..."`: save a checkpoint
- `git push`: send your commits to GitHub

## GitHub Desktop Version

If you use GitHub Desktop:

1. Open the repo.
2. Click `Fetch origin` or `Pull origin` before you start.
3. Make your edits.
4. Review the changed files.
5. Add a short commit message.
6. Click `Commit to main`.
7. Click `Push origin`.

Some versions show `Sync` instead. Same idea: get changes first, send changes when you are done.

## `.gitignore`

`.gitignore` tells Git which files should usually not be tracked.

Common examples:

- virtual environments
- Python cache files
- Jupyter checkpoint files
- large generated artifacts
- OS-specific files like `.DS_Store`

## Dependencies

This example notebook only uses Python's standard library, so there is nothing extra to install just to understand the file path example.

In a real project, if you use packages like `pandas`, `scikit-learn`, or `torch`, list them in `requirements.txt` so everyone knows what they need.

## Large Files

GitHub is usually not the right place for very large datasets, model weights, or bulky generated outputs.

Good to keep in GitHub:

- notebooks
- scripts
- small sample data
- lightweight text files

Usually better somewhere else:

- large datasets
- trained model files
- heavy output artifacts

For those, people often use shared drives, servers, or cloud storage instead.

## Good Default Structure

- keep notebooks in `notebooks/`
- keep shared small inputs in `data/input/`
- keep outputs in `data/output/`
- use relative paths
- pull before work
- commit and push after work

# Sketch2Solve

Sketch2Solve is the short name of Haochen and Ivan's final year research project “From Process Diagram to Verified Pareto Front: Automated Multi-Objective Flowsheet Optimisation via Simulator-in-the-Loop Multi-Agent Systems” for MEng Chemical Engineering Degree at Imperail College London. It is an optimisation layer of LLM agents and a four-phase search around Aspen HYSYS flowsheets, based on and built inside a fork of Sketch2Simulation. The main package keeps the upstream's name, `sketch2sim`.

There might be mismatch in agent file numbers between this repo and the paper submitted, apologise for any inconvenice.

## What you need

- Windows, with a licensed Aspen HYSYS V11.
- We strongly recommend you to use a machine with 32GB RAM or more to run the code. Although no local LLM is envolved, the search stage of our code will occupy significant amount of RAM usage.
- Python 3.13 with its launcher `py`, as the installer of python.org sets it up, and Git on the PATH.
- An OpenAI API key, in a key file `.env` (below).

## Before the first run

1. A full clone made with git:

   ```powershell
   git clone https://github.com/HaochenShinoah/Sketch2Solve.git C:\s2s
   cd C:\s2s
   ```

2. The environment, in the clone's top folder:

   ```powershell
   py -3.13 -m venv .venv
   .venv\Scripts\python.exe -m pip install -r requirements_pinned.txt
   .venv\Scripts\python.exe -m pip install --no-deps -e .
   ```

   Then this line must print `ok`:

   ```powershell
   .venv\Scripts\python.exe -c "import sketch2sim, torch, botorch, scipy, SALib, win32com.client; print('ok')"
   ```

   The install file also installs pytest, ruff and the notebook's kernel.

3. The key file `.env` in the clone's top folder: one line `OPENAI_API_KEY=...` with your key. Git ignores this file.

## Running a case

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\case\run_case_study.ps1 -Case Test1
```

- `-Case` names a case folder of the folder `case`: `cs4`, `Test1` to `Test6`, or a case of your own. 

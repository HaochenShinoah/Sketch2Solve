# Sketch2Solve

Sketch2Solve is the short name of Haochen and Ivan's final year research project for MEng Chemical Engineering Degree at Imperail College London. It is an optimization layer of LLM agents and a four-phase search around Aspen HYSYS flowsheets, based on and built inside a fork of Sketch2Simulation. The main package keeps the upstream's name, `sketch2sim`.

There might be mismatch in agent file numbers between this repo and the paper submitted, apologise for any inconvenice.

## What you need

- Windows, with a licensed Aspen HYSYS V11 that has been opened once by hand.
- Python 3.13 with its launcher `py`, as the installer of python.org sets it up, and Git on the PATH.
- An OpenAI API key, in a key file `.env` (below).

## Before the first run

1. A full clone made with git. A zip download does not run, because the run script needs git. Clone into a short folder, as in `C:\s2s`. A long path can break the install or a run on Windows, which allows 259 characters in a path. Below the clone's folder the longest path of the clone's own files has 86 characters, the environment of step 2 holds paths of about 160, and a run writes paths of about 160 and the run's name. So keep the folder's own path at 60 characters or less. In Windows PowerShell:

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

3. The key file `.env` in the clone's top folder: one line `OPENAI_API_KEY=...` with your key, and no line that begins with `S2S_`. Git ignores this file. The two scripts of the folder `case` never open it, so its lines are yours to check: the run script reads only whether the file stands and how long it is. The Python code reads the key from it. A `.env` of 0 bytes counts as none, and the facts of `-PrintOnly` then say `.env at the root: empty`. The PowerShell window sets neither `PYTHONPATH` nor a variable whose name begins with `S2S_`: the run script refuses both.

## Running a case

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\case\run_case_study.ps1 -Case Test1
```

- `-Case` names a case folder of the folder `case`: `cs4`, `Test1` to `Test6`, or a case of your own ("A new case" below). 
## Project structure

```text
.
├── README.md, pyproject.toml, requirements.txt, requirements_pinned.txt
├── run_workflow.ipynb                  # notebook entry point of the pipeline (PipelineConfig + run_pipeline)
├── case/                               # cs4 and Test1 to Test6 as workbooks with their drawings; run_case_study.ps1, show_runs.ps1
├── sketch2sim/
│   ├── config.py                       # models, decoding, timeouts (env-driven)
│   ├── llm.py                          # the only module that talks to the OpenAI API
│   ├── pipeline.py                     # the nine steps; CLI `python -m sketch2sim.pipeline`
│   ├── agents/                         # descriptor, validator, extractor, basis, instantiation,
│   │                                   # configuration, fixer, executor
│   ├── mixing_points_normalizer.py, splitting_points_normalizer.py, coupling_normalizer.py,
│   │   merge_simulation_scripts.py
│   ├── utils/                          # orchestration, logging, unit-view helpers
│   ├── RAG/                            # components_list.xlsx, mixture_recipes.txt, the retrieval code
│   ├── instructions/                   # hysys_template_base.py + the two instruction files
│   └── optim/                          # the optimization layer
│       ├── agents/                     # the LLM agents of the layer, their harness, instructions and handbook tables
│       ├── spec_loop/                  # the stages fork, d0 and loop: unit templates, proposed values, checked writes to HYSYS
│       ├── hysys/                      # the HYSYS session and the registry of verified COM members
│       ├── engine/                     # the search engine
│       ├── case_sheet/                 # the case workbooks and their conversion into JSON files
│       ├── results_page/               # the results page of a run
│       └── settings/                   # the settings workbook template and its loader
├── tools/
│   ├── sprint/run_case.py              # the chain command that the run script starts
│   ├── hysys_discover_com_api.py       # HYSYS COM probe with read-back (Windows; re-run on a new HYSYS version)
│   ├── hysys_probes/                   # the HYSYS probes of the layer and their results, the two cs4 cases among them
│   ├── optim/                          # the builder of the settings workbook template, and two scripts of the layer
│   ├── paper/                          # the audits of a run, and the tables and figures of the authors' paper on this layer
│   └── bench/                          # bench scripts
├── docs/
│   ├── HYSYS_COM_FACTS.md              # COM facts verified on Aspen HYSYS V11, incl. negative results
│   └── optimization/                   # the data contracts, COM facts and reference list of the layer
│       └── sprint/                     # the pages of the general chain and of the test sets, the development
│                                       # sheets (dev_cases/, oracle2/)
└── tests/                              # offline test suite (fake model layer); no API key needed
    ├── optim/                          # tests of the optimization layer
    └── paper/                          # tests of tools/paper

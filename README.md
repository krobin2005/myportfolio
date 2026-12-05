# Kyle Robin: Portfolio

**Live site:** https://krobin2005.github.io/myportfolio/

My personal portfolio, built for **DCS340** at Bates College. I'm a Digital & Computational Studies major (Psychology planned as a second major), the founder of Strayline, the Lead of AI and Machine Learning Research on AI for Smell in Professor Jason Castro's lab, and an NCAA Division I alpine skier.

The site is hand-coded in HTML, CSS, and vanilla JavaScript and hosted with GitHub Pages. It has no frameworks and no build step.

## What's on the site

- **About:** who I am and what pulls me between computing and the mind
- **Experience:** Strayline, AI research in the Castro Lab, the Bates Investment Club, and the BMA solar energy proposal
- **Projects:** two featured projects, **Strayline** (an AI detector for unseen network attacks, in progress) and **AI for Smell** (a software-run research lab that predicts odor from molecular structure), plus Scent to Art (a prize-winning hackathon project), Growing Neural Networks with Evolution (NEAT, DCS340 Project II), the Ski Racing-Line Optimizer (DCS340 Project III with Liam Baron), DNA transcription and translation, and this site. Each one opens its own page.
- **Learning Log:** my DCS340 work, from the optimization module to Project III (the ski racing-line optimizer), with links to the Colab notebooks and code
- **Resume:** a public copy of my resume (`Kyle_Robin_Resume.pdf`)
- **Athletics:** D1 skiing at Bates and international FIS racing
- **Skills and contact**

## DCS340 Optimization Module

The `dcs340/` folder holds my explorations from *Introduction to Classical Methods in Optimization*:

| File | What it does |
|---|---|
| `optimization_method_experimentation___homework_dcs340___sep_16,_2026.py` | **The Pumpkin Problem.** Finds the peak of a launched pumpkin's path with bisection and with Newton's method, then compares the two. |
| `2d_input_(3d_objects)_opptimization_intro.py` | **Finding the Bottom of the Bowl.** Minimizes a 2D paraboloid with Nelder–Mead, Newton's method (hand-derived gradient and Hessian), and my own gradient descent. |
| `torus.py` / `torus.png` | **Building a Torus.** Generates and renders a parametric 3D surface with NumPy and Matplotlib. |
| `optimizationIntroduction.py` | An early bisection-method sketch (in progress). |

The Python files were exported from Google Colab. Each one lists its original notebook link at the top.

## DCS340 Project II: NEAT

`dcs340/project2-neuroevolution/` holds my Project II work on NEAT (Stanley & Miikkulainen, 2002): gradient descent vs. NEAT on handwritten 7s and pole balancing, plus the class activity. The full project now lives in its own repo: **[krobin2005/neat-neuroevolution](https://github.com/krobin2005/neat-neuroevolution)**. The workflow in `.github/workflows/project2-neat.yml` runs the NEAT experiment on every push to that folder.

## DCS340 Project III: Ski Racing-Line Optimizer

`dcs340/project3-ski-racing/` holds the full project, built with Liam Baron: the simulator and optimizer code (`skiopt/`), tests, configs, the Gran Risa terrain and race data, every result report and figure (`docs/reports/`), the full report (`docs/REPORT.md`), the walkthrough notebook (`notebooks/walkthrough.ipynb`), team roles and GenAI disclosure (`docs/TEAM.md`), the proposal, and the 3D race video (`docs/media/gran_risa_race.mp4`). Start with its [README](dcs340/project3-ski-racing/README.md). It is a copy of our working repo, `krobin2005/ski-racing-line-optimizer`, which is private.

## Repo structure

```
myportfolio/
├── index.html     # home page content and structure
├── projects/      # a separate page for each project
├── style.css      # layout, colors, and responsive design (shared by every page)
├── script.js      # mobile menu, scroll animations, active nav link
├── images/        # photos used on the site
├── scent-to-art/  # Bowdoin–Bates–Colby Hackathon project
├── dcs109/        # DNA transcription & translation final project
├── dcs340/        # optimization module, Project II (NEAT) and Project III (ski racing-line optimizer)
└── .github/       # GitHub Actions workflow for Project II
```

## Running it locally

Clone the repo and open `index.html` in any browser:

```bash
git clone https://github.com/krobin2005/myportfolio.git
cd myportfolio
open index.html
```

## Built with

HTML, CSS, JavaScript, GitHub Pages, and Claude as a coding assistant.

## Contact

krobin@bates.edu · [LinkedIn](https://www.linkedin.com/in/kyle-robin-931415425/) · [GitHub](https://github.com/krobin2005)

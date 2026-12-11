# Applied Mathematics and Physics to Health Sciences

A book written collaboratively in LaTeX (XeLaTeX + `latexmk`) and edited in VS Code.
This README sets up, **from scratch on Pop!_OS**, an environment equivalent to Lucas's (macOS).

> Tested on Ubuntu 24.04 (the base of Pop!_OS 24.04). On Pop!_OS 22.04 the commands are the same;
> only package versions differ (see [Common problems](#common-problems)).

## What will be installed

| Component | Purpose |
|---|---|
| Git + GitHub | Version control and pair work |
| VS Code (official Microsoft `.deb`) | Editor |
| TeX Live (XeLaTeX), `latexmk`, Latin Modern fonts | Building the book |
| Pandoc | `vscode-pandoc` extension |
| R + `languageserver`, Python 3 | `REditorSupport.r` and `ms-python.python` extensions |
| 11 VS Code extensions | Read from `.vscode/extensions.json` |

The project settings (build recipe, output to `build/`, auto-build on save, word wrap,
`\n` line endings) already ship with the repository in `.vscode/settings.json` and `.latexmkrc`.
**You do not need to copy them.**

---

## 1. System and base tools

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl wget gpg apt-transport-https build-essential \
  software-properties-common dirmngr xdg-utils
```

## 2. Git and GitHub

```bash
git config --global user.name  "Your Name"
git config --global user.email "your-github-email@example.com"
git config --global init.defaultBranch main
git config --global pull.rebase true        # linear history when pulling your partner's work
git config --global core.autocrlf input     # keeps LF line endings, same as macOS
```

SSH key (needed to `push`):

```bash
ssh-keygen -t ed25519 -C "your-github-email@example.com"   # press Enter at every prompt
cat ~/.ssh/id_ed25519.pub
```

Copy the output and paste it at <https://github.com/settings/keys> ("New SSH key"). Then test:

```bash
ssh -T git@github.com    # should answer "Hi <user>! You've successfully authenticated"
```

> To `push`, Lucas must have added you as a collaborator on the repository
> (Settings → Collaborators).

Clone the project:

```bash
mkdir -p ~/projects && cd ~/projects
git clone git@github.com:lucashelal/05_book_applied_math_physics_health.git
cd 05_book_applied_math_physics_health
```

## 3. VS Code (official Microsoft repository)

Use the official `.deb`, **not** the Flatpak / Pop!_Shop version: Flatpak runs sandboxed and cannot see
the TeX Live, R and Python installed on the system.

```bash
# signing key
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
sudo install -D -o root -g root -m 644 microsoft.gpg /usr/share/keyrings/microsoft.gpg
rm -f microsoft.gpg

# repository
sudo tee /etc/apt/sources.list.d/vscode.sources > /dev/null <<'EOF'
Types: deb
URIs: https://packages.microsoft.com/repos/code
Suites: stable
Components: main
Architectures: amd64,arm64,armhf
Signed-By: /usr/share/keyrings/microsoft.gpg
EOF

sudo apt update
sudo apt install -y code
code --version
```

## 4. TeX Live, fonts and Pandoc

The preamble uses `polyglossia`, `fontspec`, `unicode-math`, `physics`, `siunitx`, `chemfig`, `mhchem`,
`chemformula`, `pgfplots`/`tikz`, `tocloft`, `titlesec`, `natbib` and the **Latin Modern OTF fonts**
(`lmroman10-regular.otf`, `latinmodern-math.otf`, etc.), which guarantee the same look on macOS and Linux.

```bash
sudo apt install -y \
  latexmk \
  texlive-xetex \
  texlive-latex-recommended \
  texlive-latex-extra \
  texlive-pictures \
  texlive-science \
  texlive-plain-generic \
  texlive-fonts-recommended \
  fonts-lmodern \
  pandoc
```

> **Important:** `texlive-plain-generic` is required and `apt` does **not** install it as a dependency.
> Without it, `chemfig` fails with `I can't find file 'simplekv.tex'`.
> (Heavy alternative, ~5 GB: `sudo apt install texlive-full`.)

## 5. R and Python (used by the extensions)

The book itself builds with LaTeX alone; R and Python are needed only so the `REditorSupport.r` and
`ms-python.python` extensions work.

### Python

```bash
sudo apt install -y python3 python3-pip python3-venv
```

### R (current CRAN version, not Ubuntu's)

```bash
# CRAN key and repository (uses your Pop!_OS's Ubuntu codename: jammy or noble)
wget -qO- https://cloud.r-project.org/bin/linux/ubuntu/marutter_pubkey.asc \
  | sudo tee /etc/apt/trusted.gpg.d/cran_ubuntu_key.asc > /dev/null
sudo add-apt-repository -y "deb https://cloud.r-project.org/bin/linux/ubuntu $(lsb_release -cs)-cran40/"

# system libraries for compiling R packages
sudo apt install -y r-base r-base-dev \
  libcurl4-openssl-dev libssl-dev libxml2-dev libfontconfig1-dev \
  libharfbuzz-dev libfribidi-dev libfreetype-dev libpng-dev libtiff-dev libjpeg-dev

# language server required by the R extension
sudo Rscript -e 'install.packages("languageserver", repos = "https://cloud.r-project.org")'
```

## 6. VS Code extensions

The official list is in `.vscode/extensions.json`. From inside the project folder:

```bash
cd ~/projects/05_book_applied_math_physics_health

python3 -c "import json; print('\n'.join(json.load(open('.vscode/extensions.json'))['recommendations']))" \
  | xargs -n1 code --install-extension

code --list-extensions     # check
```

Extensions installed by this command:

`GitHub.copilot`, `GitHub.copilot-chat`, `GitHub.vscode-pull-request-github`, `PKief.material-icon-theme`,
`James-Yu.latex-workshop`, `tecosaur.latex-utilities`, `Weijie-Zhong.latex-realtime-preview`,
`ChrisChinchilla.vscode-pandoc`, `redhat.vscode-yaml`, `REditorSupport.r`, `ms-python.python`.

Then open VS Code and sign in to **GitHub** (Copilot and Pull Requests): account icon at the bottom left →
*Sign in with GitHub*.

## 7. First build

`build/` is not tracked by Git (`.gitignore`), and `\include{chapters/...}` requires the subfolders to
exist inside it. **Create them once** before building:

```bash
cd ~/projects/05_book_applied_math_physics_health
mkdir -p build/chapters build/frontmatter build/backmatter
```

Build from the terminal (uses `.latexmkrc`: XeLaTeX, output in `build/`):

```bash
latexmk main.tex           # produces build/main.pdf
latexmk -pvc main.tex      # rebuilds on every change (Ctrl+C to quit)
latexmk -c                 # removes auxiliary files, keeps the PDF
latexmk -C                 # removes everything, including the PDF
```

Build from VS Code: run `code .`, open `main.tex` and save (`Ctrl+S`). The **XeLaTeX (latexmk)** recipe
runs automatically on save (`autoBuild.run: onSave`) and the PDF opens in an editor tab.
Manual build: `Ctrl+Alt+B`. Jump from text to PDF and back (SyncTeX): `Ctrl+Alt+J` / `Ctrl+Click` in the PDF.

Expected warnings while the chapters and the `.bib` are empty: `Empty 'thebibliography'` and warnings from
`unicode-math`/`siunitx`/`mhchem`. These are not errors.

## 8. Environment check

Paste this whole block. Everything should show `ok`:

```bash
echo "== Versions =="
lsb_release -ds; git --version; code --version | head -1
xelatex --version | head -1; latexmk -v | sed -n 2p
pandoc --version | head -1; R --version | head -1; python3 --version

echo "== LaTeX packages =="
for f in polyglossia fontspec unicode-math physics siunitx chemfig mhchem chemformula \
         pgfplots tocloft titlesec enumitem fancyhdr natbib mathtools booktabs; do
  kpsewhich "$f.sty" > /dev/null && echo "ok       $f" || echo "MISSING  $f"
done
kpsewhich simplekv.tex > /dev/null && echo "ok       simplekv" || echo "MISSING  simplekv (texlive-plain-generic)"

echo "== Latin Modern fonts =="
for f in lmroman10-regular.otf lmsans10-regular.otf lmmono10-regular.otf latinmodern-math.otf; do
  kpsewhich "$f" > /dev/null && echo "ok       $f" || echo "MISSING  $f (fonts-lmodern)"
done

echo "== VS Code extensions =="
python3 -c "import json; print('\n'.join(json.load(open('.vscode/extensions.json'))['recommendations']))" \
  | while read -r e; do
      code --list-extensions | grep -qi "^$e$" && echo "ok       $e" || echo "MISSING  $e"
    done
```

The final test is to build the book (section 7) and get `build/main.pdf`.

## 9. Working as a pair

To avoid conflicts, each person works on different files (one chapter in `chapters/` each)
and always syncs before starting and when finishing:

```bash
git pull                         # before starting (already rebases, see section 2)
git add chapters/02-biomechanics.tex
git commit -m "ch02: add kinematics section"
git push                         # when done
```

Good practices:

- Small commits, with messages prefixed by the chapter (`ch02:`, `bib:`, `styles:`).
- Changes to `styles/preamble.tex`, `styles/macros.tex`, `main.tex` and `.vscode/` affect both of you: warn each other first.
- References: only in `bib/references.bib`, one entry at a time, sorted by key.
- Do not commit PDFs or `build/` (already ignored). The PDF is generated locally.
- Optional, for review by *pull request*: one branch per chapter (`git switch -c ch03-hemodynamics`)
  and open the PR with the *GitHub Pull Requests* extension.

## Common problems

| Symptom | Cause and fix |
|---|---|
| `I can't find file 'simplekv.tex'` | `texlive-plain-generic` is missing (section 4). |
| `I can't write on file 'chapters/01-introduction.aux'` | The `build/` subfolders are missing (section 7). |
| `The font "lmroman10-regular.otf" cannot be found` | Install `fonts-lmodern` and run `sudo mktexlsr`. |
| `File 'xxx.sty' not found` | Find the package with `apt-file search xxx.sty` (`sudo apt install apt-file && sudo apt-file update`) or use `texlive-full`. |
| R extension cannot find `languageserver` | Repeat the last command of section 5; restart VS Code. |
| `code: command not found` | Redo section 3 and open a new terminal. |
| Pop!_OS 22.04: LaTeX package seems too old | Ubuntu 22.04 ships TeX Live 2021; the book builds, but there may be minor version differences (e.g. `siunitx`). Compare `xelatex --version` on both computers. |
| Auto-build does not trigger | Check that `latex-workshop.latex.autoBuild.run` is `onSave` and that you opened the **project folder** (`code .`), not a single file. |

## Keeping both environments identical

- New extension? Add its ID to `.vscode/extensions.json` and commit; your partner reruns the command from section 6.
- New LaTeX package in the preamble? Record the matching `apt` package here (find it with `dpkg -S $(kpsewhich name.sty)` on a machine that already has it).
- Project configuration change? It goes in `.vscode/settings.json` (versioned), never in the user's global settings.
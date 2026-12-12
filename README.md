# SoftballTeamRoster

Streamlit roster and batting-order manager for the “Shady Sluggers” softball team, with local JSON persistence: edit players, positions, and alternates, and view a batting-order page. Data is stored locally in `roster_data.json`.

Status: hobby project.

## Features

- Roster Management page: add players with a default position, edit position and alternate, reorder (up/down), remove
- Positions: Pitcher, Catcher, First Base, Second Base, Third Base, Shortstop, Left Fielder, Center Fielder, Right Fielder
- Batting Order page: read-only list of current roster order with position and optional alternate
- Mobile-friendly layout (custom CSS); in-app version label 1.2
- Persistence via `roster_data.json` (`roster`, `positions`, `alternates`); empty starter file ships with the repo

## Requirements

See `requirements.txt`:

- streamlit

`requirements.txt` does not pin a version, but the app calls `st.rerun()`, which requires Streamlit 1.27 or later. If an older Streamlit is already installed, upgrade it with `pip install "streamlit>=1.27"`.

## Setup

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

No API keys required.

## Usage

```bash
streamlit run SoftballTeamRoster.py
```

Use **Roster Management** to edit the team and **Batting Order** to view the current order.

## Data storage and privacy

- Data live in `roster_data.json` in the working directory (the directory you launch `streamlit run` from). Changes save immediately to that file; there is no database and no user accounts.
- The app is single-user: every browser session reads and writes the same file, so anyone who can open the app can edit or remove players.
- On Streamlit Community Cloud (or any host with an ephemeral filesystem) the file is not persistent: edits are lost when the app restarts or is redeployed.
- The checked-in `roster_data.json` starts empty (`{"roster": [], "positions": {}, "alternates": {}}`). Because the file is tracked by git, saving a real roster and then committing would publish teammates' names. Do not commit real rosters; keep your local changes out of commits (for example with `git update-index --skip-worktree roster_data.json`).

## Known issues

- Player names and alternates are inserted into HTML without escaping on the Batting Order page (`st.markdown(..., unsafe_allow_html=True)`), so names containing characters such as `<` or `&` may display incorrectly.
- Player names are used as keys, so two players cannot share the same name (the app shows an error for duplicates).
- Streamlit version is not pinned in `requirements.txt` (see Requirements).

## License

Released under the [MIT License](LICENSE).

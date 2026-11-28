# Sky Categoriser

A free, open source quiz for **Sky: Children of the Light**. Answer a few multiple-choice questions and find out whether you are a moth or a veteran, and which type you are.

- Moth types: Anxious, Enduring, Excited, Exploring, Experimental
- Veteran types: Apex, Aviator, Builder, Runner, Echo, Ethereal, Explorer, Guide, Herbalist, Nester, Nexus, Tracer, Singularity

## Run it
Open `index.html` in any browser. No build step and no backend.

## Edit the quiz
All questions, scores, descriptions and rarity percentages are in the `<script>` block of `index.html`:
- `GATE`: the questions that decide moth or veteran
- `MOTH_Q` / `VET_Q`: the questions for each group (`["answer text", {type: points}]`)
- `MOTH` / `VET`: names and descriptions
- `RARITY`: estimated share of veterans per rank

## Host it free (GitHub Pages)
1. Create a public repo named `sky-categoriser` and upload these files.
2. Settings, then Pages, then deploy from the `main` branch, root folder.
3. Your site appears at `https://YOURNAME.github.io/sky-categoriser/`.

## Disclaimer
Unofficial fan project. Not affiliated with thatgamecompany. Sky icons belong to their owners.

## Licence
Code: MIT (see LICENSE).

# UMich Virtual Optics Textbook and Lab

An interactive optics companion built for EECS 438 at the University of Michigan: a 3D textbook that follows Pedrotti's *Introduction to Optics*, optics simulations, and pages that set the course's lab results beside simulation and theory.

**Open the site:** https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/

## What is in this repository

- `index.html`: the site itself, about 0.9 MB. It opens fast because it carries only what the first page needs.
- `assets/js/`: parts that load the first time they are used: each lab's records and pictures (one file per lab), the 3D textbook and the charting library (Plotly).
- `assets/img/`: simulation thumbnails and the screens of the home page tours, loaded when they come into view. The lab card pictures are drawn inside `index.html` and follow the light and dark themes.

There is nothing to install or build. The site runs in a current desktop or mobile browser with WebGL turned on. It also works when the folder is opened from disk.

On a first visit the home page offers three short tours (Read, Explore, Lab); each one unlocks its part of the site, and Skip unlocks everything. A link straight to a page is never covered, so links can point straight at a page, for example `#ch-14` (Chapter 14), `#lab1-t3` (Lab 1, Task 3) or `#lab6-t1` (Lab 6, Task 1).

## Updating the site

Replace `index.html` and the whole `assets` folder with the new export, then commit. File names in `assets` change whenever their content changes, so delete the old `assets` folder first rather than merging into it. GitHub Pages republishes within a few minutes; if the old version still shows, reload the page without the cache.

## Notes

Chapter titles and page numbers follow Pedrotti, Pedrotti and Pedrotti, *Introduction to Optics*, 3rd ed. The chapter summaries, simulations and drawings were written for this site. Lab readings come from EECS 438 lab sessions. Lab 1 (geometric optics) shows Zemax results and paraxial theory only; no bench readings came with it. The fiber vibration sensor and SEA-SPIDER team projects are simulations (Python and Zemax) with no bench measurements.

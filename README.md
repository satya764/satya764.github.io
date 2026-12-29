# satya764.github.io

My portfolio: https://satya764.github.io

One static page, no build step. GitHub Pages serves it from `main`.

- `index.html`: the page, its CSS and the project demos
- `resume.pdf`: resume for forward deployed and AI engineer roles (healthcare, finance)
- `resume-av.pdf`: resume for self-driving roles
- `img/`: avatar and project screenshots
- `fonts/`: Archivo and IBM Plex Mono (SIL Open Font License, see `fonts/LICENSE-*.txt`)
- `og.png`: link preview image, 1200 x 630

The demos on the page are replays of real runs from the project repos. They don't call any server:

- [radiology-it-sandbox](https://github.com/satya764/radiology-it-sandbox)
- [sec-research-agent](https://github.com/satya764/sec-research-agent)
- [freshfin](https://github.com/satya764/freshfin)
- [scenario-miner](https://github.com/satya764/scenario-miner)

Run it locally:

```
python3 -m http.server 8822
```

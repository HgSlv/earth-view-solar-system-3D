# Solar System Explorer

An interactive 3D solar system seen from Earth, built with Three.js, TypeScript and Vite.

**[Open the live demo](https://hgslv.github.io/earth-view-solar-system-3D/)**

![Earth surrounded by its active satellites](docs/screenshot.png)

- **Satellites:** about 17,000 active satellites from a [CelesTrak](https://celestrak.org) snapshot, coloured by orbit (blue: low, green: medium, orange: geostationary).
- **Moon, ISS and Hubble:** the Moon is at its true distance and tidally locked. The ISS and Hubble models are scaled up so you can spot them.
- **Planets:** elliptical orbits and axial tilt.

Drag to orbit. Scroll to zoom in on the satellites, or out to find the Moon.

## Getting started

You need Node.js.

```bash
npm install
npm run dev      # start the dev server
npm run build    # build for production
```

Refresh the satellite snapshot with `node scripts/update-satellites.mjs`.

## Credits

- Based on the solar-system example in [SuboptimalEng's three-js-games](https://github.com/SuboptimalEng/three-js-games), which the Earth, Mars and Venus textures also come from.
- The Moon, Sun, Mercury and stars textures are from [Solar System Scope](https://www.solarsystemscope.com/textures/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

## License

Shield: [![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

This work is licensed under a
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg

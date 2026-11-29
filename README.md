# MD Starter

A single-page tool that prepares GROMACS molecular dynamics runs and compares the results.

1. Load a PDB file and review warnings.
2. Choose where to run (Google Colab, Linux/WSL, macOS) and the simulation settings, including replicates and seeds.
3. Copy the generated notebook cells or script, and the commands that create `.xvg` result files.
4. Drop the `.xvg` files to compare conditions with replicate-level statistics, and download a black-and-white bar chart.

Everything on the page runs in the visitor's browser. The page makes no network requests and sends no data.
(Running the simulation in Google Colab is a separate step: there the structure goes to Google.)

## Files

- `index.html`: the whole application (no build step, no external files or libraries)
- `LICENSE.txt`: terms of use (free for non-commercial research and education). The same notice is at the top of `index.html`.
- `_headers`: security headers for Cloudflare Pages. The Content-Security-Policy blocks all network requests and external resources, which enforces the privacy statement above.

## Deploy to Cloudflare Pages (Direct Upload)

Dashboard (no tools needed):
1. Cloudflare dashboard > Workers & Pages > Create > Pages > Upload assets (drag and drop).
2. Name the project, then drop this folder (it must contain `index.html` at the top level; `_headers` goes in the same folder).
3. Deploy. The site is served at `https://<project-name>.pages.dev/`.

Command line:
```
npx wrangler pages deploy ./site --project-name md-starter
```

To update, upload the new `index.html` the same way (a new deployment). A custom domain such as `dev.example.com` can be added afterwards under the project's Custom domains tab.

Menu names in the Cloudflare dashboard change from time to time; the Cloudflare documentation ("Pages > Get started > Direct Upload") is the reference.

## License

Free for non-commercial research and education; see `LICENSE.txt`. Output you generate with the tool may be used freely, including in publications.

## Notes

- The tool prepares commands and settings. Review everything before running it, and check results against your own system.
- GROMACS is a separate project (GPL/LGPL). This tool is independent and not affiliated with or endorsed by it.
- Checked so far on one real run: Google Colab, CPU, GROMACS 2026.3, a 5-residue peptide. GPU runs, Linux/macOS scripts and larger systems are not yet verified.

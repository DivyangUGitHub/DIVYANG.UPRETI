# Setup
1. Create a new public repository named exactly `DivyangUGitHub` on the `DivyangUGitHub` account. Do not use the existing fork as the profile repository.
2. Upload the contents of this ZIP to its root, including the hidden `.github` directory. Use the `main` branch.
3. In Settings > Actions > General enable actions and read/write workflow permissions if available.
4. In Actions > Update profile art > Run workflow, run the first refresh. Check its log. The graph uses public GitHub contribution data; the initial blank grid is not a verified zero count.
5. Set `source-photo.png` as your profile avatar manually if desired.

## Customization
- README.md contains all clickable destinations. Project cards currently link to filtered repository listings because exact repository URLs were not verified. Replace them with direct URLs when published. LinkedIn URL was found publicly; verify it is yours. No portfolio domain or Instagram URL was assumed.
- scripts/render_readme_cards.py contains the editable bio, three focus tiles and project labels. These are editorial topics rather than measured audience or business statistics.
- Existing SVGs contain embedded typefaces inherited from the supplied design; retain the cards directory when regenerating. Instrument Serif, Geist, and Geist Mono are SIL Open Font License 1.1 fonts.
- Original design source: https://github.com/AVIVASHISHTA29/AVIVASHISHTA29. No repository license was included in the provided ZIP; confirm permission before public redistribution of adapted original code/art.
- To regenerate locally: `python -m pip install -r scripts/requirements.txt`, `python scripts/fetch_contributions.py`, `python scripts/render_readme_cards.py`. For the portrait: `python scripts/make_ascii_svg.py`.

# Implementation prompt for Output and Band Limits

Work in `/Users/lbussy/GitHub/WsprryPi-Docs`. Implement one operator reference that answers “Can this output run my band and mode, and what power was actually measured?” Follow AGENTS.md and the local sphinx-doc-structure skill, using this repository’s MyST Markdown conventions. Check Git status first, preserve existing work, and stay on the current branch. Do not stage, commit, push, publish, or change any other repository.

## Deliverable and boundaries

Create `docs/Advanced_Operations/output.md` with the H1 `Output and Band Limits`. Use `../WsprryPico-Docs/docs/reference/output.md` and its index as read-only examples of organization, evidence presentation, and discoverability. Keep the scope to local WsprryPi outputs. Link to the Pico manual for Pico operation. Do not import Pico firmware limits, pin choices, defaults, or qualification results into the Pi policy.

Limit authored changes to 13 Markdown files at most, comprising the new page, About, RF and Electrical Reference, and the ten referring pages listed under Link migration. All subsequent documentation paths are relative to `docs/`. Leave application code, UI, themes, CSS, assets, extensions, tests, build configuration, release instructions, and unrelated prose alone. Do not take new measurements, access hardware, transmit, install software, or change external backlinks. Use direct, impersonal prose, one physical line per paragraph, Oxford commas, exact control labels, and existing units and terminology. Describe current behavior without editorial history.

## Reading path and content ownership

1. In `index.md`, add `Advanced_Operations/output` once in the **Advanced and Reference** toctree immediately after `About_WSPR/index`, before `Advanced_Operations/index`. Keep the existing depth and navigation structure. Link the page by title from **Start with one station** before installation. Do not add a second toctree entry.
2. Open with a short choice between legacy GPIO, Pi 5 RP1 GPCLK, and external Si5351. Put the filtering, suitable load, attenuation, and equipment protection warning before any output guidance. Link to the electrical reference. Distinguish model compatibility, frequency generation, software qualification, measured power, and operating authorization.
3. Move the qualification matrix, legend, numbered exceptions, and relevant testing cautions from `About_Wsprry_Pi/index.md`. On the new page use `## Transmitter qualification` containing `### Band qualification` and the table. Preserve the existing qualification-status spans and modifiers. The nested IDs `#transmitter-qualification` and `#band-qualification` on the new page match the existing CSS. Use readable status text independent of color. Keep model compatibility, GPIO clock profiles, and attribution in About. Remove the old qualification parent and child headings from About, promote GPIO clock profiles to H2, and adjust introductory claims and references to tables below so the retained page makes sense and links directly to the new matrix.
4. Follow with **Direct GPIO output** and **Si5351 output**. For each, explain numeric capability, drive settings, and measured power. Link to the existing clock profiles, transmitter controls, canonical bands, command-line permissions, and GPIO signal-quality findings where relevant. Keep detailed configuration, wiring, and troubleshooting procedures in their current guides.
5. Move both measurement sections from `Advanced_Operations/rf_electrical.md` under the corresponding output headings. Keep the names **Measured bare-GPIO power** and **Measured bare-Si5351 power**. Nest each Pi model one level deeper. Retain the electrical reference’s PWM, filtering, wiring, supply, isolation, and protection material, including all cautions. Link naturally from retained drive guidance to the new measurements.

## Technical evidence and acceptance criteria

Read the WsprryPi application sources without changing the adjacent checkout. The research baseline is WsprryPi/WsprryPi `devel` at `acba37ed59fb5b374f02fddaf1216870b9401883`. Check the current WsprryPi application devel SHA and inspect that revision consistently using read-only Git or GitHub access. The adjacent working tree may lag. If the live revision cannot be verified, use the pinned revision and disclose the limitation. Resolve differences against the owning implementation and tests, report material drift, and flag any unresolved claim instead of guessing. Keep research details in the completion report.

- Check `src/Band-Lookup/include/amateur_band_catalog.hpp`, `src/band_lookup.cpp`, `src/WSPR-Transmitter/src/gpio_band_policy.hpp`, and `src/tests/{gpio_band_policy_test,band_lookup_correlation_test,wspr_band_catalog_test}.cpp`. Cover every recognized band exactly once in one matrix with columns for 500 MHz PLLD, Pi 4 BCM2711, Pi 5 RP1, and Si5351. Identify the models associated with each profile. Compare WSPR, TONE, QRSS, FSKCW, and DFCW individually.
- Define Qualified, Untested, Unqualified, and Unavailable. Reserve Partial for mixed qualified and nonqualified modes. Spell out differing blocked states in cells or numbered notes. Explain which states are blocked by default, when experimental permission applies, and why it cannot extend hardware limits. Outside the catalog both `--allow-unqualified-frequency` and `--allow-non-amateur-frequency` are required. Distinguish catalog membership, presets, and authorization. Explain WSPR dial versus emitted tones and both frequencies for FSKCW and DFCW. Explain that each required RF frequency must meet the limits. Do not present a test carrier as a dial preset or add live transmission examples.
- At the baseline there are 19 bands. Exclude 22 m from current qualification. Include 8 m and 5 m despite the absence of built-in WSPR dial presets. On 500 MHz GPIO at 2200 m and Pi 4 GPIO at 6 m, WSPR is unqualified and the other four modes qualify. Preserve the Pi 4 oscillator exception on 2200 m. Use these additional baseline checks for the effective operator result. Where policy alone would allow an override but a hard backend limit prevents output, show Unavailable and explain the limit. Keep the distinction visible in the legend.
  - For 500 MHz GPIO, 12, 8, 6, 5, and 4 m are Unqualified for WSPR and Untested for the other four modes. The 2 m band exceeds this profile’s direct ceiling.
  - For Pi 4, 12, 8, 5, 4, and 2 m are Unqualified for all five modes.
  - For Pi 5, 12 m is Qualified, 8 and 5 m are Untested, 6 and 4 m are Unqualified, and 2 m is Unavailable.
  - For Si5351, 8 and 5 m are Untested. The other catalog bands through 2 m are Qualified. The 1.25 m and 70 cm bands are Unavailable on every output. Confirm remaining cells from source.
- Under `src/WSPR-Transmitter/src/`, check `wspr_transmit_backend_rpi.cpp`, `rp1_gpclk_transmit_backend.cpp`, `rp1_gpclk_planner.hpp`, `wspr_transmit_backend_si5351.cpp`, and `si5351_planner.hpp`. Explain the nominal capability envelopes, including the Pi 4 alternate parent. The baseline approximate ranges are 122.07 kHz–100 MHz, 13.18 kHz–150 MHz, 3.05 kHz–100 MHz, and 7,812.5 Hz–200 MHz respectively for the four matrix columns. Treat these as outer bounds subject to planner, mode, and policy checks. Avoid implying continuous usable coverage, harmonic operation, or hardware qualification throughout.
- Verify nominal drive mappings against `User_Interface/Setup/Transmitter/index.md`. Check legacy codes 0–7 against 2–16 mA in 2 mA steps for the 500 MHz profile and 1–8 mA in 1 mA steps for Pi 4. Check RP1 choices of 2, 4, 8, and 12 mA and Si5351 levels 1–4 corresponding to 2, 4, 6, and 8 mA. Identify CLK0 as the measured connector without implying a fixed Pi TX Output. Separate retained settings, actual active output, nominal electrical drive, measured RF power, and reported WSPR dBm.
- Preserve all five measurement sets and ten existing graphs, including alt text, captions, numerical results, carrier tables, drive settings, dates, attribution, instruments, fixture details, versions, sampling, and caveats. Check Model A+ GPIO20, Zero 2 W GPIO4, Pi 4 GPIO4, Pi 5 GPIO4, and QRP Labs Rev. 6 Si5351A CLK0 with a 25 MHz TCXO controlled by a Pico 2 W. Keep historical 22 m test points and selector observations separate from current catalog status. Preserve outbound Pico evidence links. Explain sensor-input readings, harmonic contribution, calibration, and documented measurement limitations. Avoid inferring filtered antenna power, compliance, decode performance, or guaranteed power from these sweeps.

## Link migration

Update the actual referring prose and relative MyST targets. Leave no obsolete headings, compatibility labels, stubs, redirects, or placeholder sections for moved content. Do not edit WsprryPico-Docs. Report the known external Pico link to the old RF measurement fragment as an external follow-up only.

Replace the old About band-table target in these nine Markdown files with the correctly relative path to `Advanced_Operations/output.md#band-qualification`.

- `index.md`
- `requirements.md`
- `Install/index.md`
- `Install/beta7.md`
- `Install/macos_si5351.md`
- `User_Interface/Setup/Transmitter/index.md`
- `Command_Line_Operations/transmitter_backends.md`
- `Advanced_Operations/ini_configuration/transmitter_backends.md`
- `Advanced_Operations/rp1_gpclk.md`

The tenth referring page, `FAQ/why_12m_looks_noisy.md`, points to About’s parent qualification section. Link directly to the new table, scope the decode requirement to WSPR, correct the blanket 6 m claim and “table below” wording, and preserve the scope of the conducted findings. In the UI transmitter and command-line backend pages also retarget the measured GPIO links to `Advanced_Operations/output.md#measured-bare-gpio-power`. Check surrounding link descriptions, including model-only links in requirements and the first step on the home page. Update references to numbered notes if their numbering or scope changes. Keep links to retained subjects intact. Search all operator sources for other references to moved content and report any outside the allowed files.

## Verification and completion

From the repository root, capture a baseline before editing and repeat after editing with the same full build.

```bash
source docs/.venv/bin/activate
python -m sphinx -E -a -b html -n -W --keep-going docs docs/_build/html
```

Inspect source and rendered HTML. Verify sidebar order, a single toctree parent, a working starter link, all migrated relative URLs and fragment IDs, no local links to removed fragments on the old pages (check the path and fragment together, excluding external URLs and CSS selectors), and unique section IDs on each changed page. Confirm the status styling and readable matrix on desktop and narrow screens, with no page-wide overflow. Verify all ten graphs resolve, retain correct captions and alt text, and appear once each. Compare the five measurement sets against the original and check every band, profile, and mode against the selected source revision. Run the existing image delivery tests with the activated interpreter using `TMPDIR="$PWD/docs/_build" python -m unittest discover -s tests -p "test_image_delivery.py"` after the build creates that directory. Compare build warnings to baseline and resolve all introduced failures without suppressions. Run `git diff --check` and `git status --short`. Inspect the full diff and the untracked page separately for whitespace and content because Git diff omits new untracked files. Preserve unrelated changes and never edit generated output by hand.

Review the complete implementation adversarially for omissions, contradictory policy, misleading measurement claims, lost cautions, broken links, and scope creep. Fix in-scope findings and repeat the full assessment until clean. Rebuild after fixes and rerun the checks on the final state. Leave unrelated pre-existing failures alone and document them. Report files changed, source revision, checks and outcomes, any baseline warnings, unresolved discrepancies, inaccessible checks, and the external backlink impact. Do not claim hardware testing or publication. Leave the work uncommitted and unpushed.

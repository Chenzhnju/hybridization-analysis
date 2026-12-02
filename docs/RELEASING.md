# Publishing the verification package

The repository root is the directory containing `verify.py`, `README.md`, and `certificates/`. The GitHub repository is [hybridization-analysis](https://github.com/Chenzhnju/hybridization-analysis).

## Updating a companion manuscript

Register the new manuscript and its fingerprints in [DOCUMENT_VERSIONS.json](DOCUMENT_VERSIONS.json). Synchronize the report version in `verification_io.py` and record a fresh verification run in `reference_reports/`. Regenerate `SHA256SUMS` and run the checks below before committing. The SciPost companion cites the published `v31.2` software and Release 31 certificates in Ref. [24].

## Publishing a software release

1. Start from the current `main` branch of the existing repository. Prepare the release changes and set the software version in `verification_io.py` and `CITATION.cff`. Set `date-released` in `CITATION.cff` to the publication date.
2. Run the verification and refresh the reference reports as described below. Stage the intended release files, including additions and deletions, then run `python tools/update_manifest.py`. Review and stage the resulting `SHA256SUMS`.
3. Run the four commands below on the release candidate. Commit and push the verified files, then confirm that all GitHub Actions jobs passed for that commit.
4. If using Zenodo, connect the repository before publishing the GitHub release. Use the DOI issued for that release in the manuscript's software reference.
5. Create a new tag for the software version at the verified commit and publish a GitHub release from that tag. Build the attached ZIP from the tagged commit and adapt the release notes below. Download and extract the published ZIP, then run the same four checks on it.

```console
python verify.py --check-integrity
python verify.py
python -m unittest discover -v
python worked_examples.py
```

The maintainer command `tools/update_manifest.py` uses Git's tracked-file list and each file's current bytes. Include the refreshed manifest in the same commit as the changes. Generated reports and caches are ignored by Git. If verification source or certificates change, run `python verify.py`, copy the matching summary and three stage reports into `reference_reports/`, and update `release_validation.json` before regenerating the manifest.

The `v31.2` release text provides a template for future release notes.

> Exact verification software for Appendix D of *Hybrid correlation generation with finite shared randomness* by Zihan Chen, Shengjun Wu, and Zeng-Bing Chen.
>
> Version 31.2 uses the Release 31 certificates. The verification checks 49 support orbits, 2,744 global leaves, 467 local leaves, and 16,996 local row bounds, and rejects 18 invalid controls. The package includes 23 regression tests and two worked examples.
>
> This distribution includes an MIT license, software citation metadata, fixed LF line endings, Git ignore rules, refreshed checksums and reference reports, and a GitHub Actions workflow for Windows and Ubuntu. Python 3.8 or later is required. The verifier uses the Python standard library.

Repository URLs and DOIs can be added after they have been assigned. The existing manuscript reference can retain its connection to the Release 31 certificates while specifying software version 31.2 and the archived version DOI.

Official instructions cover release creation, software citations, and DOI archiving. [GitHub releases](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository), [CITATION.cff](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-citation-files), [Zenodo integration](https://docs.github.com/en/repositories/archiving-a-github-repository/referencing-and-citing-content).

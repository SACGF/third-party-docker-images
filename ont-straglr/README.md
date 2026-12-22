# ONT Straglr

This image contains the Straglr version used by ONT in their `wf-human-variation`. It is a slightly [modified fork](https://github.com/philres/straglr) of the original Straglr from 2023.

This versions output is more compatible with the Geneyx tool as the original Straglr has been significantly updated and now outputs quite a different format. 

The image installs the fork at a fixed commit (`REPO_TAG` in the `Dockerfile`). The build applies `reference-newline.patch`, which adds the missing newline after the `##reference` VCF header line. The `molgenis/straglr` fork has the same fix, but it also changes the VCF output.

The `conda.yml` file pins the versions of the `1.4.5-2` image.

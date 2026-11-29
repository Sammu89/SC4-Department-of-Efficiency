# Verified DLL builds and provenance

## Attested rebuild of the existing v1.0.3 (29 November 2026)

The **primary download** of [v1.0.3](https://github.com/Sammu89/SC4-Department-of-Efficiency/releases/tag/v1.0.3) was replaced with a freshly compiled, attested copy of the unchanged public 1.0.3 source. The previous ZIP is retained on the same release as `Department_of_Efficiency_1.0.3_original_unattested.zip`.

- [Successful build / attestation / release run](https://github.com/Sammu89/SC4-Department-of-Efficiency/actions/runs/46213632360).
- [Provenance attestation](https://github.com/Sammu89/SC4-Department-of-Efficiency/attestations/73587454).
- [Exact one-off workflow source](https://github.com/Sammu89/SC4-Department-of-Efficiency/blob/fad143566f1c5c1c9e687589566f3de74f7d7ba8/.github/workflows/backfill-v1.0.3.yml).
- Main ZIP digest: `sha256:60f3580dba65cefc942304968758f81d03291f3473b4ada3b3547dce848813b7`.
- Original legacy ZIP digest: `sha256:0f817c3a9505299d934671139dedbe2f26f082ad4523aeaa3251dc1409f130ad`.

To verify the new v1.0.3 ZIP or its extracted DLL:

```sh
gh attestation verify Department_of_Efficiency_1.0.3.zip --repo Sammu89/SC4-Department-of-Efficiency --source-digest fad143566f1c5c1c9e687589566f3de74f7d7ba8 --deny-self-hosted-runners
gh attestation verify DepartmentEfficiency.dll --repo Sammu89/SC4-Department-of-Efficiency --source-digest fad143566f1c5c1c9e687589566f3de74f7d7ba8 --deny-self-hosted-runners
```

This one-off provenance **was signed in this repository**, after using memo33's pinned reusable workflow for the build. For the *future* tagged-release workflow below, the signing workflow is memo33's. The original 1.0.3 binary was **not** retroactively attested. The rebuilt binary has passed compilation and provenance verification, but **has not been tested in-game**.


Starting with the **first future release using this workflow**, the Department of
Efficiency DLL is built from this **public repository** using GitHub-hosted Windows
runners, CMake and MSVC for **Win32/x86**. The build and attestation use the
[reusable workflow by memo33](https://github.com/memo33/sc4-dll-actions),
pinned to commit `089439ad8b5147ebb83759db3bd66cda46ae070a`.

This does **not** change the game's plugin installation: the ZIP contains the
three files `DepartmentEfficiency.dll`, `DepartmentEfficiency.dat`, and
`DepartmentEfficiency.ini` at the root.

## For maintainers

1. Complete all development and in-game release tests in the private
   `Sammu89/SimCity4Mod` project. Synchronize and review the public `source/`,
   `CMakeLists.txt`, `release/DepartmentEfficiency.dat` and
   `release/DepartmentEfficiency.ini` before approving a release.
2. Check that `project(DepartmentEfficiency VERSION X.Y.Z ...)` matches the
   intended release tag `vX.Y.Z`. The tracked `release/DepartmentEfficiency.dll`
   is **not** repackaged: the workflow compiles a fresh DLL from public source.
3. Open a pull request to validate compilation and the exact three-file package
   inventory. A PR/manual run builds a ZIP but **does not sign or publish** it.
4. After reviewing and merging, push the approved tag `vX.Y.Z` to the public
   repository. The reusable workflow builds, attests the ZIP and its DLL,
   verifies the ZIP's provenance and creates a **draft GitHub Release**.
5. Review the attached ZIP and attestation and complete required in-game tests
   before **manually** publishing the draft. Never repackage/recompress the ZIP
   after it has been attested: that would change its digest.
   
The tag build does not itself run the private project's CTest suite or SimCity 4.
The published `.dat` and `.ini` come from version-controlled `release/`.
The attestation covers the ZIP bytes and the compiled DLL; it does **not**
independently prove the provenance of the game-derived assets inside the DAT.

## For players: verify the exact file you downloaded

Install [GitHub CLI](https://cli.github.com/) and use the commands below,
substituting the downloaded ZIP filename or the DLL extracted from it:

```shell
gh attestation verify Department_of_Efficiency_vX.Y.Z.zip --repo Sammu89/SC4-Department-of-Efficiency --deny-self-hosted-runners --signer-repo memo33/sc4-dll-actions --signer-digest 089439ad8b5147ebb83759db3bd66cda46ae070a
gh attestation verify DepartmentEfficiency.dll --repo Sammu89/SC4-Department-of-Efficiency --deny-self-hosted-runners --signer-repo memo33/sc4-dll-actions --signer-digest 089439ad8b5147ebb83759db3bd66cda46ae070a
```

You can also inspect attestation records at:
https://github.com/Sammu89/SC4-Department-of-Efficiency/attestations

Successful verification links the file to a public source commit and the
declared GitHub build workflow. It does **not** promise the software is free
of defects or vulnerabilities, nor that an independent build would be
byte-for-byte identical. **The legacy original v1.0.3 binary is not retroactively attested.**

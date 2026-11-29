# Verified DLL builds and provenance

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
byte-for-byte identical. **Existing v1.0.3 binaries are not retroactively
attested by this workflow.**

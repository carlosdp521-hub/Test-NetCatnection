# Windows release checklist

1. Build from a clean checkout on Windows using `Crear_EXE.bat` (Python 3.12 recommended).
2. Confirm that the unit tests pass and the executable is created at `dist/Test-NetCatnection.exe`.
3. Run the generated executable. Confirm the icon, minimize/restore, resizing, and test modes. Use localhost or a device you own or are authorized to troubleshoot; verify the result against a known TCP connection.
4. Test the executable on a separate Windows computer without Python.
5. Review the PyInstaller build manifest and the actual bundled components. Collect required third-party license and notice texts from the installed Python distribution, Tcl/Tk, Pillow (including bundled native libraries), PyInstaller and any additional redistributables actually included. Keep the notices with the binary. See [third-party software](../THIRD_PARTY_NOTICES.md).
6. Create a ZIP containing `Test-NetCatnection.exe`, `LICENSE`, `THIRD_PARTY_NOTICES.md`, and the required third-party license texts. Name the archive `Test-NetCatnection-v1.1.0-windows-x64-release.zip` only if the tested build is x64.
7. Calculate its SHA-256 digest in PowerShell with `Get-FileHash .\Test-NetCatnection-v1.1.0-windows-x64-release.zip -Algorithm SHA256`.
8. Create a GitHub release for the appropriate source commit and tag (`v1.1.0`). Attach the ZIP and add the digest to the release notes. Do not commit the executable or generated build folders to the source repository.

If a build is not verified on Windows, do not present it as a tested Windows release.

# Contributing

Issues and pull requests are welcome.

## Reporting a problem

Include the application version, Windows version, steps to reproduce, expected behavior and actual behavior. Remove customer information, private IP addresses, device identifiers and credentials from logs or screenshots.

## Submitting changes

1. Fork the repository and work on a separate branch.
2. Keep changes focused; retain the existing behavior and visual design unless the change explicitly addresses them.
3. Run `python -m unittest -v test_netcat`.
4. On Windows, run `Crear_EXE.bat` when changes affect the application or packaging.
5. Describe what changed and how it was tested in the pull request.

Changes to the Windows interface or executable should be verified on Windows. Do not include compiled binaries, temporary files, secrets, or private data in a pull request.

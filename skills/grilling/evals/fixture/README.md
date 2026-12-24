# Acme Sync

`acme sync` copies local files to one configured remote. Output is JSON only.

## Plan: add a dry-run flag

Add `--dry-run` to `acme sync`. The flag prints the files that would change and writes nothing. The config file already names the remote. The plan leaves three decisions open: the exit code when files would change, whether `--dry-run` works with `--delete`, and whether the JSON output lists unchanged files.

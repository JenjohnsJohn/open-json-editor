# open-json-editor

Edit top-level JSON fields and export sorted text.

## Run and test

Use a clean checkout. CI runs the same commands.

```sh
python -m unittest -v
```

## Example

Run `python app.py` with Python 3.12 from a fresh working directory. Commands use shell-style quoting. Enter one per line.

`set KEY JSON | remove KEY | export`

```text
set count 3
set live true
export
show
backup
quit
```

Expected last application result before show — `'{"count": 3, "live": true}'`. Restart in the same folder to reopen `open-json-editor.json`. Use `backup` to replace the previous snapshot, then `restore` to replace current state with that snapshot. Restore only trusted local files.

## Limitations

JSON values must fit on one command line. Quote strings using single quotes around a JSON string literal. One local writer. State and backup are plaintext. Keep private data and credentials out of both files.

[Contribute](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT](LICENSE)

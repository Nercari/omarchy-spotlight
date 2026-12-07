# VERIFY

## Essential check

The merge command runs this block on main with the PR head merged in. It runs no unit tests. CI is local only (Pedro, 2026-11-30, nercari-control#114): the hosted workflow runs only by hand.

The first command checks that `manifest.json` has the required fields and that each entry point exists. The other commands check the syntax of the Python helper and the bash scripts in `bin/`.

```bash
python3 -c "import json, pathlib, re; m = json.loads(pathlib.Path('manifest.json').read_text()); miss = {'schemaVersion','id','name','version','author','description','kinds','entryPoints'} - m.keys(); assert not miss, miss; assert re.fullmatch(r'\d+\.\d+\.\d+', m['version']); assert all(k in m['entryPoints'] for k in m['kinds']); assert all(pathlib.Path(p).is_file() for p in m['entryPoints'].values()); print('manifest OK')"
python3 -c "compile(open('bin/spotlight-helper').read(), 'bin/spotlight-helper', 'exec'); print('helper OK')"
bash -n bin/spotlight-hold.bash
bash -n bin/spotlight-prefill.bash
```

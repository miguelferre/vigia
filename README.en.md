# Vigía

[Español](README.md) · **English**

Vigía monitors AI models in production. It is a local, no-code program for
Windows: you start it with a double click and use it in the browser. It measures
a model's quality, fairness between groups and drift, explains its decisions and
adds the human layer: whether professionals stop checking the model against their
own judgement (deskilling), how often they correct it (overrides) and an audit of
the interaction with the system.

It runs on an open-source engine that measures fairness, quality, drift and
explainability. An AI assistant can operate it over MCP, and every change it makes
is recorded in the activity log.

*The interface and the manual are in Spanish. Where this page names a button or a
screen, it gives the Spanish label.*

![Vigía dashboard with synthetic data](docs/manual/img/cuadro.png)

*Dashboard with synthetic data.*

## Synthetic data

The demo data that ships with Vigía is **synthetic**. It contains no data from
real people and is always presented as synthetic. Vigía does not de-identify
anything: if you use it with your own data, de-identify the data before you
upload it.

## Status

Version 1.0.1, for 64-bit Windows 11 only. Vigía works with tabular data and three
types of task:

| Task type | What the model predicts | Example |
|---|---|---|
| Binary | One of two decisions | Approve or deny a person's application |
| Multiclass | One of three or more classes | Mild, moderate or severe |
| Regression | A number | Days until a case is resolved |

For each type, Vigía measures quality, fairness between groups, drift and
explainability with its own open-source engine. This version includes:

- **Human layer**: deskilling, overrides, cross alerts and interaction audit, for
  all three task types.
- **MCP**: an AI assistant operates Vigía with 39 tools.
- **Portable zip**: it carries its own Python and does not ask you to install
  anything.
- **Seven templates** with synthetic data, to download from **Ayuda** (Help):
  baseline, batch, labels, usage log, outcomes, multiclass and regression.

![Vigía with a binary model, synthetic data](docs/manual/img/binario.png)

*Binary model. The data is synthetic.*

![Vigía with a multiclass model, synthetic data](docs/manual/img/multiclase.png)

*Multiclass model. The data is synthetic.*

![Vigía with a regression model, synthetic data](docs/manual/img/regresion.png)

*Regression model. The data is synthetic.*

![Human layer: how often professionals correct the model, by age group](docs/manual/img/capa-humana.png)

*Human layer: how often professionals correct the model, by age group, and the
cross alerts. The data is synthetic.*

Vigía listens only on `127.0.0.1` and has no user accounts. Its security model is
in [`SEGURIDAD.md`](SEGURIDAD.md) (in Spanish). The manual
([`docs/manual/`](docs/manual/README.md), in Spanish) says what to do if something
fails.

## Installing from the zip

1. Download `vigia-1.0.1-win64.zip` and its `vigia-1.0.1-win64.zip.sha256` file.
   The `.sha256` file sits next to the zip, not inside it. Check the hash before
   you extract (in PowerShell: `Get-FileHash vigia-1.0.1-win64.zip`; the result
   must match the one in the `.sha256` file).
2. Extract the zip into a folder of your own, for example `C:\Vigia`. Extract all
   of it: do not move individual files. The zip creates a nested folder,
   `vigia-1.0.1-win64\` (for example `C:\Vigia\vigia-1.0.1-win64\`): `Vigia.cmd` is
   inside it.
3. Double-click `Vigia.cmd`. Vigía opens the browser on its own.

The first start takes longer: Windows scans the newly extracted files. Wait and do
not close it. If something fails, see `docs\manual\problemas.md` or the «Qué hacer
si» (What to do if) chapter of the manual.

To see the log in a console, use `Vigia-consola.cmd`. To shut Vigía down when you
started it with `Vigia.cmd`, open a console in the folder and type:

```
runtime\python\python.exe -m vigia shutdown
```

With `Vigia-consola.cmd`, close the window.

The interface has no shutdown button. If you started with `Vigia.cmd` and used a
different data folder, add `--data-dir <folder>` to the command above.

Your data stays in `Documents\vigia-datos`. To change the folder, pass it as an
argument (`Vigia.cmd D:\my-data`) or set the `VIGIA_HOME` variable. To see which
folder your copy uses, open **Ajustes** (Settings): the «Carpeta de datos» (Data
folder) block shows it and copies it to the clipboard.

The files you export (for example, the activity log from **Diario**) are downloaded by the
browser: they go to its downloads folder (usually `Downloads`), not to Vigía's data
folder.

Vigía is not digitally signed. If Windows Smart App Control or another antivirus
blocks a file, see «Qué hacer si» in the manual.

## First steps

1. In the menu, open **Demo** to see Vigía with a complete synthetic case, with
   nothing to prepare.
2. To monitor a model of your own, open **Modelos** (Models) and click «Crear
   modelo» (Create model). The setup wizard asks for the name, the stage and a
   sample file.
3. Upload the baseline, set the thresholds and upload a production batch.
4. Open **Ayuda** (Help): it has the user guide and the data guide, with the
   columns of each file and seven templates with synthetic data to download.

Files can be CSV (comma, semicolon or tab) or JSON. If your data is in Excel, save
it as CSV.

## Model-assisted dossier review

The quick review of a dossier always works, on your computer and without a key. The
review with a language model is off by default and, with the «anthropic» backend, it
asks for an API key that you type in Ajustes (Settings). **Without a key, that review
does not run and everything else works.** The text of the dossier goes out to the
model provider: first confirm that it contains no data about the people affected.

## Using it over MCP

An assistant that speaks MCP (Claude Code, Claude Desktop) can read and operate
Vigía with 39 tools. Start Vigía before you open the assistant. The MCP server talks
only to your local copy. There is a configuration example, the list of tools and the
confirmation rules in [`docs/mcp.md`](docs/mcp.md) (in Spanish).

What the assistant reads goes through its provider. Use only data that you can share
with it.

## Manual

The manual is in [`docs/manual/`](docs/manual/README.md), in Spanish: installation,
user guide, data guide and what to do if something fails. The API schema is in
`docs/api/openapi.json`.

## Building from source

You need the system Python 3.13 (the one installed from python.org, not one
downloaded by a tool), [uv](https://docs.astral.sh/uv/) and Node 20.19 or later. From
the root of the repository:

```
uv sync --locked --extra dev --extra shap
cd frontend
npm ci
$env:VITE_TEMA="miguel"
npm run build
cd ..
.venv\Scripts\python.exe build\build.py all
```

The commands are written for PowerShell. In `cmd`, the variable line is
`set VITE_TEMA=miguel`.

`npm run build` leaves the interface in `src/vigia/static`. `build.py all` downloads
the embedded Python (and checks its sha256 hash, pinned in the script), installs the
dependencies from the lock file and leaves the zip in `dist\`. If the system Python
3.13 is not the one the environment resolves, set the path to its `python.exe` in the
`VIGIA_PYTHON_SISTEMA` variable. More detail in [`build/README.md`](build/README.md)
(in Spanish).

## Security

Vigía listens only on `127.0.0.1` and has no user accounts. The security model and
good practices are in [`SEGURIDAD.md`](SEGURIDAD.md) (in Spanish).

## Licence

MIT. See [`LICENSE`](LICENSE). The third-party software and data carried by the source
code are listed in [`NOTICE`](NOTICE).

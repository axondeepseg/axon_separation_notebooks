# Axon separation notebooks

How [AxonDeepSeg](https://github.com/axondeepseg/axondeepseg) splits fused myelin between touching fibers, one step at a time ([axondeepseg#1016](https://github.com/axondeepseg/axondeepseg/pull/1016)).

**Read the book: https://axondeepseg.github.io/axon_separation_notebooks/**

The notebooks are committed without outputs. GitHub Actions installs AxonDeepSeg from its `mb/watershed` branch (see `requirements.txt`), runs them and publishes the book on every push to `main`. After a change to that branch, rerun the workflow from the Actions tab.

## Run locally

Requires Python 3.11 or 3.12.

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt jupyterlab
jupyter lab notebooks
```

To build the book, install [MyST](https://mystmd.org/guide/quickstart) (`npm install -g mystmd`), then run `myst start --execute`.

`data/demo` is a copy of the demo image from [axondeepseg/data-testing](https://github.com/axondeepseg/data-testing).

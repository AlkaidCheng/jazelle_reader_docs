# jazelle_reader_docs

Builds the documentation of [jazelle_reader](https://github.com/HEP-KE/jazelle_reader),
the reader for the SLD mini-DST files, and publishes it at
<https://alkaidcheng.github.io/jazelle_reader_docs/>.

The pages are the `docs/` directory of jazelle_reader and change there, through its pull
requests. The workflow here builds them with [bookspine](https://github.com/AlkaidCheng/bookspine)
from jazelle_reader's `main` once a day and deploys the result to GitHub Pages, so a merged
change reaches the site within a day. To publish it sooner, run the workflow by hand:

```bash
gh workflow run deploy.yml -R AlkaidCheng/jazelle_reader_docs
```

GitHub turns off a scheduled workflow after 60 days without a commit to the repository
and says so by email. Turn it back on with:

```bash
gh workflow enable deploy.yml -R AlkaidCheng/jazelle_reader_docs
```

## Building locally

From a clone of jazelle_reader:

```bash
pip install -r docs/requirements.txt
bookspine build docs
```

The site is written to `docs/site/`.

## License

The documentation is part of jazelle_reader and shares its MIT license.

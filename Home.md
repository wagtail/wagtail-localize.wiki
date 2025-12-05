

## `wagtail-localize` release process

- activate virtual environment
- make new messages (`make messages`)
- pull translations  (`make fetch-translations` or `sh scripts/fetch-translations.sh`)
- compile messages (`make compile-messages`)
- update changelog
- update readme with Django/Wagtail
- update version
- create a `stable/MAJOR.MINOR.x` branch if the release change a major or minor version
- create new release in GitHub, with the version tag on the given branch

<details>
<summary>CLI</summary>

```bash
source .venv/bin/activate
make messages
sh scripts/fetch-translations.sh
make compile-messages
```
</details>
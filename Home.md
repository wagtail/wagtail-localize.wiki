

## `wagtail-localize` release process

- activate virtual environment
- make new messages (`make messages`)
- pull translations  (`make fetch-translations` or `sh scripts/fetch-translations.sh`)
- compile messages (`make compile-messages`)
- update changelog
- update readme with Django/Wagtail
- update version
- create a `stable/MAJOR.MINOR.x` branch if the release change a major or minor version (e.g. `stable/1.14.x`)
- create new release in GitHub, with the version tag on the given branch


> [!NOTE]
> If a change or fix is relevant for the last published version, ensure you cherry-pick or apply the patch to the relevant `stable/MAJOR.MINOR.x` branch. We normally backport changes to the last published major or minor version only.

<details>
<summary>CLI</summary>

```bash
source .venv/bin/activate
make messages
sh scripts/fetch-translations.sh
make compile-messages
```
</details>
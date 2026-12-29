# unraid-templates

Unraid Community Applications templates by Octopete.

| App | Template | Source |
| --- | --- | --- |
| MEGAcmd | [templates/megacmd.xml](templates/megacmd.xml) | [docker-megacmd](https://github.com/Octopete/docker-megacmd) |

## Add an app

1. Add one XML file per app under `templates/`. Put starting values in `Default` and leave the `<Config>` elements empty.
2. Add a row to the table above.
3. Push. Community Applications picks up new templates by itself; the repository is submitted only once.

Format: [Repository XML](https://ca.unraid.net/submit/help/repository-xml), [field reference](https://ca.unraid.net/submit/help/xml-field-reference).

## License

[MIT](LICENSE)

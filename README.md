![Bezimienny](assets/bezi.jpg)

# Peon Gothic

Peon Gothic is a Polish sound pack for Peon Ping featuring voice lines from the Nameless Hero from Gothic 2.

The pack is described by `openpeon.json` and stores its audio clips as MP3 files in the `sounds/` directory. Sounds are grouped by Peon Ping event categories such as session start, task acknowledgement, task completion, errors, required input, and resource limits.

## Project Structure

```text
.
├── openpeon.json   # Sound pack manifest
└── sounds/         # MP3 voice clips referenced by the manifest
```

## Metadata

- Package name: `peon-gothic`
- Display name: `Gothic 2 (Bezimienny)`
- Language: Polish (`pl`)
- License: `CC-BY-NC-4.0`
- Manifest version: `cesp_version` `1.0`

## Using the Pack

Install or import this repository as a Peon Ping sound pack, depending on how your Peon Ping setup loads custom packs.

The important entry point is `openpeon.json`. It defines:

- pack metadata, including name, version, author, license, and language
- event categories used by Peon Ping
- sound entries with a relative MP3 file path and human-readable label

Each sound entry follows this shape:

```json
{ "file": "sounds/example.mp3", "label": "Example label" }
```

## Contributing

Contributions are welcome when they improve the pack while keeping it consistent with the existing format.

Before opening a pull request:

1. Add new MP3 files to `sounds/`.
2. Reference every new clip from `openpeon.json`.
3. Use clear, descriptive, lowercase file names with underscores.
4. Keep labels in Polish and preserve Polish diacritics where appropriate.
5. Place each clip in the event category where it naturally belongs.
6. Validate that `openpeon.json` remains valid JSON.
7. Do not commit local system files such as `.DS_Store`.

For manifest changes, keep the existing structure:

```json
"category.name": {
  "sounds": [
    { "file": "sounds/clip_name.mp3", "label": "Clip label" }
  ]
}
```

## License

This project is licensed under `CC-BY-NC-4.0`. Use is permitted for non-commercial purposes with attribution, subject to the terms of that license.

Save config as data/sync_configs/[name].yaml.

# Buckshot Roulette
```yaml
kurum_version: 1
name: Buckshot Roulette
platform:
  windows:
    watchers:
      - type: process
        process_name: "Buckshot Roulette.exe"

    backup_tasks:
      - name: "save"
        base_path: "%AppData%/Godot/app_userdata/Buckshot Roulette"
        pattern: "**/*"

    restore_tasks:
      - name: "save"
        type: extract_all
        path: "%AppData%/Godot/app_userdata/Buckshot Roulette"
```

# Dark Souls 2
```yaml
kurum_version: 1
name: Dark Souls 2
platform:
  windows:
    watchers:
      - type: process
        process_name: "DarkSoulsII.exe"

    backup_tasks:
      - name: "save"
        base_path: "%AppData%/DarkSoulsII"
        pattern: "**/*"
        excludes:
          - "GraphicConfig_SOFS.xml"

    restore_tasks:
      - name: "save"
        type: extract_all
        path: "%AppData%/DarkSoulsII"
```

# MDK

```yaml
kurum_version: 1
name: MDK
variables:
  - install_dir
platform:
  windows:
    watchers:
      - type: process
        process_name: "MDK3DFX.EXE"

    init_tasks:
      - name: "install_dir"
        type: "folder_picker"
        description: "Pick Install directory of MDK."

    backup_tasks:
      - name: "saves"
        base_path: "@install_dir/Saves"
        pattern: "**/*"

      - name: "config"
        base_path: "@install_dir"
        pattern: "MDK.CFG"

    restore_tasks:
      - name: "saves"
        type: extract_all
        path: "@install_dir/Saves"

      - name: "config"
        type: extract_all
        path: "@install_dir"
`````
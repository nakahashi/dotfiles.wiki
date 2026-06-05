#### インストール

```sh
$ brew tap daipeihust/tap
$ brew install im-select
```

#### VSCode

```json
"vim.autoSwitchInputMethod.enable": true,
"vim.autoSwitchInputMethod.defaultIM": "com.apple.keylayout.ABC", // Winの場合は。。。？
"vim.autoSwitchInputMethod.obtainIMCmd": "/opt/homebrew/bin/im-select",
"vim.autoSwitchInputMethod.switchIMCmd": "/opt/homebrew/bin/im-select {im}",
```

#### Obsidian

Vim IM Selectにて、VSCodeと同様に設定

##### Windowsの場合

Settings for Windows platform. にて

* Windows Default IM: `0`
* Obtaining Command on Windows: zenhan.exe の絶対パス
* Switching Command on Windows: zenhan.exe の絶対パス `{im}`

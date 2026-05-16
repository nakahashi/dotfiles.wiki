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

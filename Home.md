zed settings.json:

{
  "theme": "Ayu Mirage",
  "ui_font_size": 16,
  "buffer_font_size": 16,
  "autosave": "on_focus_change",

  "languages": {
    "JavaScript": {
      "format_on_save": {
        "external": {
          "command": "prettier",
          "arguments": ["--stdin-filepath", "{buffer_path}"]
        }
      }
    },
    "Go": {
      "features": {
        "inline_completion_provider": "none"
      },
      "hints": {
        "assignVariableTypes": true,
        "compositeLiteralFields": true,
        "compositeLiteralTypes": true,
        "constantValues": true,
        "functionTypeParameters": true,
        "parameterNames": true,
        "rangeVariableTypes": true
      },
      "lsp": {
        "$LANGUAGE_SERVER_NAME": {
          "initialization_options": {
            "hints": {
              "assignVariableTypes": true,
              "compositeLiteralFields": true,
              "compositeLiteralTypes": true,
              "constantValues": true,
              "functionTypeParameters": true,
              "parameterNames": true,
              "rangeVariableTypes": true
            }
          }
        }
      }
    }
  }
}

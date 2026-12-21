# droid-plugin-marketplace

A sample Droid plugin marketplace. Plugins are grouped into top-level category folders:

| Category | Plugins |
| --- | --- |
| `core/` | `core-basics`, `core-utils` |
| `audit/` | `audit-review`, `audit-evidence` |
| `finance/` | `finance-reports`, `finance-forecast` |

Each plugin ships one skill (`<plugin>-check`) and one slash command (`/<plugin>`). Both reply with a short message naming the category and plugin, so it's easy to see which plugins are active in a session.

## Use

```bash
droid plugin marketplace add factory-winston/droid-plugin-marketplace
droid plugin install core-basics@droid-plugin-marketplace --scope user
```

When added from the command line, the marketplace registers under the repository name. When it is declared in settings with `extraKnownMarketplaces`, it uses that key instead, for example `category-plugins`:

```json
{
  "extraKnownMarketplaces": {
    "category-plugins": {
      "source": { "source": "github", "repo": "factory-winston/droid-plugin-marketplace" }
    }
  },
  "enabledPlugins": {
    "core-basics@category-plugins": true
  }
}
```

# JobSearch OS is now Wellsought

This plugin has a new name and a new home.

- **Plugin and source:** [github.com/built-with-love/wellsought-plugin](https://github.com/built-with-love/wellsought-plugin)
- **Website and full story:** [wellsought.kevinsegedi.com](https://wellsought.kevinsegedi.com)

Wellsought is the same plugin with the same commands, plus job-alert scouting and offer support. Your settings doc, tracker and Drive folders keep working.

## Switching over

1. Remove this marketplace. In the Claude desktop app, open Customize, then Plugins, and remove `built-with-love/jobsearch-os`. In Claude Code, run `/plugin marketplace remove jobsearch-os`.
2. Add the new one. In the desktop app, add the marketplace `built-with-love/wellsought-plugin` and install Wellsought. In Claude Code:

```
/plugin marketplace add built-with-love/wellsought-plugin
/plugin install wellsought@wellsought
```

Wellsought finds your existing `JobSearch OS Settings` doc and offers to rename it.

This repository is kept only so old links keep working. It won't get further updates.

## License

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Share and adapt it with credit to Kevin Segedi, but not for commercial use.

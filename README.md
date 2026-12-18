# Pencils Down Pro

Pencils Down Pro is the whole Pencils Down lifecycle plus the pieces aimed at larger
organisations: consulting an organisation's architecture catalog while a feature is designed, and
`feature-analyze`, which checks a feature's artefacts against each other. Service registry consult
and an optional design phase join it as they land.

This plugin's `/pencils-down-pro:init-repo` installs Pro into a repository from the Pencils Down
Pro kit, a private repository. It needs read access to the kit, which you can ask for at
https://pencilsdown.consulting.

## Install

Pro replaces the free plugin. Remove the free plugin first, if you have it:

```
/plugin uninstall pencils-down@pencils-down
```

Then let git use your GitHub login, and add and install this plugin:

```
gh auth setup-git
/plugin marketplace add jamiemitchellconsultants/pencils-down-pro
/plugin install pencils-down-pro@pencils-down-pro
```

Run `/pencils-down-pro:init-repo` in a new or existing repository. Use this full name, because
another plugin's skill may also be called `init-repo`. In a repository set up with the free
edition, `/pencils-down-pro:init-repo --skills-only` adds every Pro piece and refreshes the rest of
the kit. It needs `node`, `npm`, `git` and an authenticated `gh`.

If your access ends, everything already installed keeps working. Only installing and refreshing
with Pro stop.

## License

Proprietary. See the `LICENSE` file in this plugin's repository.

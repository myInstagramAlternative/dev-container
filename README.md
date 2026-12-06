# dev-container

Development container with a Nushell environment and baked-in dotconfig.

## Mounted home setup

The home directory is `/home/jesteibice`. A bind mount or an existing Docker
named volume over that path hides the dotfiles baked into the image. A fresh
named volume is normally seeded from the image once, but existing volumes do
not receive later image changes.

Run the commands below inside the container in Nushell as your normal user,
not as root.

### Restore `~/.config`

This bootstrap assumes `~/.config` is not already a Git repository. If it is
already set up, skip initialization and update the existing checkout instead.

```nu
mkdir ~/.config
cd ~/.config
git init
git remote add origin https://github.com/myInstagramAlternative/.config.git
git fetch origin
```

**Back up any customized files first.** Only remove `nushell/config.nu` and
`nushell/env.nu` if they are the default generated files:

```nu
rm nushell/config.nu nushell/env.nu
git merge origin/main --allow-unrelated-histories
git submodule update --init --recursive
```

### Generate shell integrations

```nu
mkdir ~/.cache/starship
starship init nu | save -f ~/.cache/starship/init.nu
zoxide init nushell | save -f ~/.zoxide.nu
```

### Install fnm

```nu
curl -fsSL https://fnm.vercel.app/install | bash -s -- --skip-shell
```

Add this to your loaded Nushell configuration (for example, `.nu.nu` if your
configuration sources it):

```nu
$env.PATH = ($env.PATH | prepend $"($env.HOME)/.local/share/fnm")
```

Apply the same line in the current shell or reload the shell after editing.
A fresh Nu startup may warn about missing config files until the bootstrap
above is complete.

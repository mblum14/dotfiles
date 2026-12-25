# Dotfiles

## Initial Setup

```bash
# install homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install minimal necessary binaries
/opt/homebrew/bin/brew bash install git chezmoi gpg mise

# set bash as default shell
echo "insert '/opt/homebrew/bin/bash' on top of list of shells listed in /etc/shells"
read -p 'Press `enter` when you are ready'
sudo nano /etc/shells
chsh -s /opt/homebrew/bin/bash

# set up SSH key
mkdir -p ~/.ssh
pushd ~/.ssh || exit 1
ssh-keygen -t ed25519 -C "mblum14@gmail.com" -f ~/.ssh/id_github
ssh-keygen -t ed25519 -C "mblum14@gmail.com" -f ~/.ssh/id_gitlab
eval "$(ssh-agent -s)"
echo "Add $(cat ~/.ssh/id_github.pub) to github SSH keys"
echo "Add $(cat ~/.ssh/id_gitlab.pub) to gitlab SSH keys"
read -p 'Press `enter` to continue once SSH keys have been uploaded'
popd || exit 1

# clone dotfiles
mkdir -p ~/Documents/projects/github/mblum14/
git clone git@github.com:mblum14/dotfiles ~/Documents/projects/github/mblum14/dotfiles
mkdir -p ~/.local/share
ln -fs ~/Documents/projects/github/mblum14/dotfiles ~/.local/share/chezmoi

# Apply dotfiles
export PATH="/opt/homebrew/bin:$PATH"
/opt/homebrew/bin/chezmoi init
/opt/homebrew/bin/chezmoi apply

```

## Update Pi

Run `chezmoi update` to pull and apply the Pi versions recorded in this repo. On a new machine, `chezmoi apply` installs them too. Mise installs the pinned Pi binary; Pi installs its pinned user packages. No separate `pi update` is needed.

- Bump the Pi version in [`private_dot_config/mise/config.toml`](private_dot_config/mise/config.toml).
- Bump npm versions or Git commits in [`.chezmoidata/pi.yaml`](.chezmoidata/pi.yaml).
- See [standalone skill sources](docs/pi-skills/README.md) to refresh a skill.

Use `chezmoi apply` to test a local bump. Commit and push the bump so other machines can pick it up with `chezmoi update`. Use `mise which pi` and `pi list` to check what is selected. Sign in to your provider separately on a new machine. Credentials, trust decisions, sessions, and memory are not synced.

### Optional private skill

An existing `publishing-horizon-metrics` skill directory stays in place. To link it on a new machine, check out the skill separately and add its absolute path to the existing `[data]` section in your local `~/.config/chezmoi/chezmoi.toml`:

```toml
piHorizonSkillPath = "/absolute/path/to/skills/publishing-horizon-metrics"
```

Run `chezmoi apply` after setting the path. Leave it out on machines without access to the skill.

managed by fnm (fast node manager)
[GitHub - Schniz/fnm: 🚀 Fast and simple Node.js version manager, built in Rust · GitHub](https://github.com/schniz/fnm)

installed via pacman:
sudo pacman -S fnm

added to the shell:
eval "$(fnm env --use-on-cd)"

install a version of node:
fnm install --lts
fnm use --lts

fnm downloads that version of node into fnm's versioning store 
one version is set as the default
and every different project decides which node version is active
if a project needs a specific version of node use a .node-version file to specify
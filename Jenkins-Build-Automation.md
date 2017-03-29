## github_release.sh
```bash
export GITHUB_TOKEN=...
```

## Jenkins Shell Script
```bash
#!/bin/bash
set -e
cd "$WORKSPACE"
packer-io build -only=virtualbox-iso -var "headless=true" ./arch-template.json
source /opt/jenkins_build_scripts/github_release.sh
if [[ -z $(git remote -v | grep ssh) ]]; then git remote add ssh git@github.com:aidanharris/packer-arch.git; fi
git checkout origin/master
~/.gem/ruby/2.4.0/bin/semver inc minor
~/.go/bin/github-release release --user aidanharris --repo packer-arch --name "" --tag "$(~/.gem/ruby/2.4.0/bin/semver tag)"
git add .semver
TAG="$(~/.gem/ruby/2.4.0/bin/semver tag)"
sed -i "s/.*vagrant box add https:\/\/github.com\/aidanharris\/packer\-arch\/releases\/download\/.*/    \$ vagrant box add https:\/\/github.com\/aidanharris\/packer-arch\/releases\/download\/$TAG\/packer_arch_virtualbox.box/g" README.md
git add README.md
git commit -m "$(~/.gem/ruby/2.4.0/bin/semver tag)"
git tag "$(~/.gem/ruby/2.4.0/bin/semver tag)"
git push ssh --tags --force
~/.go/bin/github-release upload --user aidanharris --repo packer-arch --name "packer_arch_virtualbox.box" --tag "$(~/.gem/ruby/2.4.0/bin/semver tag)" --file output/packer_arch_virtualbox.box
TAG="$(~/.gem/ruby/2.4.0/bin/semver tag)"
git merge "$TAG"
git push ssh --force HEAD:master
```

## Post-Build Task

```bash
#!/bin/bash
VBoxManage list vms | grep -E "packer-virtualbox-iso-.*" | sed 's/.* {/{/g' | while IFS= read -r file; do VBoxManage unregistervm --delete "$file" || true; done
```

## To Do:

- [ ] Rollback if something goes wrong...
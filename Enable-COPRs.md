Due to Fedora Remix is a Remix the dnf copr enable messes up with the distribution name so we must specify it.

Instead of running like this:

`sudo dnf copr enable repo`

Type this:

`sudo "source /etc/os-release && dnf copr enable repo ${ID}-${VERSION_ID}-$(uname -m)"`
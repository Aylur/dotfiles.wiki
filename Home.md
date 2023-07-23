This is just for myself as a reference for what to do on a fresh install of Fedora

```bash
# Nvidia
sudo dnf update -y
sudo dnf install akmod-nvidia

# Home Manager
sh <(curl -L https://nixos.org/nix/install) --no-daemon
nix-channel --add https://github.com/nix-community/home-manager/archive/master.tar.gz home-manager
nix-channel --update
nix-shell '<home-manager>' -A install

# Configs
git clone https://github.com/Aylur/dotfiles.git
cp -r dotfiles/.config/* $HOME/.config
home-manager switch
```

Other stuff
```bash
# Gnome
sudo dnf remove gnome-shell-extension-background-logo gnome-classic-session
gsettings set org.gnome.desktop.wm.preferences resize-with-right-button true
gsettings set org.gnome.desktop.wm.preferences button-layout 'appmenu:minimize,close'

# Flatpak Theeming
sudo flatpak override --filesystem=xdg-config/gtk-4.0:ro
sudo flatpak override --filesystem=xdg-config/gtk-3.0:ro
sudo flatpak override --filesystem=/home/$USER/.local/share/icons/:ro
flatpak install org.gtk.Gtk3theme.adw-gtk3 org.gtk.Gtk3theme.adw-gtk3-dark
flatpak install org.gtk.Gtk3theme.Qogir org.gtk.Gtk3theme.Qogir-light org.gtk.Gtk3theme.Qogir-dark

# Firefox theme
git clone https://github.com/rafaelmardojai/firefox-gnome-theme && cd firefox-gnome-theme
git checkout v$(firefox --version | cut -d ' ' -f 3 | cut -d '.' -f 1)
./scripts/install.sh -f ~/.var/app/org.mozilla.firefox/.mozilla/firefox

# Asusctl
sudo dnf copr enable lukenukem/asus-linux
sudo dnf install asusctl supergfxctl asusctl-rog-gui
sudo dnf update --refresh
sudo systemctl enable supergfxd.service asusd.service
sudo systemctl start supergfxd.service asusd.service

# Hyprland
sudo dnf copr enable solopasha/hyprland
sudo dnf install hyprland-git hyprland-plugins
```
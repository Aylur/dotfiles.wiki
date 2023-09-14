This is just for myself as a reference for what to do on a fresh install of Fedora

```bash
# Nvidia
sudo dnf update -y
sudo dnf install akmod-nvidia

# Home Manager
sh <(curl -L https://nixos.org/nix/install) --no-daemon
 . ~/.nix-profile/etc/profile.d/nix.sh
export NIX_CONFIG="experimental-features = nix-command flakes"
nix run nixpkgs#home-manager -- switch --flake github:Aylur/dotfiles --impure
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

# Asusctl
sudo dnf copr enable lukenukem/asus-linux
sudo dnf install asusctl supergfxctl asusctl-rog-gui
sudo dnf update --refresh
sudo systemctl enable supergfxd.service asusd.service
sudo systemctl start supergfxd.service asusd.service
```
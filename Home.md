This is just for myself as a reference for what to do on a fresh install

Fedora
```bash
# Nvidia
sudo dnf update -y
sudo dnf install akmod-nvidia

# Asusctl
sudo dnf copr enable lukenukem/asus-linux
sudo dnf install asusctl supergfxctl asusctl-rog-gui
sudo dnf update --refresh
sudo systemctl enable supergfxd.service asusd.service
sudo systemctl start supergfxd.service asusd.service

# Home Manager
sh <(curl -L https://nixos.org/nix/install) --no-daemon
 . ~/.nix-profile/etc/profile.d/nix.sh
export NIX_CONFIG="experimental-features = nix-command flakes"
nix run nixpkgs#home-manager -- switch --flake github:Aylur/dotfiles
```

NixOS
```bash
# make sure you /etc/nixos/hardware-configuration.nix
sudo nixos-rebuild boot --flake github:Aylur/dotfiles --impure
```

Flatpak
```bash
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo

sudo flatpak override --filesystem=xdg-config/gtk-4.0:ro
sudo flatpak override --filesystem=xdg-config/gtk-3.0:ro
sudo flatpak override --filesystem=/home/$USER/.local/share/icons/:ro
flatpak install org.gtk.Gtk3theme.adw-gtk3 org.gtk.Gtk3theme.adw-gtk3-dark
flatpak install org.gtk.Gtk3theme.Qogir org.gtk.Gtk3theme.Qogir-light org.gtk.Gtk3theme.Qogir-dark
```
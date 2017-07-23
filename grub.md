## Customizing & themes
After downloading https://github.com/aevernum/grub2-solarized-dark and moving it to `/boot/grub2/themes/`
editing the file `/etc/default/grub` by adding the following lines:
```
GRUB_THEME=/boot/grub2/themes/grub2-solarized-dark/theme.txt
GRUB_GFXMODE="1280x1024,1920x1080"
```
and comment out the line:
```
GRUB_TERMINAL_OUTPUT="console"
```
then rebuild the grub files:
```
grub2-mkconfig -o /boot/efi/EFI/fedora/grub.cfg
```
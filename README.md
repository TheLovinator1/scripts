# scripts

## upload

```bash
./upload <file>
```

### kde

```bash
mkdir -p ~/.local/share/kio/servicemenus/
cat > ~/.local/share/kio/servicemenus/upload.desktop << 'EOF'
[Desktop Entry]
Type=Service
ServiceTypes=KonqPopupMenu/Plugin
MimeType=all/all;
Actions=upload;
X-KDE-Priority=TopLevel
X-KDE-Submenu=
X-KDE-Icon=upload-media

[Desktop Action upload]
Name=Upload
Icon=upload-media
Exec=/usr/bin/uv run --script /home/lovinator/Code/scripts/upload %f
EOF
chmod +x ~/.local/share/kio/servicemenus/upload.desktop
kbuildsycoca6
```

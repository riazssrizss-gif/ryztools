#!/data/data/com.termux/files/usr/bin/bash
pkg update -y && pkg install -y fastfetch figlet curl

mkdir -p "$HOME/.ryztools"
cp kali-logo.txt "$HOME/.ryztools/kali-logo.txt" 2>/dev/null || \
curl -fsSL "https://raw.githubusercontent.com/${RYZ_REPO:-riazssrizss-gif/ryztools}/main/kali-logo.txt" -o "$HOME/.ryztools/kali-logo.txt"

if [ ! -f "$HOME/.ryz-config" ]; then
cat << 'CFG' > "$HOME/.ryz-config"
RYZ_TEXT="RYZSS"
RYZ_SUB="Termux Custom"
CFG
fi

cat << 'BANNER' > "$HOME/.termux-banner.sh"
source "$HOME/.ryz-config"
clear
echo ""
fastfetch --logo-type file --logo "$HOME/.ryztools/kali-logo.txt" --logo-color-1 white --structure OS:Kernel:Uptime:Packages:Shell:Terminal:Memory:Battery
echo ""
echo -e "\e[38;5;240m  ╭────────────────────────────────────────╮\e[0m"
printf "\e[38;5;240m  │\e[0m \e[1;38;5;51m%s\e[0m \e[38;5;240m•\e[0m \e[38;5;250m%s\e[0m\n" "$RYZ_TEXT" "$RYZ_SUB"
printf "\e[38;5;240m  │\e[0m \e[38;5;114m%s\e[0m\n" "$(date '+%A, %d %b %Y  %H:%M')"
echo -e "\e[38;5;240m  ╰────────────────────────────────────────╯\e[0m"
echo ""
BANNER

# Perintah ryztools (langsung panggil tampilan)
cat << 'CMD' > "$PREFIX/bin/ryztools"
#!/data/data/com.termux/files/usr/bin/bash
bash "$HOME/.termux-banner.sh"
CMD
chmod +x "$PREFIX/bin/ryztools"

# Perintah teksryz (ganti nama & subtitle)
cat << 'TEKS' > "$PREFIX/bin/teksryz"
#!/data/data/com.termux/files/usr/bin/bash
source "$HOME/.ryz-config"
echo ""
echo -e "\e[1;38;5;51m━━━ Custom Banner Termux ━━━\e[0m"
read -p "Masukkan teks besar [$RYZ_TEXT]: " NEW_TEXT
read -p "Masukkan subtitle   [$RYZ_SUB]: " NEW_SUB
[ -n "$NEW_TEXT" ] && RYZ_TEXT="$NEW_TEXT"
[ -n "$NEW_SUB" ] && RYZ_SUB="$NEW_SUB"
cat > "$HOME/.ryz-config" << EOT
RYZ_TEXT="$RYZ_TEXT"
RYZ_SUB="$RYZ_SUB"
EOT
bash "$HOME/.termux-banner.sh"
TEKS
chmod +x "$PREFIX/bin/teksryz"

# Auto-tampil tiap buka Termux + prompt rapi
sed -i '/\.termux-banner\.sh/d;/^PS1=/d' "$HOME/.bashrc"
echo 'bash "$HOME/.termux-banner.sh"' >> "$HOME/.bashrc"
echo "PS1='\[\e[38;5;51m\]┌─[\[\e[1;38;5;213m\]\w\[\e[0;38;5;51m\]]\n└─\[\e[1;38;5;114m\]❯\[\e[0m\] '" >> "$HOME/.bashrc"

bash "$HOME/.termux-banner.sh"

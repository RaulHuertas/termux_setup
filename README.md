# termux_setup
My script to restore my termux setup

# Manual Steps
First execute this manually to allow remote access
```
pkg update;pkg upgrade;pkg install openssh; pkg install net-tools
pkg i termux-services -y
ifconfig
passwd
termux-wake-unlock

exit
```
```
sshd
```
# Copy & paste
Now you can copy and paste this from a ssh terminal, section by section
```
#web tools
pkg install curl git wget  -y
```
```
#ZSH
pkg install zsh zsh-completions -y
#Starship
pkg install starship

echo 'eval "$(starship init bash)"' >> ~/.bashrc
echo 'eval "$(starship init zsh)"' >> ~/.zshrc
chsh -s zsh

```
Add this to .zshrc
``` 
function take(){
  mkdir -p "$@" && cd "${@:$#}"
}
```


```
#nerd-fonts
pkg install curl ncurses-utils zip -y
curl -fsSL https://raw.githubusercontent.com/arnavgr/termux-nf/main/install.sh | bash
getnf ##install 43 and then 93  
applynf
```


```
#neovim 
pkg install neovim
mkdir -p ~/.config/nvim && wget -qO- https://github.com/RaulHuertas/termux_setup/archive/refs/heads/main.tar.gz | tar -xz -C ~/.config/nvim --strip-components=2 termux_setup-main/nvim
starship preset pastel-powerline -o ~/.config/starship.toml
#Rust
pkg install rust -y
#Node
pkg install nodejs -y
#Node-Red
pkg install coreutils nano -y
npm install -g  node-red
#OpenCode
pkg install opencode
#Yazi
pkg install yazi file ffmpeg 7zip jq poppler fd ripgrep fzf zoxide imagemagick
#other tools
pkg install fzf ripgrep tmux vifm zoxide rsync rclone strace exiftool yt-dlp
echo 'eval "$(zoxide init zsh)"' >> ~/.zshrc
```

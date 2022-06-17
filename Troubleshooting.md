## zsh syntax highlighting

If you get an error while installing zsh syntax highlighting plugin:

<img width="709" alt="Screenshot 2022-06-17 at 10 04 46" src="https://user-images.githubusercontent.com/9978111/174255430-43d9b23b-a72b-457c-8300-32a1f8a96e8b.png">

Install the plugin manually:
```bash
cd ~/code
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git
echo "source ${(q-)PWD}/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh" >> ${ZDOTDIR:-$HOME}/.zshrc
source ./zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
```



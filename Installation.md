# Auto Installation
First, you must clone the repository into your .config folder (which has to be empty) to gain access to the files. So backup your current .config folder and clone the repository into it:

```bash	
mv $HOME/.config $HOME/.config.bak
git clone https://github.com/ciarafair/.dotfiles $HOME/.config
```

and run the install script:

```bash
cd $HOME/.config
sudo scripts/install.sh
```

# Manual Installation
Just like in the auto installation you need to backup and then clone $HOME/.config

```bash	
mv $HOME/.config $HOME/.config.bak
git clone https://github.com/ciarafair/.dotfiles $HOME/.config
```

then choose one of the following options depending on your OS:

## 🐧 Linux
First you need to install the aptfile command via curl:

```bash
curl -o /usr/local/bin/aptfile https://raw.githubusercontent.com/seatgeek/bash-aptfile/master/bin/aptfile
chmod +x /usr/local/bin/aptfile
```

Then use the following command in the cloned repository to install all the apt files on Linux:

```bash
sudo aptfile Aptfile
```

## 🍎 MacOS
Use the following brew command in the cloned repository to install all the brew files on MacOS:

```bash
brew bundle
```

And change your zsh config file to use the new config file in the cloned repository:

```bash	
mv $HOME/.zshrc $HOME/.zshrc.bak
ln -s $HOME/.config/.zshrc $HOME/.zshrc
```
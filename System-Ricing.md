# Arch Linux System Tweaks

## Color Console
Add these to your ~/.bash_aliases to enable color output in the terminal.  
```
alias diff='diff --color=auto'
alias grep='grep --color=auto'
alias ip='ip -color=auto'
export LESS='-R --use-color -Dd+r$Du+b'
alias dmesg="dmesg --color=always | less"
alias ls='ls --color=auto'
export MANPAGER="less -R --use-color -Dd+r -Du+b"
```
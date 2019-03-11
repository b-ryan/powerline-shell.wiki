## Default
Add this to your `Config.fish`:
```
https://github.com/b-ryan/powerline-shell#fish
```

## With Pyenv
1. Install powerline-shell in one of your pyenv enviroments.
2. Add this to your `Config.fish`, replacing `anaconda3-2018.12` as appropriate:
```
function fish_prompt
    set prev_PYENV_VERSION $PYENV_VERSION
    set -x PYENV_VERSION anaconda3-2018.12
    /Users/max/.pyenv/shims/powerline-shell --shell bare $status
    set -x PYENV_VERSION prev_PYENV_VERSION
end
```
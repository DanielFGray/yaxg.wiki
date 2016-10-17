## optimize, preview, and upload

by [@DanielFGray](/DanielFGray)

``` bash
#!/usr/bin/env bash

declare -r file="$1"

ask() {
  read -r -n1 -p "$* " ans
  printf '\n'
  [[ ${ans^} == Y* ]]
}

[[ "$file" =~ png$ ]] && optipng "$file"

if [[ "$file" =~ webm$ ]]; then
  firefox "$file" 2> /dev/null
else
  mirage "$file" 2> /dev/null
fi

# tekup: https://raw.githubusercontent.com/DanielFGray/dotfiles/master/local/bin/tekup
[[ -f "$file" ]] && if ask 'Upload to teknik?'; then
  tekup "$file"
else
  rm -i "$file"
fi
```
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

# optimize
[[ "$file" =~ png$ ]] && optipng "$file"

# preview
if [[ "$file" =~ webm$ ]]; then
  firefox "$file" 2> /dev/null
else
  mirage "$file" 2> /dev/null
fi

# upload
[[ -f "$file" ]] && if ask 'Upload to teknik?'; then
  # https://raw.githubusercontent.com/DanielFGray/dotfiles/master/local/bin/tekup
  tekup "$file"
else
  rm -i "$file"
fi
```
## optimize, preview, and upload

by [@DanielFGray](/DanielFGray)

``` bash
#!/usr/bin/env bash

declare -r file="$1"

# some helper functions
in_term() {
  [[ -t 0 || -p /dev/stdin ]]
}

ask() {
  if in_term; then
    read -r -n1 -p "$* " ans
    printf '\n'
    [[ ${ans^} == Y* ]]
  else
    zenity --question --text="$*" 2> /dev/null
  fi
}

info() {
  if in_term; then
    printf '%s\n' "$*"
  else
    url_as_anchor=$(sed -r 's|https://[a-zA-Z0-9?=%/_.:,;~@!#$&()*+-]+|<a href="\0">\0</a>|' <<< "$*")
    zenity --info --text="$url_as_anchor" 2> /dev/null
  fi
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
if [[ -f "$file" ]]; then
  ask 'Upload to teknik?' && info "$(tekup "$file")" # https://github.com/DanielFGray/tekup/
  # ask "Delete $file?" && rm "$file" # this might get annoying
fi
```
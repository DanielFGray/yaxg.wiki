## optimize, preview, and upload

by [@DanielFGray](/DanielFGray)

``` bash
#!/usr/bin/env bash

declare -r file="$1"

declare -A colors
colors[red]=$(tput setaf 1)
colors[blue]=$(tput setaf 4)
colors[reset]=$(tput sgr0)

in_term() {
  [[ -t 0 || -p /dev/stdin ]]
}

has() {
  local verbose
  if [[ $1 = '-v' ]]; then
    verbose=1
    shift
  fi
  for c; do c="${c%% *}"
    if ! command -v "$c" &> /dev/null; then
      (( "$verbose" > 0 )) && err "$c not found"
      return 1
    fi
  done
}

info() {
  if in_term; then
    printf '%s\n' "$*" >&2
  else
    notify-send 'yaxg' "$*"
  fi
}

err() {
  if in_term; then
    printf "%s%s%s\n" "${colors[red]}" "${colors[reset]}\n" "$*" >&2
  else
    notify-send -u critical 'yaxg: error' "$*"
  fi
}

die() {
  [[ -n "$1" ]] && err "$1"
  exit 1
}

ask() {
  if in_term; then
    read -r -n1 -p "$* " ans
    printf '\n'
    [[ ${ans^} = Y* ]]
  else
    zenity --title='yaxg' --question --text="$*" 2> /dev/null
  fi
}

# optimize
if [[ "$file" =~ png$ ]]; then
  printf -v str 'optimizing %s' "$file"
  info "$str"
  optipng -q "$file"
fi

# preview
if [[ "$file" =~ webm$ ]]; then
  firefox "$file" 2> /dev/null
else
  mirage "$file" 2> /dev/null
fi

# upload
if [[ -f "$file" ]]; then
  if has tekup && ask 'Upload to teknik?'; then
    upload=$(tekup "$file")
    info "$upload"
    url=$(command grep -m1 -oP 'https://[[:alnum:]?=%/_.:,;~@!#$&()*+-]+' <<< "$upload")
    xclip -r <<< "$url"
  fi
  # ask "Delete $file?" && rm "$file"
fi
```
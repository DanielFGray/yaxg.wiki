## optimize, preview, and upload

by [@DanielFGray](/DanielFGray)

``` bash
#!/usr/bin/env bash

declare -r file="$1"

declare -r c_red=$(tput setaf 1)
declare -r c_blue=$(tput setaf 4)
declare -r c_reset=$(tput sgr0)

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

err() {
  if in_term; then
    printf "${c_red}%s${c_reset}\n" "$*" >&2
  else
    notify-send 'yaxg: error' "$*"
    # zenity --error --text="$*"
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
    has zenity && zenity --question --text="$*" 2> /dev/null
  fi
}

# optimize
if [[ "$file" =~ png$ ]]; then
  printf -v str 'optimizing %s' "$file"
  if in_term; then
    echo "$str"
  else
    notify-send 'yaxg' "$str"
  fi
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
    if in_term; then
      printf '%s\n' "$upload"
    else
      notify-send 'yaxg' "$upload\nurl saved to clipboard"
      url=$(grep -oP 'https://[[:alnum:]?=%/_.:,;~@!#$&()*+-]+' <<< "$upload")
      xclip -r <<< "$url"
    fi
  fi
  # ask "Delete $file?" && rm "$file"
fi
```
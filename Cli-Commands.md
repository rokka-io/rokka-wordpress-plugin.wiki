The rokka-wordpress-plugin provides cli-commands that can be executed via wp_cli. Following commands are available:

# create_stack
Creates stack on rokka.

## OPTIONS
`--name=<stack-name>`
: The name of the stack to create.

`--width=<stack-width>`
: The width of the stack to create.

`--height=<stack-height>`
: The height of the stack to create.

`[--crop]`
: Whether or not the stack should be cropped.
---
default: false
---

## EXAMPLE
`wp rokka create_stack --name=banner-large --width=1600 --height=700 --crop`


# create_noop_stack
Creates noop stack (full size stack) on rokka.

## OPTIONS
`--name=<stack-name>`
: The name of the stack to create.
---
default: full
---

## EXAMPLE
`wp rokka create_noop_stack --name=full`
Welcome to the nussknacker wiki!

# Developer guide

## Add nested page

To add nested page you need to:
* git clone git@github.com:TouK/nussknacker.wiki.git
* cd some_nested_dir
* touch SomePage.md
* git commit -m "Added SomePage.md" -a
* git push

## Regenerate sidebar

To regenerate sidebar on the right you need to:
* git clone git@github.com:TouK/nussknacker.wiki.git
* cd nussknacker.wiki
* ./mk_index.py
* git commit -m "Regenerated sidebar" -a
* git push
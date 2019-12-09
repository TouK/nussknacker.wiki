Welcome to the nussknacker wiki!

## Designer's guide

### Add design

Just click "New page", fill fields and save page.

## Developer's guide

### Move page to nested dir

You need to:
* git clone git@github.com:TouK/nussknacker.wiki.git
* cd nussknacker.wiki
* git mv SomePage.md nested_dir/
* ./mk_index.py
* git add .
* git commit -m "Reorganized pages structure"
* git push
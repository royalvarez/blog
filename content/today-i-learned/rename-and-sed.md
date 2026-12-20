+++
title = 'Rename and Sed'
date = 2026-12-10T10:18:26-06:00
author = "\nRoy Alvarez"
tags = ["linux", "cli", "productivity", "shortcuts"]
Toc = true
draft = false
+++

## Two Commands, One Blog
Developing this blog has been quite the experience.

I have moved things around at least three times, and rename files just as often. The latest change in fact was updating all the public files which used snake case. That also required me to update the very sensitive page-linking.

Out of all this house arranging, two programs shine the brightest:
- rename
- sed

### Rename
The program rename according to its manpage says, "file-rename - renames multiple files."

It was used to change each underscore to a hyphen in my filesystem.
```
rename 's/_/-/g' *.md
```

- The s stands for substitute
- the slash separates the values. Pipes (|) behave the same way, but is used to separate patterns that have slashes.
- old pattern
- new pattern
- the g stands for global. Omitting it would cause only the first value to be updated to the new pattern.

You may need to install the program like me.
```
sudo apt update
```

```
sudo apt install rename
```

### Sed
Sed (short for stream editor) is actually a programming language in its own right. But the sane population mostly uses the program for editing multiple lines spanning from one to many files with the same pattern.

I needed this to update my hyperlinkswhich still had all the underscores that I just changed to hyphens.
```
sed -i 's/_/-/g' *.md
```

- the i flag is short for insert. Omitting the flag would only print the text with the new pattern, however the change would not be present in the actual file. It serves as a way to see what you are about to change for good.

This program comes batteries included for all modern day linux distros.
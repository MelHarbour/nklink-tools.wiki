DateTimes are stored in the LiNK SQLite database in a slightly non-obvious format. Credit to [David DeWinter](https://github.com/ddewinter) for working it out:

> Convert the number to hex and pad left with 0s until it's 14 digits long. First four digits are year, next two are month, then next 2 are day, then hour, minute, second.
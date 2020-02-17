This is just the list of command line arguments for locker. If you want a more nuanced explanation of using Locker via the command line, visit [this page](https://github.com/ajoscram/Locker/wiki/Command-Line-Usage).

**1. `-ui`**
	
Instructs Locker to open its graphical user interface. Can be used in addition to other command combinations to get different results.

**2. `-new`**

Opens a new file.

**3. `-file path`**

Opens a file for Locker to work with located in `path`. If you use `-new` and `-file` in the same command, then `-file` takes precedence over `-new`.

**4. `-decrypt password encrypter`**

Gives Locker the information it needs to decrypt a file. Needs a `-file` argument to work. Both the `password` and the `encrypter` **must** come in the order presented.

**5. `-field key`**

Fetches a field given its `key` from a decrypted file and copies its value to the clipboard. Needs both `-file` and `-decrypt` arguments to work.
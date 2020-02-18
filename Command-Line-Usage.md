> **This page assumes you have some knowledge about using the command line.** If you have never used it then I suggest reading through [this page](https://www.computerhope.com/issues/chusedos.htm) first. If that sounds like too much of a chore you can skip this page of the wiki entirely and use Locker via the graphical user interface without an issue. If you already know your way around the command line, continue onward through this page.

First off, you may optionally add Locker's directory as an environment variable. This will allow you to easily
just call `locker` instead of having to specify the path to locker every single time. You can find out how to do that [here](https://gist.github.com/nex3/c395b2f8fd4b02068be37c961301caa7) under the Windows section. You can call Locker like this:

```
C:\> locker
```

Locker needs arguments to work via the command line. In order to pass arguments to Locker, simply type them out separated by spaces after writing the program name. There are a total of five arguments locker can receive: `-new`, `-file`, `-decrypt`, `-ui` and `-field`. For now let's use `-ui` and `-new`. Your prompt should look something like this:

```
C:\> locker -new -ui
```

When you run that command, a new Locker instance should have opened, and inside it a new file. This is because the `-ui` argument tells Locker that you want to open the graphical user interface (or in other words, Locker's main window), and `-new` tells it to open a new file in it. If you include other arguments and not `-ui`, Locker will NOT open a single window. This is because usually, if we're using the command line to open Locker we're not interested in the graphical user interface. To further illustrate this point let's look at the last three arguments: `-file`, `-decrypt` and `-field`.

To use these we need to provide them with other arguments. Much like how we provide Locker with arguments, these arguments must be provided with other arguments to work. For these upcoming steps you'll need a Locker file, so go ahead and create one via the graphical user interface and add some fields. First step is typing the stuff we need to set the stage in the command line, like this:

```
C:\> locker -file
```

As you probably could expect by the name, `-file` needs a path to a file to work. Give it the path to the Locker file you created previously. Your command line should look like this:

```
C:\> locker -file C:\Users\Me\Documents\file.locker
```

If the path contains any spaces in it you must enclose it in air quotes, like this:

```
C:\> locker -file "C:\Users\Me\Documents\Directory with spaces\file with spaces.locker"
```

Needless to say, if you're in the same directory as the `.locker` file you don't need to specify the path, like this:

```
C:\> locker -file file.locker
```

Go ahead and run that. If nothing happened then great! That's what's supposed to happen. See, right now all you've done here is hand Locker the path to a file. Remember that files must be decrypted to be read from in the first place, so Locker has no option but to do nothing since you've given it incomplete information.

For decryption we can use the `-decrypt` argument. As opposed to `-file`, `-decrypt` actually takes two sub arguments: a **password** and an **encrypter** name. The password and encrypter **must** be the ones you used earlier when creating and encrypting your file. It is also important to note that these two sub arguments **must** always come in that exact order and none can be omitted.

So go ahead and add the `-decrypt` argument to your command line with the arguments it needs. Currently it should look something like this:

```
C:\> locker -file file.locker -decrypt my_password xor
```

If the password or encrypter name have spaces in it, make sure to enclose them with air quotes. Run that again. Aaaaaaaand nothing. Great! That's how it should work. It seems like you're not doing much, but we're getting there.

The reason why this time nothing happened is because Locker took your file, decrypted it and... then what? You didn't tell it what to do with it! That's where the last command comes into play: `-field`. If you've decrypted your file correctly, `-field` uses a field's key which you provide to fetch that field's value from your file and paste it into the Windows clipboard. Add the `-field` argument and the key of a field in that file. Your command line should look something like this:

```
C:\> locker -file file.locker -decrypt my_password xor -field Skype
```

Both passwords and field keys must use the same capitalization as when you created them. This is for security reasons. Run the command one last time. Now the value of the field you specified should remain in your clipboard until it times out. Hooray! You've finally fetched a field through the command line into the clipboard. As a side-note you can still do all of this and call `-ui` on top, even when some of these arguments are missing.

What follows is a list of all possible ways to start Locker with the `-ui` argument using our previous example:

* This opens a new Locker instance and asks you for decrypt info right away, no need to pick the file again:

```
C:\> locker -ui -file file.locker
```

* This opens the file in a new Locker instance and decrypts it right away:

```
C:\> locker -ui -file file.locker -decrypt my_password xor
```

* This does the same as before but copies the field indicated to the clipboard right away:

```
C:\> locker -ui -file file.locker -decrypt my_password xor -field Skype
```

And that's it! Now you know absolutely everything you need to know when it comes to Locker. If you ever need a refresher of how to use any of these arguments, they're listed separately on [this page](https://github.com/ajoscram/Locker/wiki/Command-Line-Arguments-Quick-Reference) for quick reference. Thanks for reading and for using Locker ❤️ !
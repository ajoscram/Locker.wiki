
The command line interface is probably the hardest topic to cover regarding Locker. It also happens to be the most rewarding.

But don't fret, about 30 minutes should be more than sufficient to fully grasp how it works.

First off and most importantly there are a couple of prerequisites to using a program via the command line. As a matter of fact, if you know how to use it skip straight to the list of arguments at the end of this section, you already know all of the hard stuff.

So first thing's first: executing a program. To do this open the command line by pressing the Windows key on your keyboard and searching for "cmd".

What you're looking for is the command prompt. We're going to test things here.

Notice how you're landed on a directory by default. It is the one written before the blinking cursor indicator.

Currently, your prompt should look something like this:

C:\Your\Current\Path>

To run Locker from here, you must change the prompt's directory to wherever you installed it via a command called "cd" (short for change directory).

Easy enough, only type cd, hit Enter and voilá right? Slow your roll. We need to tell cd where we want to move the current directory to.

The easiest way to do this on Windows is to open a file explorer and navigate to the directory which contains the folder that in turn contains Locker.exe.

Drag and drop that folder into the command prompt and it will paste its path as a string of characters.

You could also type out the path yourself, but that tends to be a lot more tedious than this method.

This path we're handing cd is know as an argument, a piece of information that alters cd's behaviour.

Your prompt should look something like this:

C:\Your\Current\Path> cd C:\Lockers\Current\Folder

(Note: sometimes the path will be enclosed air quotes (""). Don't worry, it makes no difference. Those air quotes are needed if some of the folder names in that path have spaces in them.)

If you hit Enter at this point to execute your command, your prompt should change the current directory to where Locker is located.

It should've changed to something like this:

C:\Lockers\Current\Folder>

And you're set! Now you can call Locker as a command. Try typing "locker" and hitting Enter.

If a new instance of Locker didn't open, then re-do the steps and try again. If it did, congratulations! Now we can move on to the next part: using arguments for Locker.

In order to pass arguments to Locker, simply type them out separated by spaces after writing the program name and before hitting Enter, just like we did with cd.

There are a total of five arguemnts locker can receive: -new, -file, -decrypt, -ui and -field. These are explained in detail below, but for now let's use -ui and -new. Your prompt should look something like this:

C:\Your\Locker\Path> locker -new -ui

When you hit Enter, a new Locker instance should have opened, and inside it a new file.

This is because the -ui argument tells Locker that you want to open the graphical user interface (or in other words, Locker's main window), and -new tells it to open a new file in it.

But hang on, previously we didn't need to write anything and Locker still opened the user interface, so what's the point of -ui?

If you pass no arguments at all to Locker, it defaults to the user interface. But if you include other arguments and not -ui, Locker will NOT open a single window.

This is because usually, if we're using the command line to open Locker we're not interested in the user interface.

To further illustrate this point let's look at the last three arguments: -file, -decrypt and -field.

To use these we need to provide them with arguments. Much like how we provide Locker with arguments, these arguments must be provided with other arguments to work.

For these upcoming steps you'll need a Locker file, so go ahead and create one and add some fields. If you have one already, good, we can move on.

First step is typing the stuff we need to set the stage in the command line, by now it should look something like this:

C:\Lockers\Current\Folder> locker -file

As you probably could expect by the name, -file needs a path to a file to work. To fetch that path use the same technique you used for cd's directory, but this time drag and drop your .locker file instead.

Your command line should now include the path to the file:

C:\Lockers\Current\Folder> locker -file C:\Users\Me\Documents\file.locker

Go ahead and hit Enter. If nothing happened then great! That's what's supposed to happen.

See, right now all you've done here is hand Locker the path to a file. Remember that files must be decrypted to be read from in the first place, so Locker has no option but to do nothing since you've given it incomplete information.

For that we're going to need that last command we just executed, so instead of typing it out again press the UP arrow on your keyboard. The command line should reset to the last command executed.

As is probably expected by the name of the argument, -decrypt allows us to decrypt the file. As opposed to -file, -decrypt actually takes two sub arguments: a password and an encrypter name.

The password and encrypter MUST be the ones you used earlier when creating and encrypting your file. It is also important to note that these two sub arguments MUST always come in that exact order and none can be omitted.

So go ahead and add the -decrypt argument to your command line with the arguments it needs. Currently it should look like this:

C:\Lockers\Current\Folder> locker -file C:\Users\Me\Documents\file.locker -decrypt my_password XOR

(Note: if your password has spaces in it, make sure to enclose it with airquotes like this: "my password". Same thing goes for the encrypter name if needed.)

Go ahead and hit Enter again. Aaaaaaaand nothing. Great! That's how it should work. It seems like I'm making you do a whole lotta nothing but trust me, we're getting there.

The reason why this time nothing happened is because Locker took your file, decrypted it and... then what? You didn't tell it what to do with it!

That's where the last command comes into play: -field.

If you've decrypted your file correctly, -field uses a field's key which you provide to fetch that field's value from your file and paste it into the Windows clipboard.

Hit the UP arrow one more time to retrieve our last command. Add the -field argument and the key of a field in that file. Your command line should look something like this:

C:\Lockers\Current\Folder> locker -file C:\Users\Me\Documents\file.locker -decrypt my_password xor -field Skype

(Note: both passwords and field keys must use the same capitalization as when you created them. This is for security reasons.)

For the last time, go ahead and hit Enter. Now this time around the value of the field you specified should remain in your clipboard until it times out.

Hooray! You've finally fetched a field through the command line into the clipboard. As a side-note you can still do all of this and call -ui on top, even when some of these arguments are missing.

What follows is a list of all possible ways to start locker with the -ui argument using our previous example:

C:\Lockers\Current\Folder> locker -ui -file C:\Users\Me\Documents\file.locker

(This opens a new Locker instance and asks you for decrypt info right away, no need to pick the file again)

C:\Lockers\Current\Folder> locker -ui -file C:\Users\Me\Documents\file.locker -decrypt my_password xor

(This opens the file in a new Locker instance and decrypts it right away)

C:\Lockers\Current\Folder> locker -ui -file C:\Users\Me\Documents\file.locker -decrypt my_password xor -field Skype

(This does the same as before but copies the field indicated to the clipboard right away)

Some of you at this point might be scratching your heads wondering how any of this is better than using the regular old graphical user interface. The answer is: batch files.

A Windows batch file (the ones with a .bat extension) is a collection of commands that can be run by the command line, as if you had written them in it yourself.

Let me show you an example of what a batch file would look like:

cd "C:\Programs Files\Program Folder"
start program
cd C:\Lockers\Current\Folder
start locker -file -file C:\Users\Me\Documents\file.locker -decrypt my_password xor -field Program 

(Note: there are a total of four commands issued in the example, if you see more than four lines try stretching the help window to fit them in and avoid confusion.)

Let's go line by line. The first line uses cd to change the current directory to the location of the program you wish to open.

The second line starts that program. Unlike typing these commands out yourself, the batch file needs to be told to start programs.

The third one moves the directory to where you installed locker.

And finally the fourth runs locker and fetches the password for that program into the clipboard.

If you were to create a similar batch file via Notepad or another text editor (remember to change the file extension to .bat) and then run that file, all those lines will be executed.

Now all you need to do is run that file instead whenever you want to open your program, and the password for that program will immediately be available for use by simply pasting from the clipboard. Pretty nifty huh?

Make sure to keep those batch files in a safe location though, because at the end of the day they do contain you password.

And that's it! Now you know absolutely everything you need to know when it comes to Locker.

If you ever need a refresher of how to use any of these arguments, check out the list below. Thanks for reading!

ARGUMENTS:

	-ui
	
Instructs Locker to open its graphical user interface. Can be used in addition to other command combinations to get different results.

	-new

Opens a new file.

	-file path

Opens a file for Locker to work with located in path. If you use -new and -file in the same command then -file takes precedence over -new.

	-decrypt password encrypter

Gives Locker the information it needs to decrypt a file. Needs a -file argument to work. Both the password and the encrypter MUST come in the order presented.

	-field key

Fetches a field given its key from a decrypted file and copies its value to the clipboard. Needs both -file and -decrypt arguments to work.
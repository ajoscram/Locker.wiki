
As was mentioned in the general section, files are the way Locker stores its data (to no one's surprise).

Every file you create is as big as the number of fields you add, plus an insignificant amout of data to keep structure.

But what's a field? Every entry on a file is called a "field". Fields consist of two parts: a "key" and a "value".

A key is the name of the field. A value is the contents you wish to hide.

For example, if I want to store my Skype password "cute_cats!", "Skype" would be my key and and "cute_cats!" my value.

Fields are stored in files line by line, like this:

Skype	cute_cats!
Gmail	cute_dogs?
Steam	cute_pug

Since the line-break is needed to separate fields, keys or values may not include the new-line character (the one made after you press Enter on your keyboard).

Also, you may have noticed there is a bunch of whitespace separating the key and value in every field.

This is known as the Tab character (the one created after pressing Tab on your keyboard).

Keys must not include the Tab character for this reason, but values on the other hand have no problem with it.

Finally, there is one last bit which we haven't discussed: checks.

Checks are a way to, well, check if when you decrypt a file you get back the file you originally created.

As a user, you don't need to worry about creating a file's check, they are created automatically whenever you save a file.

Our previous file with checks would look like this:

THIS IS A CHECK LINE
Skype	cute_cats!
Gmail	cute_dogs?
Steam	cute_pug
THIS IS A CHECK LINE

Notice how the first and last lines are the same text ("THIS IS A CHECK LINE")? That's because they must be the same.

After decrypting a file, Locker checks if the first and last lines match. If they do, voilá your file was correctly decrypted. If they don't, then you'll be prompted with an error.

In the example, the check was just a normal readable string of text. When you save a file, a much more random one will be generated.

In summary,
	
	1) Keys and values must not include a line-break.
	2) Keys must not include a Tab.
	3) The first and last lines of a file are a check,
	   and they must be the same.

These three rules are enforced by Locker when saving and opening files, but keep them in mind if you tamper with files elsewhere.

Once you have created a file, you can move it around or place it where you like. Locker automatically puts a .locker extension on files, but you can give them any extension you'd like before saving.

That's it when it comes to files!
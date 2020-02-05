
Encrypters are the way Locker encrypts and decrypts text in files.

Whenever you save a new file, you'll be prompted for a password and an encrypter.

An encrypter's job is to take your file and scramble (or encrypt) its contents into a new file that is completely different to the old one.

To make sure your files can't be easily decrypted via illegitimate means, encrypters use the password you provide to do their job.

Usually a bit of math or clever use of your password is enough to keep your file secure, even with somewhat crappy passwords.

It is still very much recommended to use a long password nonetheless, about at least 10 characters long. It's the only one you'll have to remember from now on so, yeah, make it strong. 

Once you've created and stored your file, you might want to open it later for future use (duh).

In that case you'll need to provide the same password and encrypter as when you saved it.

The encrypter will then decrypt your file via your password and check if it follows the file structure discussed on the previous "Files" section.

If you feed the wrong encrypter the right password, it WILL fail, so make sure that doesn't happen when opening a file.

If you don't wish to encrypt your file, there is an encrypter which literally does nothing to it. Not sure why you'd use it, but it is marked under "None" in the list of encrypters if you so desire.

That's pretty much about it for the simple decrypter explanation. What lies below in this section is an explanation of how every encrypter works.

If you don't feel like reading through every algorithm that comes with Locker then feel free to skip the rest of this section. When picking an encrypter to use, choose whichever sounds coolest to you :P

For those who are interested in how every algorithm works, what follows is a list describing how every encrypter handles both encryption and decryption.

None: 
	Encryption: It does nothing to your file and stores
	it with the structure described in the "File"
	section. Your password does not matter at all.
	
	Decryption: Again does nothing and reads the file.
	It's important to note checks are still needed.

XOR:
	Encryption: It performs a bit-wise XOR operation
	character by character. Once it reaches the end
	of your password it wraps around and starts again
	from the beginning, until every character in the
	file has been modified.
	
	Decryption: Performs exactly the same algorithm as
	when encrypting. This is because XOR has a pretty
	nifty property when applied twice with the same
	password: it returns the original text
	(otherwise known as a symmetrical algorithm).
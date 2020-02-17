Encrypters are the way Locker encrypts and decrypts text in files. An encrypter's job is to take your file and scramble (or encrypt) its contents into a new file that is completely different to the old one. To make sure your files can't be easily decrypted via illegitimate means, encrypters use the password you provide and checks to do their job.

Usually a bit of math or clever use of your password is enough to keep your file secure, even with somewhat crappy passwords. It is still very much recommended to use a long password nonetheless, about at least 10 characters long. It's the only one you'll have to remember from now on, so make it strong. 

Once you've created and stored your file, you might want to open it later for future use (duh). In that case you'll need to provide the same password as when you saved it. Make sure your selected encrypter is the same you used to save your file, or you'll be presented with an error since the file obviously can't be decrypted by a different encrypter. You can select a different encrypter from the **Settings** > **Change Settings** option in the menu.

The **XOR** encrypter is selected by default. If you don't wish to encrypt your file, there is an encrypter which literally does nothing to it. Not sure why you'd use it, but it is called **None** in the list of encrypters if you so desire.

And that's it regarding encrypters! If you want (or care) to know how every encrypter in the program works read the **Algorithms** section, but for the most part now you (hopefully) understand how Locker works. If you're reading along, continue onwards to the [Usage page](https://github.com/ajoscram/Locker/wiki/Usage)!

## Algorithms

For those who are interested in how the algorithms work, what follows is a list describing how every encrypter handles both encryption and decryption (feel free to skip this):

### 1. None:
   * **Encryption**: It does nothing to your file and stores it with the structure described in the [Files page](https://github.com/ajoscram/Locker/wiki/Files). Your password does not matter at all.
	
   * **Decryption**: Again does nothing and reads the file. It's important to note checks are still needed.

### 2. XOR:
   * **Encryption**: It performs a bit-wise XOR operation character by character. Once it reaches the end of your password it wraps around and starts again from the beginning, until every character in the file has been modified.
	
   * **Decryption**: Performs exactly the same algorithm as when encrypting. This is because XOR has a pretty nifty property when applied twice with the same password: it returns the original text (otherwise known as a symmetrical algorithm).
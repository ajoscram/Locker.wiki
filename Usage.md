There are three major ways you can interact with Locker (other than the command line, which will be discussed in another page):

1. The menu at the top of the main window (the **main menu**).
2. Once a file is opened, through the menu available via right-clicking the file's space on screen (the **file's context menu**).
3. **Keyboard shortcuts** for the most important features.

For the most part, if you browse through the main menu you'll get a good grasp of Locker's features. It's also worth noting that every possible keyboard shortcut is listed there, so if you're not completely new to using software feel free to browse the main menu and skip this page entirely. You're ready for Locker! If you ever need to clarify something, just come here and look it up in the list below. If you want to learn how to use Locker via the command line, read the [Command Line Usage](https://github.com/ajoscram/Locker/wiki/Command-Line-Usage) page. Thanks for downloading and using Locker! ❤️

## Features

### 1. Creating a new file

* Main Menu: **File > New**
* Keyboard Shortcut: **Ctrl+N**

A brand new file will be opened on screen. If another file is already open, it opens a new instance of Locker with a new file in it.

### 2. Adding a new field

* Main Menu: **Edit > Add New Field**
* Keyboard Shortcut: **Ctrl+A**
* File's Context Menu: **Add**

You'll be prompted for a new key and value. Once you're done typing press **Add** and the field's key you just added should appear on the file.

### 3. Deleting a field

* Main Menu: **Edit > Delete Selected**
* Keyboard Shortcut: **Del (Delete)**
* File's Context Menu: **Delete**

Deletes the selected field from the file. To select a field, click it in the list of fields (a.k.a. the file space), it should show up blue. You'll be asked to confirm deletion.

### 4. Copying a field's value into the clipboard

* Main Menu: **Edit > Copy Selected to Clipboard**
* Keyboard Shortcut: **Ctrl+C**
* File's Context Menu: **Copy to Clipboard**

Copies the contents of a selected field's value to the Windows clipboard. It's important to note that the value doesn't stay there forever, after a timeout period (which will be discussed later on) the value on the clipboard will be removed.

### 5. Filtering fields

To filter fields, simply type in the text bar at the bottom of the screen. Any field whose key does not include that text will be hidden. To reset the filter clear the text box.

### 6. Sorting fields alphabetically

* Main Menu: **Settings > Sort Alphabetically**

As implied, this sorts all fields in the file alphabetically. It's important to note that this is a persisted feature, meaning that if you close the program and open it again fields will remain sorted. If you wish to turn it off, simply click it again in the menu. You can tell it is on if it has a check mark next to it.

### 7. Saving a File

* Main Menu: **File > Save As**
* Keyboard Shortcut: **Ctrl+S**

You'll be prompted for a password. Once you press **Save** you'll need to choose the directory and name of the file. Your new file will be created in the directory chosen, and encrypted with the currently selected encrypter. Remember that your selected password and encrypter must be the same when opening it later on!

### 8. Opening an Existing File

* Main Menu: **File > Open**
* Keyboard Shortcut: **Ctrl+O**

You'll be prompted for a password. Once you press **Open** you'll need to choose the file to open. If you need to change the encrypter read [Changing Settings](https://github.com/ajoscram/Locker/wiki/Usage#10-changing-settings) on this page. If you input the correct file, password and encrypter your file should be loaded onto Locker. If anything goes wrong, you'll be notified via an error message. If you already have another file opened then a new instance of Locker will be opened with the same file, password and encrypter you just selected.

### 9. Closing a File

* Main Menu: **File > Close**
* Keyboard Shortcut: **Ctrl+K**

Closes the file you have open on screen. If you have unsaved changes to the file, you'll be asked if you wish to save them before closing.

### 10. Changing Settings

* Main Menu: **Settings > Change Settings**

Clicking this will display a window with adjustable settings. Remember to click on **Save Settings** to save your changes. There are only three settings in Locker:

* **Language:** To change the language select the one you want from the list of available languages. Currently only English and Spanish have been added. Language changes will take effect once you save your settings.
* **Encrypter:** This changes the encrypter used whenever a file is saved or loaded. **Make sure to select the correct one when opening and saving your files.**
* **Clipboard Timeout:** The clipboard timeout dictates how much time needs to pass to clear the clipboard when copying a value to it. The first box from left to right selects the number of minutes and the other one seconds. You can keep a value in the clipboard up to a maximum of 9 minutes and 59 seconds.

### 11. Exiting the application

* Main Menu: **File > Exit**
* Keyboard Shortcut: **Alt+F4**

This is equivalent to closing the file and then closing the application. Similarly to closing a file, if you have unsaved changes you'll be asked if you want to keep them before exiting.

And that's every feature present in Locker! I hope you could find what you were looking for in this section 😄. If you have no interest in using the command line functionality, you officially know everything you need to use Locker. I, however, urge you to revisit the [Command Line Usage](https://github.com/ajoscram/Locker/wiki/Command-Line-Usage) page at some point. It makes password managing very seamless once you have everything set up.

Thanks for reading! 🔒
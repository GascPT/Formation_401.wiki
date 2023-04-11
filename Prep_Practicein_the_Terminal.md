## <b>The Command Line</b> 
### <u>What is it ?</u>
The command line, also known as the command prompt, is a text-based interface for interacting with a computer's operating system. 


### <u>How does it work</u> 
When you enter a command into the command line, the computer interprets it and performs the corresponding action. For example, if you type "dir" (short for "directory"), the command line will display a list of files and folders in the current directory.


### <u>How do I get to one?</u>
To access it on Windows, open Command Prompt by pressing Windows key + R and typing "cmd." On Mac, open Terminal in the Utilities folder. You can then start entering commands to interact with the operating system.



## <b>Basic Navigation</b> 
In Linux, the file system is organized in a hierarchical structure, with all files and directories organized under a single root directory. This root directory is represented by a forward slash (/) and is the starting point for all file system navigation.

To navigate through the Linux directory system, you can use a few basic commands:

    pwd - displays the current working directory.
    ls - lists the files and directories in the current directory.
    cd - changes the current directory to the specified directory.

To move up one directory level, you can use the command cd ... For example, if you are currently in the directory /home/user/documents and you want to move up to the parent directory /home/user, you can use the command cd ...

## <b>More About Files</b> 
The "ls -a" command lists all files in a directory, including hidden files that begin with a dot (.) in their name.
In Linux, everything is treated as a file, including directories, devices, and pipes.


Unlike Windows, Linux doesn't rely on file extensions to determine the file type. Instead, the file's contents and metadata are used to determine its type.


Linux is case-sensitive, so "file.txt" and "File.txt" are treated as two separate files.


## <b>Manual Pages</b> 
Manual pages, also known as man pages, are a form of documentation in Linux and other Unix-like operating systems. They provide detailed information about the usage, options, and functionality of commands and other system components.

To access the manual pages of a command, you can use the "man" command followed by the name of the command you want to learn about. 


## <b>File Manipulation</b>
In a Linux environment, there are several commands available for file manipulation, including:

- touch: used to create an empty file or update the modification time of an existing file.
    Example: touch myfile.txt

- mkdir: used to create a new directory.
    Example: mkdir mydirectory

- rm: used to remove a file or directory. Be careful when using this command, as there is no "undo" option.
    Example: rm myfile.txt or rm -r mydirectory (the -r option is needed to remove a directory and its contents)

- mv: used to move or rename a file or directory.
    Example: mv myfile.txt newfile.txt or mv mydirectory newdirectory

- cp: used to copy a file or directory.
    Example: cp myfile.txt newfile.txt or cp -r mydirectory newdirectory (the -r option is needed to copy a directory and its contents)

It is important to note that some file manipulation commands require appropriate permissions, and can cause irreversible changes to a system if used improperly. Always use caution and double-check before using any file manipulation commands.


## <b>Cheat Sheet</b> 
https://ryanstutorials.net/linuxtutorial/cheatsheet.php
**<How to read & write files of NodeMCU in Windows>**


1) How to use commands of Python.


To check files in storage:

    >>> import os
    >>> os.listdir()
    ['boot.py', 'main.py']

    If you typed the commands, you could see the files in storage.
    In this case, there are 2 files.
    The 'listdir' command is defined in the 'os' library.

To make & remove directories:

    >>> import os
    >>> os.mkdir('dir')

    In this case, you could make a new directory. The name is 'dir'.

    >>> os.rmdir('dir')

    You could remove the 'dir' directory with this command.

To create a file:

    >>> f = open('data.txt', 'w')
    >>> f.write('some data')
    9
    >>> f.close()

    The command in first row is to open the 'data.txt'.
    If there is no 'data.txt' file, you could make a new 'data.txt' file.
    But there is no any contents in that file until now.

    You could change the variable. Now the variable is 'f'.
    And 'w' means 'writing mode'. ('r'=read mode, 'a'=add mode)

    The command in second row is to add contents.
    In this case, 'some data' contents will be saved in 'data.txt' file.
    
    The command in third row is to close the opened file.

To remove a file:

    >>> import os
    >>> os.remove('data.txt')

    If you typed the command, you could remove a 'data.txt' file.


2) How to use 'ESPlorer'

You could get IDE tool & manual of 'ESPlorer' in the below link.

[Integrated Development Environment (IDE) for ESP8266 developers.](https://esp8266.ru/esplorer/)
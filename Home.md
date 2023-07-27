# Kernel Fuzzer for Xen (KF/x)

Welcome to the kernel-fuzzer-for-xen-project wiki! This wiki is the main documentation
for KF/x and includes documentation and training exercises for reference, and to learn
the tool.

## Starter Tutorials

If you are new to KF/x, start here. The tutorials will guide you through all the
knowledge and hands on practice you need to fuzz each of the primary target types
KF/x is built for. The tutorials are all built to be run inside of VirtualBox, so you
can learn to use KF/x no matter what host operating system or hardware you have.

The starter tutorials use tiny binaries to demonstrate how things are done without
letting build systems or complicated configuration get in the way. 

<<<<<<< HEAD
1. [Install KF/x](Installing-KFx-In-Virtualbox)
2. [Creating a Linux Guest](./Creating-A-Linux-Guest.md)
3. [Harnessing a Linux Program](./Harnessing-A-Linux-Binary.md)
4. [Fuzzing a Linux Program](./Fuzzing-A-Linux-Binary.md)
5. [Harnessing a Linux Kernel Module](./Harnessing-A-Linux-Kernel-Module.md)
6. [Creating a Windows Guest](./Creating-A-Windows-Guest.md)
7. [Harnessing a Windows Program](./Harnessing-A-Windows-Binary.md)
8. [Fuzzing a Windows Program](./Fuzzing-A-Windows-Program.md)
9. [Harnessing a Windows Kernel Driver](./Harnessing-A-Windows-Kernel-Driver.md)
10. [Fuzzing a Windows Kernel Driver](./Fuzzing-A-Windows-Kernel-Driver.md)
=======
1. [Install KF/x](./Installing-KFx-In-Virtualbox)
2. [Creating a Linux Guest](./Creating-A-Linux-Guest)
3. [Harnessing a Linux Program](./Harnessing-A-Linux-Binary)
4. [Fuzzing a Linux Program](./Fuzzing-A-Linux-Binary)
5. [Harnessing a Linux Kernel Module](./Harnessing-A-Linux-Kernel-Module)
6. [Creating a Windows Guest](./Creating-A-Windows-Guest)
7. [Harnessing a Windows Program](./Harnessing-A-Windows-Binary)
8. [Fuzzing a Windows Program](./Fuzzing-A-Windows-Program)
9. [Harnessing a Windows Kernel Driver](./Harnessing-A-Windows-Kernel-Driver)
10. [Fuzzing a Windows Kernel Driver](./Fuzzing-A-Windows-Kernel-Driver)
>>>>>>> 9807f4e (Remove md extensions)


## Conventions

### Code Blocks

Throughout this tutorial, command prompts will be shown for both Xen/Linux and Windows.
In code blocks, Xen/Linux commands will be prefixed with a `$` character if output is
shown in the code block and will not be prefixed otherwise. Likewise, PowerShell prompts
will be prefixed with `PS >` when output is shown in the code block and will not be
prefixed otherwise.

### Commands 

To keep formatting of commands easy to read, commands in this tutorial are split over
multiple lines. PowerShell code blocks will split commands using the Windows line
continuation character ```'`'```.  Linux code blocks will split commands using `\`, the
typical Linux line continuation character.  When typing commands manually, you can omit
these line breaks and place options on one line.

For example, the command below:

```powershell
PS > echo `
    "hello"
hello
```

Might also be written:

```powershell
echo "hello"
```

Likewise, the command:

```sh
$ echo \
    "hi"
hi
```

Might also be written:

```sh
echo "hi"
```

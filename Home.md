# Kernel Fuzzer for Xen (KF/x)

Welcome to the kernel-fuzzer-for-xen-project wiki! This wiki is the main documentation
for KF/x and includes documentation and training exercises for reference, and to learn
the tool.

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

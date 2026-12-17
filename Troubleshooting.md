# Troubleshooting

**I forgot the password.**
Start the server once with `--reset-password`.

**"The port is in use".**
Another program, or another ToritoUI, has port 8080. Stop it or use `--port N`.

**The page stopped responding after a rebuild.**
The page is read from disk, so it can be newer than a server that is still running. Stop the server with Ctrl+C and start it again.

**"Stop the current run first".**
A program is still loaded and running or held. Press stop, then load.

**A patch does nothing.**
Check that the program really runs that line, and that it has not already read the value. See [Changing a program](Changing-a-program).

**A file system folder is refused.**
It needs a `C` folder inside.

**A program does not start.**
It may need DLLs the temporary file system does not have. Use a [folder](Virtual-file-system) that contains them.

## Controlling ELVE frontend from stdin

ELVE terminal allows issuing commands. But often you would rather execute a whole script or have commands coming from another software. 

Since the standard input is redirected automatically to the internal terminal, you can pipe your script files to Elve like this:

    cat myelvescript.ext | ./Elve

And of course, this also allows software to launch Elve frontend as a subprocess and invoke commands automatically through stdin.
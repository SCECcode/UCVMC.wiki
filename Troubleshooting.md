# An error occurred while trying to setup UCVM. Specifically, the error was:
<pre>
Error executing command.
At step: ['gunzip', u'./work/lib/euclid3-1.3.tar.gz']
Please contact software@scec.org for assistance setting up UCVM. In your message,
please let us know the operating system on which you are running and some
specifications about your computer
</pre>

This happens if the large files (including euclid3-1.3.tar.gz) are not staged. First run the stage_large_files.py script, then rerun the ./ucvm_setup.py script
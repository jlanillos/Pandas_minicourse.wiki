# INSTALLATION

We are going to be using iPython, a "notebook" where we can type and run Python code. In order to run iPython, we will need to install it through something called "miniconda". Continue to the following steps (they are easy, I promise):

1. Go to https://docs.conda.io/en/latest/miniconda.html
2. Click on the miniconda version which suits you PC (x32 or x64, they are usually x64) for Python 3.8
3. After download has finished, locate the file and execute it
4. Follow the instructions to finish the installation (make sure you choose "only me" version
5. You are ready to open a "Conda terminal". Search in your Desktop "miniconda" and click on ""Anaconda Prompt" or "Miniconda Prompt"
6. A prompt (black terminal) will be displayed. It's where you are going to work
7. Let's install iPython by typing and executing (press enter to execute a command line) the following lines in the terminal (execute them one by one, i.e., type the code or copy/paste it (ctrl+C or ctrl+Shift+V, depending on your OS) and paste it and press Enter. Note: the text after the symbol '#' are comments from me to clarify possible doubts


`pip install ipython # type "yes" or "y" and press Enter if it is required, otherwise, just wait for the installation to end`

`conda update conda # Not essential, but it's a quality checkpoint`

`pip install pandas # Exactly, you are now installing the Pandas library!!`

`pip install matplotlib # This library will help up to display plots`

`pip install scikit-learn # This library will help us to perform advanced maths operations`


You are ready to execute "ipython" in your terminal. Type "ipython" and press Enter.


Also, some preparatory homework: 

1) If you see the ipython screen, it means you can know type Python code. Let's try to import pandas:


`import pandas as pd # pd is a "pandas" for short from now on. You can call it whatever you like it, although we will use this nickname during this workshop`


2) Download some files we will be using during the course: [Drive - Pandas minicourse](https://drive.google.com/drive/folders/1luAZrsdESz_r6Xi3iy9eyhiTxzg5x9LM?usp=sharing) 



If you had any questions regarding dowloading and installing Miniconda, send me an email or follow this page, which also describes very well how to do it: 

[katiekodes.com/setup-python-windows-miniconda](https://katiekodes.com/setup-python-windows-miniconda/)


**SEE YOU SOON to play with: ** [this Python code!](https://github.com/jlanillos/Pandas_minicourse/blob/main/PAM50xplore.py)
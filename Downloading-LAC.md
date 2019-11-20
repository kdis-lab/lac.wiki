LAC could be downloaded using two different ways: using git as command line or directly from the webpage. Both options are described below.

## Using git

Next, the installation of git is described for each supported operative system and a complete explanation on how to download LAC is also carried out.

-   GNU-Linux. In this operating system git packages could be installed using the package manager of your distribution. For Debian based systems, it could be installed using:

    ``` {.bash language="bash" numbers="none"}
     # apt update && apt install git-core
    ```

    Similarly, for Fedora based systems, it could be installed running:

    ``` {.bash language="bash" numbers="none"}
     # yum install git-core
    ```

-   MAC OS X. If XCode was previously installed, git may already be installed. Anyway, git could be installed using Homebrew running the  following command.

    ``` {.bash language="bash" numbers="none"}
     # brew install git
    ```

-   Windows. For this operating system there is a software called *Git for windows* which enables to easily install Git. It can be publicly found on its website (<https://gitforwindows.org/>). From this website (see next Figure), the _Download_ button is clicked.

    ![image](https://i.ibb.co/6rFr8hR/git-download.png)

    This button automatically detects which operating system are being used and download the best possible version. In cases where the detector cannot automatically check which is the best version, it redirects to the Github releases page for this software, where all the available versions could be found. At the time of writing this document, the latest available version is 2.22.0 (See next Figure).

    ![image](https://i.ibb.co/thM2j4q/git-download-github.png)

    The binary installer could be found under the Assets drop-down (See next Figure). *exe* files are recommended since they are more easy to install.

    ![image](https://i.ibb.co/RybBzg0/assets.png)

    Once installer has been downloaded, it has to be started making double click. The Git Setup wizard screen starts. Licence should be read before continuing, and the Next button has to be clicked. Default options are enough, and no change is required. See Manual (Section 2.1) for images of these steps.


Once git is installed, to check if it was correctly installed the following command may be executed. In windows it should be run on the Command prompt of windows (cmd). In GNU-Linux or MAC OS X it could be run on whatever terminal emulator is being used.

``` {.bash language="bash" numbers="none"}
 $ git --version
```

Finally, LAC could be easily downloaded running:

``` {.bash language="bash" numbers="none"}
 $ git clone --branch v0.2.0 https://github.com/kdis-lab/lac.git
```

It will create a directory on the current path with the name of *lac*. This directory contains the source code and the user manual for the version previously specified. Thus, the current path has to be changed to the new created directory using the command _cd_.

``` {.bash language="bash" numbers="none"}
 $ cd lac
```

## Using Github web

![image](https://i.ibb.co/B4BFjQj/clone.png)

Github provides a direct link to download LAC without requiring to use git. It is much more easy to download, but it does not enable to fetch latest updates easily but this whole process has to be repeated for each new released version. LAC could be downloaded visiting the Github repository publicly available at <https://github.com/kdis-lab/lac>, and clicking on the green button with the text _Clone or download_.
Then, a small pop-up opens, showing a _Download ZIP_ button (See previous Figure). After clicking on that button, a compressed file is downloaded with all the content of the repository. ZIP file only has to be extracted to obtain all the content of the repository.

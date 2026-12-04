# Data Skills for Digital Collections (ds4dc)

Welcome to the home page for Data Skills for Digital Collections, a training course and collaboration event jointly run by the Forest Research Institute Malaysia and the Royal Botanic Gardens Kew.
We are generously supported by the Alan Lennox Boyd Foundation.

## Events

- "Dry-run" workshops through October 2026 at RBG Kew 
- Training course and workshop, 30th November - 4th December 2026, Forest Research Institute of Malaysia, Kuala Lumpur.

## Materials

- Day 1 - Introduction to the digital extended specimen, digitisation approaches
- Day 2 - Data cleaning with Open Refine: [lesson plan](https://ds4dc.github.io/OpenRefine-ecology-lesson/), [shared notes](https://hackmd.io/JvOxIifiT26N6KY0liMa9Q?both#Day-2---open-refine)
- Day 3 - Geonomia, a georeferencing toolbox: [shared notes](https://hackmd.io/JvOxIifiT26N6KY0liMa9Q?both#Day-3---specimen-grouping)
- Day 4 - Charting and mapping with R: [lesson plan](https://ds4dc.github.io/R-ecology-lesson/), [shared notes](https://hackmd.io/JvOxIifiT26N6KY0liMa9Q?both#R)
- Day 5 - Application to own data, adding extensions to Open Refine ([shared notes](https://hackmd.io/JvOxIifiT26N6KY0liMa9Q?both#Day-5))
    - [Simplify addition of columns from data in repositories](https://github.com/ds4dc/openrefine-extension-columns/releases/tag/v0.1.0)
    - [Gallery view of images, maps](https://github.com/ds4dc/openrefine-extension-viewer/releases/tag/v0.1.0)

[Shared notes document](https://hackmd.io/@nickynicolson/r1hoYIK1Qx/https%3A%2F%2Fhackmd.io%2FJvOxIifiT26N6KY0liMa9Q%2Fpublish)

## Course preparation

- Install Open Refine and R (instructions below)
- Register for a github account - https://github.com/signup
- Introduce yourself on the [welcome thread](https://github.com/orgs/ds4dc/discussions/2) on the discussion board
- Select some sample specimen data from your own research or institution. This could be a list of specimens for citing in a specimen based project or a particular family or genus from your herbarium. This data can be saved in any spreadsheet compatible format (e.g. .xlsx, .xls, .csv, .tsv, .ods). 

## Installation instructions

### Open Refine

You will need **OpenRefine version 3.7.2** and a web browser.

Note: OpenRefine is a Java program that runs on your machine (not in the cloud). It runs inside your browser, but no web connection is needed.

Download OpenRefine version 3.7.2 from [https://openrefine.org/download](https://openrefine.org/download).

- Do not download beta versions or the release candidates. These are only for development and testing of the software.
- If you are on Windows and do not have Java installed, download the version `Windows (including Java)`.
- Unzip the downloaded file into a directory and name that directory something like OpenRefine.
- Check below for further instructions depending on your operating system.

#### Windows

1. Go to your newly created OpenRefine directory.
2. Launch OpenRefine by double clicking on `openrefine.exe` (this will launch a black command prompt window first; ignore this window, and wait for OpenRefine to launch in the web browser, which is where you will interact with the program).

- If Windows displays a blue notification titled `Microsoft Defender SmartScreen prevented an unrecognized app from starting`, click on `More info` and then click on `Run anyway`.

1. If you are using a different browser, or OpenRefine does not automatically open for you, point your browser at [http://127.0.0.1:3333/](https://127.0.0.1:3333/) or [http://localhost:3333](https://localhost:3333) to launch the program.

#### Mac

1. Go to your newly created OpenRefine directory.
2. Drag the OpenRefine icon into Applications folder, and `Ctrl-click/Open…` it.

- If Mac shows a notification when you try to run the program that it cannot verify the developer, click `Cancel`. Then, `Right-click` or `Ctrl-click` the icon and select `Open`. The notification will now have an `Open` button. If it does not allow to open the program, repeat the process and there will be an `Open` button the second time. For additional details, consult the [OpenRefine installation guide](https://docs.openrefine.org/manual/installing#install-or-upgrade-openrefine).

1. If you are using a different browser, or OpenRefine does not automatically open for you, point your browser at [http://127.0.0.1:3333/](https://127.0.0.1:3333/) or [http://localhost:3333](https://localhost:3333) to launch the program.

#### Linux

1. Navigate to your newly created OpenRefine directory using the command line.
2. Type `./refine` into the terminal within the OpenRefine directory
3. If you are using a different browser, or OpenRefine does not automatically open for you, point your browser at [http://127.0.0.1:3333/](https://127.0.0.1:3333/) or [http://localhost:3333](https://localhost:3333) to launch the program.

### Web Browser

OpenRefine requires one of these web browsers installed in your computer:

- Google Chrome
- Chromium
- Safari
- Opera
- Microsoft Edge

OpenRefine has some issues with Firefox. Internet Explorer is not supported.

Note: Other versions of OpenRefine should work, but the results might be different due to changes in the software or default settings.

## R

### Windows

(**Kew users** can install R and RStudio from the company portal - click the start button in windows, type "company portal", when it loads click "apps" and type "R" in the search bar, you should see a panel with the R logo. Click to install.)

* Download R from the [CRAN website](https://cran.r-project.org/bin/windows/base/release.htm).
* Run the `.exe` file that was just downloaded
* Go to the [RStudio download section of the RStudio User Guide](https://docs.posit.co/ide/user/#direct-downloads-open-source) on the Posit site
* Under *Installers* select **Windows - RSTUDIO-xxxx.yy.z-zzz.exe** (where x = year, y = month, and z represent version numbers)
* Double click the file to install it
* Once it's installed, open RStudio to make sure it works and you don't get any error messages.
  

### MacOS

* Download R from the [CRAN website](https://cran.r-project.org/bin/macosx/).
* Select the `.pkg` file for the latest R version
* Double click on the downloaded file to install R
* It is also a good idea to install [XQuartz](https://www.xquartz.org/) (needed by some packages)
* Go to the [RStudio download section of the RStudio User Guide](https://docs.posit.co/ide/user/#direct-downloads-open-source) on the Posit site
* Under *Installers* select **Mac OS 13+ - RSTUDIO-xxxx.yy.z-zzz.dmg** (where x = year, y = month, and z represent version numbers)
* Double click the file to install RStudio
* Once it's installed, open RStudio to make sure it works and you don't get any error messages.

### Linux

* Click on your distribution in the [Linux folder of the CRAN website](https://cran.r-project.org/bin/linux/). Linux Mint users should follow instructions for Ubuntu.
* Go through the instructions for your distribution to install R.
* Go to the [RStudio download section of the RStudio User Guide](https://docs.posit.co/ide/user/#direct-downloads-open-source) on the Posit site
* Select the relevant installer for your Linux system (Ubuntu/Debian or Fedora)
* Double click the file to install RStudio
* Once it's installed, open RStudio to make sure it works and you don't get any error messages.


### Update R and RStudio

If you already have R and RStudio installed, first check if your R version is up to date:

* When you open RStudio your R version will be printed in the console on the bottom left. Alternatively, you can type `sessionInfo()` into the console. If your R version is 4.0.0 or later, you don't need to update R for this lesson. If your version of R is older than that, download and install the latest version of R from the R project website [for Windows](https://cran.r-project.org/bin/windows/base/), [for MacOS](https://cran.r-project.org/bin/macosx/), or [for Linux](https://cran.r-project.org/bin/linux/)
* It is not necessary to remove old versions of R from your system, but if you wish to do so you can check [How do I uninstall R?](https://cran.r-project.org/bin/windows/base/rw-FAQ.html#How-do-I-UNinstall-R_003f) 
* After installing a new version of R, you will have to reinstall all your packages with the new version. For Windows, there is a package called `installr` that can help you with upgrading your R version and migrate your package library. A similar package called `pacman` can help with updating R packages across
To update RStudio to the latest version, open RStudio and click on 
`Help > Check for Updates`. If a new version is available follow the 
instruction on screen. By default, RStudio will also automatically notify you 
of new versions every once in a while.


### Install required R packages

During the course we will need a number of R packages. Packages contain useful R code written by other people. We will use the packages `tidyverse`, and `rgbif`. 

To try to install these packages, open RStudio and copy and paste the following command into the console window (look for a blinking cursor on the bottom left), then press the <kbd>Enter</kbd> (Windows and Linux) or <kbd>Return</kbd> (MacOS) to execute the command.

```r
install.packages(c("tidyverse", "rgbif"))
```

Alternatively, you can install the packages using RStudio's graphical user interface by going to `Tools > Install Packages` and typing the names of the packages separated by a comma.

R tries to download and install the packages on your machine. 

When the installation has finished, you can try to load the packages by pasting the following code into the console:

```r
library(tidyverse)
library(rgbif)
```

If you do not see an error like `there is no package called ‘...’` you are good to go! 

## People

- Nicky Nicolson (RBG Kew) - [@nickynicolson (github)](https://github.com/nickynicolson) / n.nicolson@kew.org
- Steven Bachman (RBG Kew) - [@stevenpbachman (github)](https://github.com/stevenpbachman) / [google scholar](https://scholar.google.com/citations?user=xx6KDsUAAAAJ&hl=en) / s.bachman@kew.org
- Sue Han Lee (Swinburne University) - [@AdelineMomo (github)](https://github.com/AdelineMomo) / [google scholar](https://scholar.google.com/citations?user=D38UZF8AAAAJ&hl=en) / [Swinburne staff profile](https://www.swinburne.edu.my/staff/lee-sue-han/)
- Yee Wen Low (Singapore Botanic Garden) - [google scholar](https://scholar.google.com/citations?user=oPwP0OgAAAAJ&hl=en)
- Sam Yen Yen (Forest Research Institute of Malaysia) - [google scholar](https://scholar.google.com/citations?user=j0l_XIgAAAAJ&hl=en)
- Eve Lucas (RBG Kew) - [@el12kg (github)](https://github.com/el12kg) / e.lucas@kew.org

  
## Useful links

(tbc)
- Carpentries training initiative: https://carpentries.org


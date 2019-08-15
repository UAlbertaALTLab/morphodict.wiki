# Prerequisites:
- Install HFST

    Make sure `hfst-optimized-lookup` is a recognizable command on the terminal

    On Linux:

    > `$ sudo apt-get install -y hfst`

    On Mac:

    > Not tested. `$ brew install hfst`

    On Windows:

    > Not tested. Download hfstol binary file. Use `doskey` to alias as `hfst-optimized-lookup` if nessasary.

    For help, see [HFSTOL installation guide](https://github.com/hfst/hfst#installation-packages-for-debian-and-ubuntu)


- XML Dictionary Files

   Download `crkeng.xml` and `engcrk.xml` and place them under `CreeDictionary/res/dictionaries/`

   These files are copyright protected and not allowed on github. Ask coworkers, or download from production server under the same directory. On server sapir. The direcotry is `/opt/cree-intelligent-dictionary/CreeDictionary/res/dictionaries/`
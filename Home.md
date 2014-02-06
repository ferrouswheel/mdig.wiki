**Modular Dispersal in GIS** (or **MDiG**) is a framework for modelling
the spread of a species' population distribution through time. The software is
built upon the powerful open-source GIS platform [GRASS](http://grass.itc.it])
and provides a simulation manager that can automate analysis across replicates
and occupancy maps.

MDiG has been used in a variety of [published applications](Publications) and
was developed as result of Joel Pitt's [PhD thesis](http://researcharchive.lincoln.ac.nz/d
space/bitstream/10182/912/3/Pitt_PhD.pdf) on modelling invasive
species spread over heterogeneous environments.

[More about MDiG...](About MDiG)

## Get MDiG

'''For Windows''' you can download this installer which bundles GRASS 6.4 with
MDiG: [MDiG
0.3.2 Windows installer](http://fruitionnz.com/dist/MDiG-0.3.2-GRASS-6.4.SVN-1-Setup.exe).

  * If you are not running Windows 7, you may need this update from Microsoft: [vcredist_x86.exe](http://www.microsoft.com/downloads/en/details.aspx?familyid=9b2da534-3e03-4391-8a4d-074b9f2bc1bf&displaylang=en).
  * If you want to be able to generate animated gifs, you'll need the convert utility that is provided as part of [ImageMagick](http://www.imagemagick.org/script/binary-releases.php#windows).

'''For Ubuntu/Linux''' you'll have to grab the code using git.

> git clone https://github.com/ferrouswheel/mdig

You'll need to install the requirements mentioned in the README file yourself,
and then compile the dispersal modules as mentioned in grass-modules/README.
More details [available here](Installation on Linux)

If you are a researcher interested in using MDiG, then feel free to
[mailto:joel@fruitionnz.com contact me] or send a message to the mailing list.
Depending on what you need I may be able to assist you, or you could sponsor
development for particular features. Note, any development I do, sponsored or
otherwise, will be released publicly and open-source.

## Documentation

  * <font color=red>Important</font>: [Upgrading](Upgrading)
  * Install guides:
    * [Installation on Linux](Installation on Linux)
  * [User Guide](User Guide) - covers how to create a model file, configuration of MDiG, running and analysis.
  * [Cookbook](Cookbook) - How to carry out various tasks that often come up in relation to MDiG, GRASS, and dispersal models.

## Development

Currently MDiG was developed as part of [http://ferrouswheel.me/phd my PhD
research] at [http://www.lincoln.ac.nz Lincoln University]. Although I
somewhat maintain MDiG, most of my time is spent on applying the model to case
studies for contract work. I'll try and fix bugs and develop the software
further as I get the chance. Users should [https://bugs.launchpad.net/mdig
submit bugs on the open-source developer site Launchpad].

  * [Redesign of MDiG](Redesign of MDiG) - A number of major reworkings that would improve MDiG, now that it's use and functionality is better defined.
  * [Todo List](Todo List)
  * [Parallel processing](Parallel processing) - plans for client server operation.
  * [Filesystem layout](Filesystem layout) - Description for the new layout of MDiG related files.
  * [Version History](Version History) - List of changes/features from version to version.
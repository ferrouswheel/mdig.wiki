MDiG is designed to model the spread of invasive species. This page attempts to describe the [XML](http://en.wikipedia.org/wiki/XML) format for specifying dispersal models.

### The `model` element

All the model elements must be contained in the DispersalML file root element named `<model>`.

### User

    <user>
      <email>joel@fruitionnz.com</email>
    </user>

This section allows an email to be specified which the system should attempt to email once the simulation is finished. This primarily for the potential case of MDiG used via a web-based interface,  allowing jobs to be submitted with MDiG emailing the user on completion of the simulation with a URL to the results (requesting a login with necessary).

### Name

    <name>lhumile</name>

A simple alphanumeric name for use in filenames, and for referring to the species.

### Description

    <description>Argentine Ant</description>

Verbose description of the model and/or organism. Primarily intended for users to explain their model when they pass it on to other researchers or archive it.

### Random

    <random>
      <initialSeed> 1 </initialSeed>
      <replicates> 1 </replicates>
      <offset> 0 </offset>
    </random>

Sets up the random number generator and number of simulation replicates, `<initialSeed>` indicates the seed to be used for the first replicate. `<replicates>` is the number of times to repeat each permutation of parameters. The `<offset>`parameter indicates the state of the random number generator when MDiG last finished running simulations on the model (in the case that not all simulations were finished last time MDiG was run using this model definition file, allowing it to resume where it left off).
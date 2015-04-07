Please excuse the state of this guide. Being the sole maintainer and contributor of this project (among other projects and commitments), means I'm unable to do full justice to the user guide. Feel free to contribute or to [mailto:joel@fruitionnz.com email me] questions about sections that are unclear or are of particular interest.

## Concepts

### The Instance execution loop
A dispersal model can have a number of "instances". Each instance is a unique combination of parameters (if you've set up a range of parameters to simulate, i.e. for sensitivity analysis) and a management strategy.

Each instance runs a number of "replicates". When a replicate is run, it goes through each timestep, and then splits the execution of that timestep into lifestages. When a lifestage is run, the various events associated with it are processed in sequential order.

After all lifestages are executed (i.e. just before transitioning to the next timestep), and if there is an associated [[Management Strategy]] for the instance, then the appropriate treatments are applied to each lifestage distribution map.

## Getting Started

### Installation

See either [[Installation on Linux]] or [[Installation on Windows]] for installation instructions.
If you're on Ubuntu, you can also have a look at [[Installation on Linux (the fast way)]].

### Usage

Without options, MDiG will print out the actions it can perform:

    ~$ mdig.py 
    Usage: mdig.py <action> [options] [model_name|model.xml]

    
    === Actions ===
    add      - Add a model to the repository based on an xml definition.
    admin    - Perform miscellaneous administative tasks
    analysis - Perform analysis on a model and create occupancy envelopes
    export   - Export images and movies of simulation.
    info     - Display information about a model in the MDiG repository.
    list     - List the models currently in MDiG repository.
    node     - Runs MDiG as a node in a distributed instance of MDiG
    remove   - Remove a model from the repository and delete mapset.
    roc      - Create Receiver Operating Characteristic curves for occupancy envelopes and calculate AUC.
    run      - Run a model
    web      - Run a webserver that allows interaction with MDiG
    Options:
    -h (--help) 	 Display action specific help

    model_name is the name of a model within the repository.
    model.xml is the file containing the simulation details.

Note, depending on how current this documentation is and which version of MDiG you are using, this list of actions could be different to what you see when you ask MDiG for help. For more information about each action, see the [[List of MDiG Actions]].

### Setting up a model

To create and run a model there are several steps:

* First create a [[DispersalML]] file.
* Run the MDiG `add` action specifying the filename of your model:
    $ mdig.py add my_dispersal_model.xml
  This will parse the model file, and ensure it doesn't have any obvious errors, and then add it to the [[MDiG Repository]]. The result of the `add` action is that it creates a new mapset in your current GRASS location with the same name as the model. Thus, when you add the model, you should be in the same [[location]] as all the other data that the model references. Maps from other mapsets may be referred to in the model DispersalML file by using the standard GRASS `map_name@mapset_name` syntax. For more detail see [[Creating a new location]].
* Run MDiG, referencing the model by its name (not the filename, as was used in the `add` action):
    $ mdig.py run my_dispersal_model_name
* Go have a cup of coffee or a nap while you wait for the model to run (depending on the size of the region, resolution and number of replicates).

After you have run the simulation, you probably want to analyse the results. Here are some [[Example Analyses|examples of useful analysis commands]].

## Configuration

A configuration file is created at `.mdig/mdig.conf` by default if it doesn't exist. MDiG will create the `.mdig` directory if it doesn't already exist.

MDiG uses [ConfigObj](http://www.voidspace.org.uk/python/configobj.html) for config file management, and so follows the format [specified here](http://www.voidspace.org.uk/python/configobj.html#the-config-file-format). The specific options and their default values are discussed at [[mdig.conf]].

## Modules

Dispersal models are composed of a series of modules which temporally advance the population distribution map in some way. There are [[List of MDiG modules|modules that come with MDiG]] but modules can also be composed from GRASS GIS commands.

## Management

This section covers simulating management strategies in MDiG. These are additional instances of the dispersal model which are altered according to a set of treatments. These treatments can be global or restricted to a certain region. Treatments impact the spread of population distribution either by adding an additional event to a lifestage, or by modifying a variable that has previously been specified in the event loop.

### Model format

Create a `<management>` tag between `<lifestages>` and before `<instances>` or the closing tag `</model>`. The rough layout is:

    <management>
      <strategy name="outliers_mw" region="mdig_region_id">
        <description>Control outliers in Manuwatu</description>
        <delay>1</delay> <!--optional-->
        <treatments>
          <t>treatment action... see below</t>
          <t>...</t>
          ...
        </treatments>
      </strategy>
      <strategy>...</strategy>
    </management>

Each `<strategy>` element is a separate management strategy to try. All dispersal instances will be run without management first, and then with all defined strategies. You can think of management strategies as another variable from which dispersal instance permutations are created (indeed, this is the way it's implemented in the code). As a result of this, it's worth realising that adding various strategies is going to create a potentially large number of dispersal instances if you are also doing sensitivity analysis of variables. The author suggests you do sensitivity analysis as a separate model, and then run management strategies with the mean expected value for variables.

Note that `region="mdig_region_id"` refers to the region `id` specified earlier in the model (see [[User Guide#Region]]), it doesn't specify the region where the ManagementStrategy is applied (for that aspect see [[User Guide#Treatment Area]]).
== Usage ==
If invoked without options, MDiG will print out its help page, as any GRASS command:
    
    GRASS 6.4.3 (MDiG):~/mdig > ./mdig.py
    Unknown action 'None'
    MDiG 0.3.2 - "Digger"
    Usage: mdig.py <action> [options] [model_name|model.xml]
    
    === Actions ===
    add        - Add a model to the repository based on an xml definition.
    admin      - Perform miscellaneous administative tasks
    analysis   - Perform analysis on a model and create occupancy envelopes
    export     - Export images and movies of simulation.
    info       - Display information about a model in the MDiG repository.
    list       - List the models currently in MDiG repository.
    node       - Runs MDiG as a node in a distributed instance of MDiG
    reduce     - Take a series of CSV output files and calculate average and std.
    remove     - Remove a model from the repository and delete mapset.
    repository - Set/modify the current MDiG repository and location
    reset      - Reset the model. Delete all prior instances/replicates.
    roc        - Create Receiver Operating Characteristic curves for occupancy envelopes and calculate AUC.
    run        - Run a model
    stats      - Calculate univariate statistics for maps.
    web        - Run a webserver that allows interaction with MDiG
    
    Options:
    -h (--help) 	 Display action specific help
    
    model_name is the name of a model within the repository.
    model.xml is the file containing the simulation details.
    

Note, depending on how current this documentation is and which version of MDiG you are using, this list of actions could be different to what you see when you ask MDiG for help. For more information about each action, see the [List of MDiG Actions](https://github.com/ferrouswheel/mdig/wiki/List-of-MDiG-Actions).
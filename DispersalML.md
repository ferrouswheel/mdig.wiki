MDiG is designed to model the spread of invasive species. This page attempts to describe the [http://en.wikipedia.org/wiki/XML XML] format for specifying dispersal models.

== The ''model'' element ==

All the model elements must be contained in the root element named ''model''.

== User ==

 &lt;user&gt;
   &lt;email&gt;joel@fruitionnz.com&lt;/email&gt;
 &lt;/user&gt;

This section allows an email to be specified which the system should attempt to email once the simulation is finished. This primarily for the potential case of MDiG used via a web-based interface,  allowing jobs to be submitted with MDiG emailing the user on completion of the simulation with a URL to the results (requesting a login with necessary).<br />

== Name ==

 &lt;name&gt; lhumile &lt;/name&gt;

A simple alphanumeric name for use in filenames, and for referring to the species.<br />

== Description ==

 &lt;description&gt; Argentine Ant &lt;/description&gt;

Further description of the model and/or organism. Primarily for users to explain their model when they pass it on to other researchers or archive it.<br />

== Random ==

<pre>
 &lt;random&gt;
     &lt;initialSeed&gt; 1 &lt;/initialSeed&gt;
     &lt;replicates&gt; 1 &lt;/replicates&gt;
     &lt;offset&gt;0&lt;/offset&gt;
 &lt;/random&gt;
</pre>

Sets up the random number generator and number of simulation replicates, <span>'''initialSeed'''</span> indicates the seed to be used for the first replicate. <span>'''replicates'''</span> is the number of times to repeat each permutation of parameters. <span>'''offset'''</span> indicates the state of the random number generator when MDiG last finished running simulations on the model (in the case that not all simulations were finished last time MDiG was run using this model definition file, allowing it to resume where it left off).<br />

== Regions ==

Indicates a list of regions to carry out simulations on. Each region entry has the format:<br />

<pre>
 &lt;region id="a" name="test"&gt;
     &lt;resolution&gt;150&lt;/resolution&gt;
     &lt;extents north="6609068" south="6354012" west="2568074" east="2829814"/&gt;''
     &lt;background&gt;''
        &lt;map&gt;aa_background&lt;/map&gt;
     &lt;/background&gt;''
 &lt;/region&gt;
</pre>

The <span>''id''</span> tag of the <span>'''region'''</span> is used for completed simulations to refer to, the <span>''name''</span> parameter loads an predefined existing region with the given name. In GRASS this is equivalent to the command "g.region region=test". Any sub elements will override the parameters of this loaded region however.<br /><span>'''Resolution'''</span> indicates the raster resolution for simulation. <span>'''Extents'''</span> indicates the boundaries of the simulation region.<br /><span>'''Background'''</span> specifies what should be displayed first when updating the map display. This is a "map type"<br />

=== A brief diversion into what a map type is ===

Map types are nodes of the XML tree that can have the following values:<br />

* A <span>'''&lt;map&gt;'''</span> sub element is the name of a map in the current location using with optional mapset (using @ GRASS format). Example: nz_dem@simulation refers to the nz_dem map in the simulation mapset.
* A <span>'''&lt;value&gt;'''</span> sub element indicates a constant value across the current region.
* A <span>'''&lt;mapcalc&gt; '''</span>sub element specifies a Map Algebra expression. This can have an optional attribute "refresh" which means the map should be regenerated everytime it is accessed. This is in the case of random elements or dependencies on changing maps. The format of the expression is the same format that the GRASS command r.mapcalc accepts.

== Period ==

<pre>
 &lt;period&gt;
     &lt;startTime&gt; 1990 &lt;/startTime&gt;
     &lt;endTime&gt; 2006 &lt;/endTime&gt;
     &lt;step&gt; 1 &lt;/step&gt;
     &lt;timeUnit&gt; Year &lt;/timeUnit&gt;''
     &lt;numberOfTimeIntervals&gt; 365 &lt;/numberOfTimeIntervals&gt;''
     &lt;numberOfTimeIntervalUnit&gt; Day &lt;/numberOfTimeIntervalUnit&gt;''
 &lt;/period&gt;
</pre>

Indicates the start and end time of the simulation. Optionally, it also specifies, the length of each discrete time step (<span>'''&lt;step&gt;'''</span>). The units of time that simulation is dealing with (&lt;<span>'''timeUnit&gt;'''</span>). How the <span>'''timeUnit'''</span> should be divided for timing of lifestages.<br /><br />The total range for phenology events to occur in is [1 .. (<span>'''&lt;numberOfTimeIntervals&gt;'''</span> * <span>'''&lt;step&gt;'''</span>)]<br /><br />The default values for <span>'''&lt;step&gt;'''</span>, <span>'''&lt;timeUnit&gt;'''</span>, <span>'''&lt;numberOfTimeIntervals&gt;'''</span> and <span>'''&lt;timeIntervalUnit&gt;'''</span> are shown.<br />

== Output ==

<pre>
 &lt;output&gt;
    &lt;raster&gt;
        &lt;interval&gt;1&lt;/interval&gt;
        &lt;lifestage&gt;all&lt;/lifestage&gt;
    &lt;/raster&gt;
    &lt;png&gt;
       &lt;interval&gt;1&lt;/interval&gt;
       &lt;showTime&gt;true&lt;/showTime&gt;
       &lt;showGrid size="500"&gt;false&lt;/showGrid&gt;
    &lt;/png&gt;
 &lt;/output&gt;
</pre>

Output indicates what direct output (the population distribution maps) of the simulation/model should be saved. <span>'''&lt;raster&gt;'''</span> allows for the raster maps that are generated to be permanently saved - and are then referenced in the completed instances of the simulation (for later access in analysis). <span>'''&lt;interval&gt;'''</span> indicates how many maps should be skipped (1= indicates none). Note that if the time step for the simulation is &gt; 1 then the interval is NOT the difference between successive time values, but the number of steps. <span>'''&lt;lifestage&gt;'''</span> indicates the id of the lifestage to save the distribution of.<br /><br /><span>'''&lt;png&gt;'''</span> allows for graphics to be output while the simulation is being performed. This has the same format as <span>'''&lt;raster&gt;'''</span>, but can also overlay a grid <span>'''&lt;showGrid&gt;'''</span> with resolution <span>''size''</span>, and display the simulation time <span>'''&lt;showTime&gt;'''</span>.<br /><br />

== Lifestages ==

Lifestages contains all the lifestage elements within the tags:<br />

 &lt;lifestages&gt; ... &lt;/lifestages&gt;

=== Transition ===

Population-based simulations with different lifestages can apply a matrix-based population model using this feature.  The [[transition files]] specified within the transition tags contain all of the detail pertaining to the transition matrix, including implementing stochasticity and using different matrices across the landscape.

<pre>
     &lt;transition&gt;
         &lt;popMod file="stochasticMatrix_A.xml"/&gt;
         &lt;popMod file="stochasticMatrix_B.xml"/&gt;
         &lt;popMod file="stochasticMatrix_C.xml"/&gt;
     &lt;/transition&gt;
</pre>

=== Lifestage ===

Each lifestage is specified by &lt;lifestage name="all" populationBased="false"&gt;. The <span>''name''</span> is for referral in maps, <span>''populationBased''</span> indicates whether this lifestage is based on presence and absences or population density. Each lifestage has the following sub-elements:<br />

==== &lt;initialDistribution&gt; ====

This tag indicates the the initial distribution for the current lifestage. It has a parameter <span>''region''</span> that expects a region ID to indicate what region the initial distribution is for.<br />It can contain either a map type or a coordinates list such as, e.g:<br />

<pre>
     &lt;sites&gt;
         &lt;s x="2671900" y="6474300"/&gt;
         &lt;s x="2671900" y="6474400"/&gt;
         &lt;s x="2672400" y="6474500"/&gt;
     &lt;/sites&gt;
</pre>

Coordinates are read in as vector points, and then converted to a raster. <span>''count''</span> is an optional parameter to the sites <span>'''&lt;s&gt;'''</span> tags, for use when the lifestage is population based.<br />

==== &lt;phenology&gt; ====

Indicates when the lifestage occurs. Needs a region ID in the <span>''region''</span> parameter. It expects a map type as a sub element. The values of which indicate when in the range [1 .. <span>'''&lt;step&gt;*&lt;numberOfIntervals&gt;'''</span> ] the lifestage should occur.<br />

==== A number of &lt;event&gt; elements ====

<pre>
 &lt;event name="r.dispersal.neighbour"&gt;
 	&lt;param name="shape"&gt;
 		&lt;value&gt;186&lt;/value&gt;
 	&lt;/param&gt;
 	&lt;param name="radius"&gt;
 		&lt;variable id="var1"&gt;
			&lt;value&gt;3000&lt;/value&gt;
			&lt;value&gt;2000&lt;/value&gt;
		&lt;/variable&gt;<br />
 	&lt;/param&gt;
 	&lt;ifNotPopulationBased&gt;
 		&lt;flag name="b"/&gt;
 	&lt;/ifNotPopulationBased&gt;
 &lt;/event&gt;
</pre>

Each of these <span>'''&lt;event&gt;'''</span> elements define a spread or population process. The <span>''name''</span> parameter indicates the GRASS command that carries out the process. What then follows are a number of <span>'''param'''</span> elements which are command line arguments to <span>''name''</span>. Each <span>'''param'''</span> can have a <span>'''value'''</span> element, or a <span>'''variable'''</span> element which has indicates a number of <span>'''value'''</span>s to simulate over. Every permutation of these values (mixed with all other variables) is an "instance", and each "instance" is run for the number of replicates defined above in the <span>'''random'''</span> tag.<br /><br />Conditional tags can also be added for population vs presence-absence models (<span>'''ifNotPopulationBased'''</span>). But one would better off using separate files at this stage...<br /><br />Another option for events, is the <span>'''flag'''</span> tag which are parameters to the commands that don't expect arguments.<br /><br />Additionally, these event commands also receive an input= option and an output= option that process the map specified by input and return a map with the name specified by output.<br /><br />For example, the above event corresponds to the two commands:<br /><br />r.dispersal.neighbour input=a output=b shape=186 radius=3000 -b<br />r.dispersal.neighbour input=a output=b shape=186 radius=2000 -b<br />

==== Analyses ====

<pre>
 &lt;analyses&gt;
 	&lt;analysis name="r.stats"&gt;
 		&lt;param name="input"&gt;
 			&lt;previousMap/&gt;
 		&lt;/param&gt;
 		&lt;flag name="c"/&gt;
 		&lt;flag name="n"/&gt;
 		&lt;output&gt;
 			&lt;file generate="true" ext=".dat" append="true" date="true"/&gt;
 		&lt;/output&gt;
 	&lt;/analysis&gt;
 &lt;/analyses&gt;
</pre>

Analyses can also be specified within the model, as well as being run later. Their format is similar to that of events, but also indicate an <span>'''output'''</span> tag that tells MDiG what to do with the output of the analysis. Sub nodes of <span>'''param'''</span> elements can also be <span>'''currentMap'''</span>, <span>'''previousMap'''</span>, and <span>'''initialMap'''</span> instead of <span>'''value'''</span> so that what that what the analysis examines can be specified (some analysis requires more than a single map - such trying to calculate the distance from initial points of a invasion to the current distribution).<br /><br />The <span>'''output'''</span> tag is has a sub node <span>'''file'''</span>, the optional text of which is the filename, and this has the parameters:<br />

* generate - if true, it generates a filename, the text of the <span>'''file'''</span> tag is used as a prefix is it exists.
* append - if true will append onto the end of the file (default: false)
* ext - specify the extension of the file created.
* date - append the interval/timestep to the file created before appending the output of the analysis command.

== Instances ==

The format also specifies how MDiG stores the results. Saving the names of each map, the associated timestep and instance, the associated analysis results, and the occupancy envelopes if they have been created.

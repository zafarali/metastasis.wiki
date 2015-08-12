`pipeline` offers a variety of generic options that can be used to quickly analyze outputs from the `cc3dtools` + CC3D simulation.

## How to run:
```
./pipeline <INPUT FOLDER> [<OUTPUT FOLDER>]
```
`<INPUT FOLDER>` contains the files stated in [Requirements](#requirements). The `<OUTPUT FOLDER>` is an optional location to save the output. If not provided, `pipeline` will attempt to create a subdirectory within the `<INPUT FOLDER>`. **(!) In both cases you must NOT include the trailing slashes.**

## Init

To initialize default `specs.txt` and `sampling.json` run:

```
./pipeline init <FOLDER>
```

This will copy the default `sampling.json` and `specs.txt` templates stored in `./pipeline_templates/` to the `<FOLDER>`. **(!) MAKE SURE TO AVOID THE TRAILING SLASH IN `<FOLDER>`**.


## Requirements

`<FOLDER_OF_SIMULATION>` must contain the following files:

1.  `division_events_*.csv`: outputs from division events
2. `finish_cells_*.csv`: the ending positions of the cells
3. `genomes_*.csv`: the genomes of the cells
4. `start_cells_*.csv`: the starting position of the cells
5. [`specs.txt`](#specstxt): a comma sperated file containing triples of specifications of what we want run during our pipeline
6. [optional] [`sampling.json`](#samplingjson) if `global,sample,1` is included in `specs.txt`, this file must be present. It contains sampling strategies of our pipeline.

To autocreate `specs.txt` and `sampling.json` see [`init`](#init)

## `specs.txt`

when the first element of the row is `global` these are global options that will be used to determine following:

1. `global,sample,1` - allows us to run the sampling analysis
2. `global,multilineage,1` - allows us to run multilineage analyses
3. `global,spatial_plot,1` - allows us to run space plots

when the first element corresponds to a global name, we can specify the second parameter to be an option for the function. When prefixed with `#` the line is ignored. Example of `specs.txt`
```
global,spatial_plot,1
spatial_plot,hide_numbers,1
global,multilineage,1
multilineage,color_by_initial,1
multilineage,color_by_branch,1
multilineage,save_all,1
#multilineage,to_newick,1
global,sample,1
```

### Available options

In addition to the `global` operations defined above, the following are exposed:

1. `spatial_plot,projection,X`, `X=2d or 3d`, sets the projection for our plots (by default it is `2d`)
2. `spatial_plot,hide_numbers,1', hides numbers from the spatial plot (default is `False`)
3. `multilineage,save_all,1`, saves the complete lineage tree for each root cell
3. `multilineage,color_by_branch,1`, colors the spatial plots by the depths of branches for the trees on each root cell
4. `multilineage,color_by_initial,1` colors the spatial plot by the initial ancestor

## `sampling.json`

This is a `json` file with one entry called `sampling_strategies` which holds an array of objects. The simplest file is:
```json
{
"sampling_strategies":[]
}
```

Each strategy has the following:
```json
{
"method": "circle|ellipse|rectangle|square|polygon",
"method_parameters": {} #parameters as defined by the above methods function calls in PostProcess.sample_*,
"save":[ "tumor_plot", "1D_plots", "2D_plots", "counter_pickles", "analysis_pickles" ],
"2D_methodology":["shells", "adjacent"]
}
```

##### `save`

1. `tumor_plot` : saves the sampling strategy overlayed on the tumor
2. `1D_plots`: saves the 1D allele frequency diagrams
3. `2D_plots`: saves the 2D comparative plots (must specify a `2D_methodology` for this to work)
4. `counter_pickles`: stores the pickles of the counters of each sampling strategy (used for further work in comparisons)
5. `analysis_pickles`: stores the pickles of the results of the 1D analysis

##### `2D_methodology`

1. `shells` : Shell method picks from the outer most two to the inner most two to compare
2. `adjacent`: this method picks the adjacent two clusters to compare


## Example file for `sampling.json`
```json
{
	"sampling_strategies":[
		{
			"method": "circle",
			"method_parameters":{
				"x":250,
				"y":25,
				"z":0,
				"theta":1.571,
				"step_size":50,
				"steps":10,
				"cluster_radius":25
				},
			"save":["tumor_plot", "1D_plots", "2D_plots", "counter_pickles", "analysis_pickles"],
			"2D_methodology": ["shells", "adjacent"]
		},
		{
			"method": "rectangle",
			"method_parameters":{
				"x":0,
				"y":0,
				"z":0,
				"theta":0,
				"step_size":25,
				"steps":20,
				"edge_lengths": [500, 25]
			},
			"save":["tumor_plot", "1D_plots", "2D_plots"],
			"2D_methodology": ["shells", "adjacent"]
		}
	]
}
```


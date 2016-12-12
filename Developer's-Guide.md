#Developer's Guide

The guide will take you through the process of developing a simple plugin from scratch using this [d3 example](http://bl.ocks.org/mbostock/3883245). The goal is to replicate this visualisation in OBIEE using OBIEE data.

![](https://cloud.githubusercontent.com/assets/4244838/7182426/1d084874-e449-11e4-9410-36a93aa77869.png)

##Developing a Simple Plugin

The Visual Plugin Pack is designed to work inside *and* outside of OBIEE. The reason for this is that developing plugin code against a running OBIEE installation requires you to stop and start the "rmvpp" deployment after every code change - this gets tedious very quickly. 

###Test Bench to the Rescue !

The Test Bench allows you to develop and preview your plugin locally on your laptop/PC. When you're happy with your plugin then you can zip it up and deploy to OBIEE. The Test Bench essentially mimics the behaviour of  OBIEE's Narrative view and the framework detects at runtime which environment it is running in.

####Getting Started with the Test Bench
 
Download and extract the [Latest Version](https://github.com/RittmanMead/Visual-Plugin-Pack-for-OBIEE/archive/master.zip) of the Visual Plugin Pack onto your laptop/PC and start an HTTP server

    $ unzip -q Visual-Plugin-Pack-for-OBIEE-master.zip
    $ cd Visual-Plugin-Pack-for-OBIEE-master
    $ python -m SimpleHTTPServer
    Serving HTTP on 0.0.0.0 port 8000 ...

 You should now be able to open the Test Bench page in your browser.
 
 [http://localhost:8000/rmvpp/test-bench.html](http://localhost:8000/rmvpp/test-bench.html) 
 
 The plugins will render as if they were inside OBIEE, the only difference is that they use developer defined test data. The Contents of the Prefix, Narrative and Postfix sections are populated by the framework and are shown for debugging purposes only.
 
![](https://cloud.githubusercontent.com/assets/4244838/7184744/b5a56708-e456-11e4-8b70-26862989ac79.png)

###Creating a New Plugin

Now that we have the Test Bench up and running it's time to create a new plugin.

Here are the required steps

1. Create folder structure and plugin files.
2. Add the files to the dependancy loader.
3. Perform basic plugin configuration
4. Define some test data
5. Create UI columns mapping inputs
6. Create UI configuration inputs
7. Write some visualisation code
8. Deploy

###Create the Folder Structure and Plugin Files

First let's create a new folder called "linegraph" under "rmvpp/plugins" and copy the template files into it. You can then rename these files to something sensible.

![](https://cloud.githubusercontent.com/assets/4244838/7185620/be35e668-e45b-11e4-81a7-2348ae6c122a.png)

###Add the Files to the Dependancy Loader.

Open up rmvpp/rmvpp.js in your favourite IDE and scroll to the bottom where you will see a "files" array. This array specifies all required files for the framework and their load order.

Add the "linegraph.js" and "linegraph.css" files to the array. This tells the framework to load these files at load level 3, which is currently the last level. Save and close the file

![](https://cloud.githubusercontent.com/assets/4244838/7186224/1ac9baf4-e460-11e4-8efe-170cc8c0bf52.png)

###Perform Basic Plugin Configuration

Open up "linegraph.js" in your IDE and populate the pluginName and pluginDescription variables. Prefix the pluginName with "rmvpp-", this is just a nameing convention and ensures that any DOM elements created don't clash with OBIEE elements

__IMPORTANT__: The pluginName needs to be in lowercase

![](https://cloud.githubusercontent.com/assets/4244838/7186603/d93aba18-e462-11e4-9d2a-ebf9ee2bbce8.png)

At this point if you go back to the Test Bench and refresh the page you should see "Line Graph" as an available plugin.

![](https://cloud.githubusercontent.com/assets/4244838/7186953/329e7fde-e465-11e4-91f5-180169c5cb9e.png)

It doesn't render anything at the moment, but it soon will !

##Create the necessary CSS

Open up linegraph.css and modify it to look like the following

![](https://cloud.githubusercontent.com/assets/4244838/7193403/08562ac8-e498-11e4-9ae0-6ddc0a6d1724.png)

It's important to prefix you css selectors with the name of your plugin, this is to prevent clashes between plugins.

###Define Some Test Data

Jump back to "linegraph.js" in your IDE.

A side effect of running the Visual Plugin Pack outside of OBIEE is that we have no data available to play with, this is where the testData array comes in handy. When running inside OBIEE the framework receives data as an array of arrays representing rows and columns, this is what we will now replicate with the testData array.

The visualisation we are creating requires two columns; a date and a value. The following testData array defines these as rows and columns.

![](https://cloud.githubusercontent.com/assets/4244838/7187340/bcd2a84a-e467-11e4-9806-8792ebfa0918.png)

###Create UI Column Mapping Inputs

We now need to start defining some UI form elements so we can configure the visualisation at runtime. There are two parts to this, Column Mapping UI Parameters and Configuration UI Parameters. Column Mapping Parameters create UI elements that allow you to map columns from the underlying analysis to the visualisation. Configuration
UI Parameters are used for creating any number of UI elements to control specific visualisation behaviour eg. Colour, width, height etc etc

First we'll define the column mapping parameters. For each column used in the visualisation you'll need to create an explicit mapping. These mappings are used by the framework to provide a array of objects to the visualisation - more on this soon.

For this visualisation we need to map an analysis column for the date and another for the value. Here is how we do this

__IMPORTANT__: The targetProperty value needs to be in lowercase

![](https://cloud.githubusercontent.com/assets/4244838/7188011/92b58e2e-e46c-11e4-80b6-20494d60d057.png)

If we now refresh the Test Bench page we can see that we have two new drop downs elements. Each drop down contains all columns from the analysis and allows you to pick and choose which ones are mapped to the visualisation. In the Test Bench the columns are named "Column 1..N", when running inside OBIEE the actual columns headers from the analysis are listed.

![](https://cloud.githubusercontent.com/assets/4244838/7189028/d95ff11e-e473-11e4-955d-456244ae0a74.png)

###Create UI Configuration Inputs

Next up is creating configuration parameters. This is where the power of the framework comes into play, you can define as many parameters as you need to control the behaviour of the visualisation. 

The framework currently supports the following UI input types for configuration parameters. 

* Text Boxes
* Drop Down Selection
* Check boxes
* Colour pickers

See here for the complete syntax of each input type.

For this visualisation we are going to create two configuration parameters, one to control the date format and another to control the colour of the line on the graph.

__IMPORTANT__: The targetProperty value needs to be in lowercase

![](https://cloud.githubusercontent.com/assets/4244838/7189893/194378d6-e47a-11e4-8c1c-0f10b5af5594.png)

If we now revisit the Test Bench page we can see our configuration inputs.

![](https://cloud.githubusercontent.com/assets/4244838/7190038/1a9dd946-e47b-11e4-9c2c-3987c4004f55.png)

###It's Time to Write Some Visualisation Code

Now that we have defined all our UI inputs, it's time to write some visualisation code. It's not within the scope of this document to discuss how the following D3 code operates, but it will serve us well as an example on how to use the parameter values provided by the framework's render function.

Each plugin has a render function as shown below. 

![](https://cloud.githubusercontent.com/assets/4244838/7191036/6b066f22-e482-11e4-8a85-cc9680a599b2.png)

The "render" function receives the following four parameters

* data
* columnNames
* config
* container

We can take a look at the values of these parameters using the javascript method "console.log" and your browser's built-in developer console.

Edit your render function to look like this:

![](https://cloud.githubusercontent.com/assets/4244838/7191476/cd261a1a-e485-11e4-83d2-364734d4f8a0.png)

Refresh the Test Bench page and open your browser's developer console, you'll see something similar to the following

![](https://cloud.githubusercontent.com/assets/4244838/7191434/5dbe6fc4-e485-11e4-9b82-eac65d203870.png)

Using these four parameters we can literately construct any Javascript visualisation we require. The following completed render function code is a copied/pasted/tweaked from this [d3 example](http://bl.ocks.org/mbostock/3883245)

Notice how each of 4 function parameters are used to control the visualisation

![](https://cloud.githubusercontent.com/assets/4244838/7193069/eb379e58-e493-11e4-97cd-7e303fb4f17d.png)

###Deploy to weblogic

Now that your plugin code is complete you can deploy it to an OBIEE installation. Please refer to the [Installation Guide](https://github.com/RittmanMead/Visual-Plugin-Pack-for-OBIEE/wiki/Installation Guide) on how to do this. If the Visual Plugin Pack is already deployed then simply stop, replace the rmvpp directory and restart the application from within the Weblogic Administration Console. You may also need to refresh your browser to see the changes.

Here are the final results

![](https://cloud.githubusercontent.com/assets/4244838/7193848/fd2897e8-e49d-11e4-94b0-6bd4f7f8cf12.png)

Notice how the "Date Format" parameter has been modified to match the analysis date format

![](https://cloud.githubusercontent.com/assets/4244838/7193847/fd2769d6-e49d-11e4-9e5f-448bbac8a32b.png)

![](https://cloud.githubusercontent.com/assets/4244838/7193849/fd2d2614-e49d-11e4-9520-1aa9bbff05ec.png)

###Fancy a challenge ?

Take this existing example as it is now (it's part of the Visual Plugin Pack) and enhance it to allow the width and height to be manipulated via the UI.

# Reference

##The Dependancy Loader

The Visual Plugin Pack framework allows the developer to define the specific order in which Javascript and supporting files are loaded.

Currently there are 3 load levels in use, this can grow to any number of load levels required without any code changes. Files defined at load level 1 are asynchronously loaded first, once they are all loaded then files at load level 2 are asynchronously loaded etc etc. But placing files at the correct load level you can be sure that all dependancies are satisfied when the Visual Plugin Pack is instantiated.

Typically you would load top level Javascript Libraries (jQuery, D3 etc) at load level 1 and any library plugins at load level 2. Custom Visual Plugin Pack code is then loaded at load level 3. As a general rule, files loaded at levels 1 & 2 belong in the "dependancies" folder of the framework directory structure.

![](https://cloud.githubusercontent.com/assets/4244838/7194071/f5b554a8-e4a0-11e4-9504-5c82cee3ccc7.png)


##UI Configuration Inputs

The Visual Plugin Pack framework supports a cast of four UI inputs that can be used to control visualisations. Here is a complete reference of their usage.

* The Text Box
* The Drop Down
* The Check Box
* The Colour Picker

Each input type shares 4 common properties, "targetProperty", "label", "inputType" and "inputOptions"

| Property  Name  |      Description      |  
|----------|:-------------|
| targetProperty |  Defines the name of the property assigned to the "config" object |
| label | Defines the label text for the input. |
| inputType | Defines what kind of input type to render.  | 
| inputOptions | Defines specific behaviour for the "inputType | 

The "inputOptions" property is specific to each inputType


###The Text Box

The Text Box allows for any alphanumeric value to be added as an input parameter. It has one "inputOptions" property, "defaultValue", that specifies the default value for the parameter.

![](https://cloud.githubusercontent.com/assets/4244838/7195203/c40c8382-e4b3-11e4-9cd2-6fc9e7862500.png)

#####Text Box

        { 
            "targetProperty":"width", 
            "label":"Width",
            "inputType":"textbox",
            "inputOptions": {               
                "defaultValue": "500"             
            }
        }

####Example Usage Within a Plugin#

    $(this).css('width', width);

###The Drop Down

The Drop Down allows for singular or multiple values to be selected from a programmable list. It has three "inputOptions" properties, "multiSelect", "values" and "defaultSelection".

* The "multiSelect" property determines whether it's possible to select multiple values from the drop down list or not. If set to true then the returned property in the config object will be an array of values, if false it will be a single scalar value.
* The "Values" property determines the values shown in the drop down list. __The value of this property can be a static array or a function that returns an array - this allows you to create dynamic selection lists__
* The "defaultSelection" property defines which "values" are selected by default. The value for this property should equal a valid index in the "values" array. In the case of multiSelect=true then this value needs to be an array of indexes valid for the "values" array.

####Single Selection Drop Down with a Static "values" array

![](https://cloud.githubusercontent.com/assets/4244838/7195140/a862e15e-e4b2-11e4-8e19-819c38208844.png)

#####Example Code

        {
            "targetProperty": "colour",
            "label": "Select 1 of 3 colours",
            "inputType": "dropdown",
            "inputOptions": {
                "multiSelect": false,
                "values": ["red", "green", "blue ] // static array
                ],
                "defaultSelection": 2 // green
            }
        }
        
#####Example Usage Within a Plugin

    $(this).css('color', config.colour);
        
####Multiple Selection Drop Down with a Dynamic "values" array

![](https://cloud.githubusercontent.com/assets/4244838/7195185/63b412ca-e4b3-11e4-8358-9fa8b00f12a0.png)

#####Example Code
        {
            "targetProperty": "highlight_column",
            "label": "Highlight Columns",
            "inputType": "dropdown",
            "inputOptions": {
                "multiSelect": true,
                "values": function() {
                    return rmvpp.getColumnNames()
                },
                "defaultSelection": [1,2,3]
            }
        }
        
#####Example Usage Within a Plugin

Example 1

    config.highlight_column[0]
    config.highlight_column[1]
    config.highlight_column[2]
    
Example 2
    
    for ( var col in config.highlight_column )	{
    	console.log(config.highlight_column[col])
    }
        
###The Check Box

The Check box provides a simple on/off input type. It has one "inputOptions" property, "checked", that specifies whether it is checked by default. Returns true or false within the config object

![](https://cloud.githubusercontent.com/assets/4244838/7195142/a8657202-e4b2-11e4-9234-0a31ca8dfce5.png)

####Example Code

        {
            "targetProperty": "make_more_awesome",
            "label": "Maximise Awesomeness",
            "inputType": "checkbox",
            "inputOptions": {
                "checked": false
            }
        }

####Example Usage Within a Plugin

    if (config.make_more_awesome)	{
    	// do awesomeness 
    }

###The Colour Picker

![](https://cloud.githubusercontent.com/assets/4244838/7195162/edea8cf4-e4b2-11e4-8a1e-184616fbada6.png)

The Colour Picker provides a convenient method to assign any colour to the elements of your visualisation. It has one "inputOptions" property, "defaultValue", that specifies the default colour for the parameter.

####Example Code

        { 
            "targetProperty":"colour", 
            "label":"Colour",
            "inputType":"colorpicker",
            "inputOptions": {               
                "defaultValue": "#EEEFFF"             
            }
        }

####Example Plugin Usage   

    $(this).css('color', config.colour);





Welcome to the Openfido-client wiki!

Here we will begin to gather all pertinent information on the development and implementation of the Openfido client. As things change, are added, removed, or updated, this wiki should also be appropriately updated to reflect these changes and ensure consistent and easy use of the application.

# Primary Use Cases

## Import data processing pipelines

This field will be updated with specifics as development progresses. Current understanding is that requisite docker images and code is pulled from a selected repository and utilized to run the pipeline and process the data. Repository selection is done when add-pipeline is selected, after navigating to the pipelines tab from the left-hand menu. Data can be input manually, or through an automated fill based on a repository's ```manifest.json``` file (more on that later) and adding a ```Pipeline status:``` badge to your repository's readme.

## Upload configuration files

Different pipelines have different configuration and data file requirements in order to run properly. If you already know what is needed and have the files saved and on-hand, when you select a pipeline and then select start-a-run, you can drag and drop the files for upload into the pipeline. If you do not know what the pipeline needs, but the pipeline has a properly completed ```manifest.json``` file, a variety of forms will be generated based on the instructions from the manifest. You can then manually fill the required forms to generate designated ```.csv```, ```.json```, and ```.rc``` files. If the description field has been properly added, you can also click the question mark to get a quick description of the field and what it is intended to have.

## How to Configure The manifest.json file

First, you can simply create a file in your pipeline's repository called ```manifest.json```. 

This file can enable autofill options for selecting your pipeline, if publicly available on github, and can also enable automatic generation of configuration forms for the pipeline, enabling a quick and easy reference to ensure proper use of the pipeline and that all required data is provided. 

The structure of the manifest file is important to follow. For a complete example, go to the bottom of this section.

### The basic structure
```
{
  "docker" : "debian:11",
  "git" : "https://github.com/openfido/feature-testing.git",
  "branch" : "main",
  "script" : "openfido.sh",
  etc...
}
```

This is the minimum core structure needed to enable complete autofill in the add-pipeline tab of the openfido client. Support will shortly be added to include/prioritize "name" and "description" fields provided in the manifest file, over utilizing the base fields provided by the repository. By properly adding these fields, and by including ```Pipeline status:``` in your public openfido repository's readme, the openfido client will be able to detect your repository and be able to import the provided pipeline data, ensuring easy and consistent addition of your pipeline.

![](https://github.com/slacgismo/openfido-client/blob/bugfix/comma-branch/wiki/add-pipeline.gif) 

### The manual
```
{
  ...etc,
  "manual": {
    "config": "csv",
    "loadshapes": "csv",
    "gridlabd": "rc",
    "etc": "json"
  }, 
  ...etc
}
```

The "manual" property in your ```manifest.json``` file is important in enabling automatic form generation when you are looking to start a new run in the openfido client. This property tells the client what additional properties to look for in the manifest file, and it tells the client what kind of files to generate from the form. Current supported filetypes are ```.csv```, ```.rc```, and basic ```.json``` files. Support may be added later for json files containing nested object trees. Current supported json usage is for a 'dictionary of lists' format with only the surface-level properties used.

![](https://github.com/slacgismo/openfido-client/blob/bugfix/comma-branch/wiki/pipeline-form.gif)

### Configuring a csv file

```
{
  ...etc
  "config" : {
    "VERBOSE":{
      "input_type": "boolean",
      "description": "Enables verbose output.",
      "default": "true",
      "prompt": "wordly"
    },
    "Input":{
      "input_type": "title"
    },
    "WORKDIR":{
      "input_type": "str",
      "description": "Specifies the working directory.",
      "default": "/tmp"
    },
    "INPUT_CSV":{
      "input_type": "str required",
      "description": "Specifies AMI input data file (REQUIRED).",
      "default": ""
    },
    "Analysis":{
      "input_type": "title"
    },
    "RESAMPLE":{
      "input_type": "str optional",
      "description": "Specifies resample method to use. Valid methods include all DataFrame aggregators.",
      "default": ""
    },
    "GROUP_COUNT":{
      "input_type": "int required",
      "description": "Grouping count. Must be a positive number (REQUIRED).",
      "default": "0"
    },
    "Outputs":{
      "input_type": "title"
    },
    "LOADSHAPES_CSV":{
      "input_type": "str",
      "description": "Specifies the loadshape file to generate.",
      "default": "loadshapes.csv"
    },
    "LOAD_SCALE":{
      "input_type": "float",
      "description": "Specifies the scaling of the schedule data to load (e.g., 1kVA=1000VA)",
      "default": "1000"
    }
  },
  ...etc
}
```

If you designated "config" in one of your manual properties, the openfido client will then look for and generate a form based on the "config" property located on the surface of the manifest.json file. The client builds all forms in **DIRECT** order, from top to bottom. **DO NOT** use numbers for the fields, as they do not follow the same pattern and can create their fields out-of-order. Each key within the config property is also the default field-name when the form is generated, unless a "prompt" field is included to overwrite using the key for the field name. 

The "description" key, if included, will generate a tooltip that can be displayed by clicking the question-mark to the right of each form field. If left empty, an empty tooltip will be generated instead. 

The "default" key, if included, will generate a default value in the form field. It is particularly useful if certain settings are consistently used, and can easily be deleted on the form if a different value is to be used for a particular run. 

The "prompt" key, if included, is used for displaying a custom field-name. The default field-name is the property name. The property name needs to match the expected input name from the CSV. Using prompt will not change the generated CSV file, and is only for updating the display on the generated form. 

The "input_type" field is required, as it designates what kind of input to expect for a given field, and can be used to enforce field validation (once implemented).
Valid entries for "input_type" are:

```
{
'boolean'          ===> Generates a checkable field, where checked is true and unchecked is false. 
'str'              ===> Generates a field that takes any string as input.
'str optional'     ===> For use in optional fields. Can be helpful for maintaining the manifest file, with no special effects.
'str required'     ===> Will enforce using the field, and highlights the field if left empty.
'float'            ===> Generates a field that takes only integers as inputs.
'int'              ===> Generates a field that takes only integers as inputs.
'int optional'     ===> For use in optional fields. Can be helpful for maintaining the manifest file, with no special effects.
'int required'     ===> Will enforce using the field, and highlights the field if left empty. The field only accepts number inputs.
'enum'             ===> Generates a select-one field which will always have a value
'set'              ===> Generates a multi-select field, where you can select all values which apply
'upload'           ===> Generates a direct upload field,  which can set the name manually, or update the name based on the uploaded file(s).
'upload required'  ===> Will enforce using the field, and highlights the field if left empty. 
'title'            ===> Generates a title field
}
```

**float** and **int** are interchangeable. 'float' is currently included due to heavy use of python in a variety of projects, but means the same thing as 'int' in JavaScript. 

### Configuring a rc file

```
{
  ...etc
  "gridlabd": {
    "COMMAND_1":{
      "description": "Adds the -D command",
      "default": "-D csv_load_options=\"-f config\""
    }
    },
  ...etc
}
```

The ```.rc``` field is very simple and easy to configure, as a rc file is simply a specific kind of text file that contains an ordered list of single-line commands. "input_type" is unnecessary as all inputs will be text fields. Simply order the fields in the order you want the commands executed, from top to bottom, and it will generate a file in that same order. 

### Configuring a JSON file

```
{
    ...etc
    "etc": {
      "Json": {
        "input_type": "arr",
        "default": "item 1, item 2, item 3",
        "prompt": "hmm"
      },
      "application": {
        "input_type": "str",
        "default": "openfido"
      },
      "version": {
        "input_type": "int",
        "default": 0
      },
      "valid": {
        "input_type": "boolean",
        "default": true
      },
      "inputs": {
        "input_type": "int",
        "default": -1
      }
    }
}
```

Current JSON support is for surface-level keys in a 'dictionary of lists' style. It operates similarly to the csv form, with a couple key distinctions.

First, it actively preserves the input-type. For example, a boolean input of true retains its type as a boolean, without any additional work needing to be done.

Second, it can accept an array as an "input_type". Assigning "arr" to the "input_type" property will generate a text field that will split items into array indexes based on comma separation. For example, "item 1, item 2, item 3" will produce ["item 1", ""item 2, "item 3"]. See the complete example below.

### Complete manifest.json Example
```
{
  "name" : "Feature Test",
  "description" : "Feature testing faked pipeline",
  "docker" : "debian:11",
  "git" : "https://github.com/openfido/feature-testing.git",
  "branch" : "main",
  "script" : "openfido.sh",
  "manual": {
    "config": "csv",
    "loadshapes": "csv",
    "gridlabd": "rc",
    "etc": "json"
  }, 
  "config" : {
    "VERBOSE":{
      "input_type": "boolean",
      "description": "Enables verbose output.",
      "default": "true",
      "prompt": "wordly"
    },
    "Input":{
      "input_type": "title"
    },
    "WORKDIR":{
      "input_type": "str",
      "description": "Specifies the working directory.",
      "default": "/tmp"
    },
    "INPUT_CSV":{
      "input_type": "str required",
      "description": "Specifies AMI input data file (REQUIRED).",
      "default": ""
    },
    "DATETIME_FORMAT":{
      "input_type": "str",
      "description": "Specifies the input date/time format.",
      "default": "%Y-%m-%d %H:%M:%S"
    },
    "Analysis":{
      "input_type": "title"
    },
    "FILL_METHOD":{
      "input_type": "str optional",
      "description": "Specifies the fill method for missing data. Valid values are 'bfill', 'backfill', 'pad', 'ffill'.",
      "default": ""
    },
    "RESAMPLE":{
      "input_type": "str optional",
      "description": "Specifies resample method to use. Valid methods include all DataFrame aggregators.",
      "default": ""
    },
    "AGGREGATION":{
      "input_type": "str",
      "description": "Group aggregation method. Valid methods include all DataFrame aggregators.",
      "default": "median"
    },
    "GROUP_COUNT":{
      "input_type": "int required",
      "description": "Grouping count. Must be a positive number (REQUIRED).",
      "default": "0"
    },
    "Outputs":{
      "input_type": "title"
    },
    "PNG_FIGSIZE":{
      "input_type": "str",
      "description": "Specifies the output PNG image size (in inches)",
      "default": "10x7"
    },
    "PNG_FONTSIZE":{
      "input_type": "str",
      "description": "Specifies the output PNG image font size (in points)",
      "default": "14" 
    },
    "GridLAB-D":{
      "input_type": "title"
    },
    "LOAD_SCALE":{
      "input_type": "float",
      "description": "Specifies the scaling of the schedule data to load (e.g., 1kVA=1000VA)",
      "default": "1000"
    },
    "ENUM_TEST":{
      "input_type": "enum",
      "description": "tests whether enum works",
      "default": "works",
      "choices": "tests, whether, enum, works"
    },
    "SET_TEST":{
      "input_type": "set",
      "description": "tests whether set works",
      "default": "whether, set",
      "choices": "tests, whether, set, works"
    }
  },
  "loadshapes": {
    "DATA_1":{
      "input_type": "str",
      "description": "Specifies the output GLM schedule model fragment.",
      "default": ""
    },
    "DATA_2":{
      "input_type": "float",
      "description": "Specifies the scaling of the schedule data to load (e.g., 1kVA=1000VA)",
      "default": "1000",
      "prompt": "promptly"
    },
    "UPLOAD_1":{
      "input_type": "upload",
      "description": "might be able to upload",
      "default": "upload.csv",
      "prompt": "testing upload one",
      "upload_max": 1
    },
    "UPLOAD_SPACE":{
      "input_type": "upload",
      "description": "might be able to upload",
      "default": "upload.csv",
      "prompt": "testing upload space",
      "space_delimited": true
    },
    "UPLOAD_COMMA_3":{
      "input_type": "upload",
      "description": "might be able to upload",
      "default": "upload.csv",
      "prompt": "testing upload comma 3",
      "upload_max": 3,
      "space_delimited": false
    }
  },
  "gridlabd": {
    "COMMAND_1":{
      "description": "Adds the -D command",
      "default": "-D csv_load_options=\"-f config\""
    },
    "CONFIG":{
      "description": "Adds the config file requirement",
      "default": "config.csv"
    },
    "UPLOAD_1":{
      "description": "Requires the clock.glm file",
      "default": "clock.glm"
    },
    "UPLOAD_2":{
      "description": "Another way of requiring multiple files in one field",
      "default": "weather.glm test_R1-12.47-1.glm"
    },
    "DATA_1":{
      "description": "Adds the other -D command",
      "default": "-D minimum_timestep=3600",
      "prompt": "promptly"
    }
    },
    "etc": {
      "Json": {
        "input_type": "arr",
        "default": "item 1, item 2, item 3",
        "prompt": "hmm"
      },
      "application": {
        "input_type": "str",
        "default": "openfido"
      },
      "version": {
        "input_type": "int",
        "default": 0
      },
      "tooltype": {
        "input_type": "str",
        "default": "pipeline"
      },
      "valid": {
        "input_type": "boolean",
        "default": true
      },
      "inputs": {
        "input_type": "int",
        "default": -1
      },
      "outputs": {
        "input_type": "int",
        "default": 0
      }
    }
}
```
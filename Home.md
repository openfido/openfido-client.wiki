Welcome to the Openfido-client wiki!

Here we will begin to gather all pertinent information on the development and implementation of the Openfido client. As things change, are added, removed, or updated, this wiki should also be appropriately updated to reflect these changes and ensure consistent and easy use of the application.

# Primary Use Cases

## Import data processing pipelines

This field will be updated with specifics as development progresses. Current understanding is that requisite docker images and code is pulled from a selected repository and utilized to run the pipeline and process the data. Repository selection is done when add-pipeline is selected, after navigating to the pipelines tab from the left-hand menu. Data can be input manually, or through an automated fill based on a repository's ```manifest.json``` file (more on that later) and adding a ```Pipeline status:``` badge to your repository's readme.

## Upload configuration files

Different pipelines have different configuration and data file requirements in order to run properly. If you already know what is needed and have the files saved and on-hand, when you select a pipeline and then select start-a-run, you can drag and drop the files for upload into the pipeline. If you do not know what the pipeline needs, but the pipeline has a properly completed ```manifest.json``` file, a variety of forms will be generated based on the instructions from the manifest. You can then manually fill the required forms to generate designated ```.csv```, ```.json```, and ```.rc``` files. If the description field has been properly added, you can also click the question mark to get a quick description of the field and what it is intended to have.

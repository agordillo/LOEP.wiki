# How to install a LOEP plugin

## 1. Download

First off, we need to download the plugin. A LOEP plugin is expected to be provided as a ZIP file with a folder inside it with the same name as the plugin. For instance, the "loep_stars_private" LOEP plugin can be downloaded [here](https://github.com/agordillo/LOEP/blob/master/extras/loep_stars_private.zip).  

## 2. Extract the ZIP file

We need to extract the ZIP file and move the extracted folder to the /loep_plugins/ folder of the LOEP application.  
For a LOEP production instance, the folder should be moved to a folder named "private_plugins" placed at the shared path. Then, the plugin should be added in the _ private_plugins_ key of the corresponding deploy xml file. 


## 3. Enable the plugin

We need to enable the plugin in the [application_config.yml file](https://github.com/agordillo/LOEP/wiki/Setting-up-a-LOEP-instance:-The-application_config.yml-file). Basically, we need to add the name of the plugin to the _plugins_ key.  
If we want new evaluation models or metrics provided by the plugin to be enabled, we need to enable them in the [application_config.yml file](https://github.com/agordillo/LOEP/wiki/Setting-up-a-LOEP-instance:-The-application_config.yml-file) as well.  


## 4. Install plugin

Typically, plugins provide a task for populating the database with all required data. We must execute this task if provided:  
```bash
bundle exec rake pluginName:install
```


## 5. Reload

Finally, we need to reload the web server to start working with the new plugin.  

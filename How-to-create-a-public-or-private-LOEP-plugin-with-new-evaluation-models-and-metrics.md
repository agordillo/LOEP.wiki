# How to create a public or private LOEP plugin with new evaluation models and metrics

 1. <a href="#loep_plugins">Which is a LOEP plugin?</a> 
 2. <a href="#create_plugin">How to create a LOEP plugin</a>
 3. <a href="#plugin_new_models_metrics">How to add new evaluation models and metrics to a LOEP plugin</a>

**********************************************************************
  
## <a name="loep_plugins">Which is a LOEP plugin?</a>

LOEP plugins allow to extend LOEP with new features as well as to override original features. These plugins are defined as Rails engines. You can check [this guide](http://guides.rubyonrails.org/engines.html) for further information on Rails engines. LOEP plugins can be public or private. Thereby, it's possible to add private features (e.g. support for a private evaluation model) to the open source LOEP system by using plugins. A LOEP plugin can be packaged in a single ZIP file, which can be used for its distribution. <a href="#create_plugin">Next section</a> explains how to create a plugin for LOEP.    
A common reason to create a LOEP plugin is to provide new evaluations models and/or metrics. <a href="#plugin_new_models_metrics">Section 3</a> explains how to do that. 


## <a name="create_plugin">How to create a LOEP plugin</a>

The first step to create a LOEP plugin is to execute the following command in the root path of the LOEP application:  

```bash
rails plugin new pluginName --full
```  
This will create a folder called _pluginName_ in the root path of the LOEP application which should be moved to the loep_plugins folder as follows:

```bash
mv pluginName loep_plugins/
```  
Then, we need to add the plugin to the [application_config.yml file](https://github.com/agordillo/LOEP/wiki/Setting-up-a-LOEP-instance:-The-application_config.yml-file) in order to enable it. For that, we should add _pluginName_ to the array specified in the _plugins_ key.  
&nbsp;  
By default, the created plugin located at /loep_plugins/pluginName will not be uploaded to the public repository so it will remain private. If you want to make the plugin public, you can add an exception in the .gitignore file as follows:
```bash
!loep_plugins/pluginName
```  
In order to deploy a private plugin to a LOEP instance, such a plugin should be specified in the _private_plugins_ key of the corresponding deploy xml file.  

Finally, you can specify different settings for the plugin in the following files located at /loep_plugins/_pluginName_: README.rdoc and _pluginName_.gemspec. By default a file called MIT-LICENSE is created at the root of the plugin path. You are free to remove such a file and specify the license you want in the README.rdoc file. If you remove the MIT-LICENSE file, remove also the reference to the file included in the _pluginName_.gemspec file.  
&nbsp;   
  
## <a name="plugin_new_models_metrics">How to add new evaluation models and metrics to a LOEP plugin</a>

As explained in other sections of the wiki, LOEP allows to define new [evaluation models](https://github.com/agordillo/LOEP/wiki/How-to-add-a-new-evaluation-model) as well as [metrics](https://github.com/agordillo/LOEP/wiki/How-to-add-a-new-metric). Instead of defining these models or metrics in the core system, it is possible to define them as plugins. This approach can be useful in some situations, for instance, for adding support to private evaluation models and metrics, or to provide a set of evaluation models and metrics packaged in a single ZIP file. This guide explains how to create a plugin and define in it an evaluation model and a metric.  

After creating a plugin following the <a href="#create_plugin">previous instructions</a>, it is possible to create evaluation models and metrics for the plugin with the tasks _generate:evmethod_ and _generate:metric_ as indicated in the sections [How to add a new evaluation model](https://github.com/agordillo/LOEP/wiki/How-to-add-a-new-evaluation-model) and [How to add a new metric](https://github.com/agordillo/LOEP/wiki/How-to-add-a-new-metric), but adding an extra parameter indicating the name of the plugin.  

Thereby, in order to create a new evaluation model, instead of using:  
```bash
bundle exec rake generate:evmethod["modelName","multiple","automatic","moduleName"]
```  
as indicated in the [How to add a new evaluation model](https://github.com/agordillo/LOEP/wiki/How-to-add-a-new-evaluation-model) section, we should use:  
```bash
bundle exec rake generate:evmethod["modelName","multiple","automatic","moduleName","pluginName"]
```   
For instance, to create an evaluation model called "Starp" in a plugin termed "loep_stars_private" the following  command should be executed:  
```bash
bundle exec rake generate:evmethod["Starp","false","false",,"loep_stars_private"]
``` 

Similarly, in order to create a new metric, instead of using:  
```bash
bundle exec rake generate:metric["metricName","evModelNames","moduleName"]
```  
as indicated in the [How to add a new metric](https://github.com/agordillo/LOEP/wiki/How-to-add-a-new-metric) section, we should use:  
```bash
bundle exec rake generate:metric["metricName","evModelNames","moduleName","pluginName"]
```   
For instance, to create a metric called "Starp Metric" in a plugin termed "loep_stars_private" the following  command should be executed:  
```bash
bundle exec rake generate:metric["Starp Metric","Starp",,"loep_stars_private"]
``` 
Finally, in order to use the new evaluation model and metric created, they should be enabled in the [application_config.yml file](https://github.com/agordillo/LOEP/wiki/Setting-up-a-LOEP-instance:-The-application_config.yml-file): "Starp" should be added to the _evmethods_ key and "Starp Metric" should be added to the _metrics_ key.  

The evaluation models and metrics can be customized as indicated in the sections [How to add a new evaluation model](https://github.com/agordillo/LOEP/wiki/How-to-add-a-new-evaluation-model) and [How to add a new metric](https://github.com/agordillo/LOEP/wiki/How-to-add-a-new-metric). A full example of a plugin that provides a new evaluation model and a metric is provided [here](https://github.com/agordillo/LOEP/tree/master/loep_plugins/loep_stars). A private version of this same plugin provided as a single ZIP file is provided at [/extras/loep_stars_private.zip](https://github.com/agordillo/LOEP/blob/master/extras/loep_stars_private.zip).  

To allow the plugin to be succesfully installed in new LOEP instances, a task named _pluginName:install_ should be provided in order to populate the database with all required data. For example, in the case of a plugin that provides a new evaluation model and a new metric, this task should create the database instances for both the model and the metric. An example of this kind of tasks can be found [here](https://github.com/agordillo/LOEP/blob/master/loep_plugins/loep_stars/lib/tasks/loep_stars_tasks.rake).


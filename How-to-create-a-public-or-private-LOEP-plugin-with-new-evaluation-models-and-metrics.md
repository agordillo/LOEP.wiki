# How to create a public or private LOEP plugin with new evaluation models and metrics

 1. <a href="#create_plugin">How to create a LOEP plugin</a>
 2. <a href="#plugin_new_models_metrics">How to add new evaluation models and metrics to a LOEP plugin</a>

**********************************************************************


## <a name="create_plugin">How to create a LOEP plugin</a>

The first step to create a LOEP plugin is execute the following command in the root path of the LOEP application:  

```bash
rails plugin new pluginName --full
```  
This will create a folder called _pluginName_ in the root path of the LOEP application which should be moved to the loep_plugins folder as follows:

```bash
mv pluginName loep_plugins/
```  
Then, we need to add the plugin to the [application_config.yml file](https://github.com/agordillo/LOEP/wiki/Setting-up-a-LOEP-instance:-The-application_config.yml-file) in order to enable it. For that, we should add _pluginName_ to the array specified in the _plugins_ key.

After that, we need to execute the following command:  
```bash
bundle install
```  
By default, the created plugin located at /loep_plugins/_pluginName_ will not be uploaded to the public repository so it will remain private. If you want to make the plugin public, you can add an exception in the .gitignore file as follows: 
```bash
!loep_plugins/pluginName
```  
Finally, you can specify different settings for the plugin in the following files located at /loep_plugins/_pluginName_: README.rdoc and _pluginName_.gemspec. By default a file called MIT-LICENSE is created at the root of the plugin path. You are free to remove such a file and specify the license you want in the README.rdoc file. If you remove the MIT-LICENSE file, remove also the reference to the file included in the _pluginName_.gemspec file.  
&nbsp;  
LOEP plugins can be used to provide new evaluations models and/or metrics. <a href="#plugin_new_models_metrics">Next section</a> explains how to do that. Besides, since LOEP plugins are Rails engines, they can be used to provide new features or to override original features. You can check [this guide](http://guides.rubyonrails.org/engines.html) for further information.  

##    
  
## <a name="plugin_new_models_metrics">How to add new evaluation models and metrics to a LOEP plugin</a>

As explained in other sections of the wiki, LOEP allows to define new [evaluation models](https://github.com/agordillo/LOEP/wiki/How-to-add-a-new-evaluation-model) as well as [metrics](https://github.com/agordillo/LOEP/wiki/How-to-add-a-new-metric). Instead of defining these models or metrics in the core system, it is possible to define them as plugins. This approach can be useful in some situations, for instance, for adding support to private evaluation models and metrics, or to provide a set of evaluation models and metrics packaged in a single ZIP file.



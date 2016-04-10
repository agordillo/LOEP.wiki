# How to add a new metric

 1. <a href="#add">Adding a new metric</a>
    1. <a href="#add_generate">Generate the metric</a>
    2. <a href="#add_customize">Customize the metric class</a>
    3. <a href="#add_enable">Enable and configure the new metric</a>

**********************************************************************


## <a name="add">Adding a new metric</a>

### <a name="add_generate">1. Generate the metric</a>  

The first step to add a new metric is execute the following task:  

```bash
bundle exec rake generate:metric["metricName","evMethodNames","moduleName"]
```  
Specifying the following parameters:  

| Param         | Description |
|:-------------:|:-------------|
| _metricName_    | The name of the metric. It can be any alphanumeric string. Mandatory. |
| _evMethodNames_    | The names of the evaluation methods (separated by commas) of the metric. Usually one method needs to be specified, but metrics based on several evaluation models are also allowed. Mandatory. |
| _moduleName_    | This param is optional. Allows to specify the name of the internal Rails class that will handle the metric. By default is obtained based on the _metricName_ param.  |

Thereby, if we want to add a new metric called "My SUS Score" that is based on the SUS evaluation model, we should execute the following:  

```bash
bundle exec rake generate:metric["My SUS Score","SUS"]
``` 

The output of the task should be something like this:  

```bash
Generating new metric
The model was created in /home/user/workspace/LOEP/app/models/metrics/my_sus_score.rb
The metric was succesfully generated
{"created_at":"2016-04-10T16:49:36Z","id":18,"name":"My SUS Score","updated_at":"2016-04-10T16:49:36Z"}
``` 

### <a name="add_customize">2. Customize the metric class</a>
After executing the _generate:metric_ task a new file corresponding to the metric class is automatically generated in the _app/models/metrics_ folder.  

For instance, after executing _bundle exec rake generate:metric["My SUS Score","SUS"]_ the following file is automatically generated:  

```bash
app/models/metrics/my_sus_score.rb
``` 

Next we need to customize this file (i.e. the metric class). The default content of the file (app/models/metrics/my_sus_score.rb in the example of this guide) should be something like this:  

```bash
# encoding: utf-8

class Metrics::My_sus_score < Metric
  #this is for Metrics with type=My_sus_score
  #Override methods here

  def self.getLoScore(evData)
  end
end
```

These are all the mandatory methods that the module needs to work on the LOEP platform:  


| Method         | Description |
|:-------------:|:-------------|
| _self.getLoScore(evData)_    | It receives as a parameter all the evaluation data for a Learning Object and should return the score for that Learning Object based on the evaluation data according to the metric.  | 


### <a name="add_enable">3. Enable and configure the new metric</a> 
Finally, we need to enable the new metric in the _config/application_config.yml_ file. Check the [Setting up a LOEP instance: The application_config.yml file page](https://github.com/agordillo/LOEP/wiki/Setting-up-a-LOEP-instance:-The-application_config.yml-file) for more details about this file.  

If the name of the metric is "My SUS Score", we should add this name to the _"metrics"_ key in the following way:  

```xml
#Copy this file to application_config.yml
#Configure here all the variables of your LOEP instance.

development:
  domain: "localhost:8080"
  [...]
  metrics: ["LORI Arithmetic Mean","LORI WAM CW",...,"My SUS Score"]
  [...]
```  



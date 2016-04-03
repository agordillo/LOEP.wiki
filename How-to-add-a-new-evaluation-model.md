# How to add a new evaluation model

 1. <a href="#add">Adding a new evaluation model</a>
 2. <a href="#customization">Customization options</a>

**********************************************************************


## <a name="add">Adding a new evaluation model</a>

### 1. Generate the evaluation model  

The first step to add a new evaluation model is execute the following task:  

```bash
bundle exec rake generate:evmethod["methodName","multiple","automatic","moduleName"]
```  
Specifying the following parameters:  

| Param         | Description |
|:-------------:|:-------------|
| _methodName_    | The name of the evaluation model. It can be any alphanumeric string. Mandatory. If the name has an irregular plural (e.g. ends with a 's') it is also necessary to <a href="#inflection_rule">create an inflection rule</a>. |
| _multiple_    | If "true" the model will accept several evaluations of the same Learning Object from a single user. Otherwise, a user will be able to evaluate a Learning Object only once. Default value is "false".  |
| _automatic_    | Set this param to "true" to indicate that the model does not require human intervention and that can perform the quality evauations in an automatic way. Default value is "false".  |
| _moduleName_    | This param is optional. Allows to specify the name of the internal Rails class that will handle the evaluations of the model. By default is obtained based on the _methodName_ param.  |

Thereby, if we want to add a new evaluation model called "SUS" that only allows one evaluation per user and that is not automatic, we should <a href="#inflection_rule">add an inflection rule</a> and execute the following:  

```bash
bundle exec rake generate:evmethod["SUS","false","false"]
``` 
or simply
```bash
bundle exec rake generate:evmethod["SUS"]
``` 

The output of the task should be something like this:  

```bash
Generating new evaluation method
The model was created in /home/user/workspace/LOEP/app/models/evaluations/sus.rb
The controller was created in /home/user/workspace/LOEP/app/controllers/evaluations/suses_controller.rb
The evaluation method was succesfully generated
{"allow_multiple_evaluations":false,"automatic":false,"id":24,"module":"Evaluations::Sus","name":"SUS"}
``` 


#### <a name="inflection_rule">Create an inflection rule</a>
If the name of the evaluation model we want to add has an irregular plural (e.g. ends with a 's') we need to add a new inflection rule in the 'config/initializers/inflections.rb' file. The plural should always be different.  
For instance, for adding the "SUS" evaluation model we can add the following rule:  

```bash
ActiveSupport::Inflector.inflections do |inflect|
  [...]
  inflect.irregular 'sus', 'suses'
end
```  

### 2. Customize the module class
After executing the _generate:evmethod_ task a couple of files are automatically generated:  
* The evaluation module in the _app/models/evaluations_ folder.
* The evaluation controller in the _app/controllers/evaluations_ folder.  

For instance, after executing _bundle exec rake generate:evmethod["SUS"]_ the following files are automatically generated:  

```bash
app/models/evaluations/sus.rb
app/controllers/evaluations/suses_controller.rb
``` 

Next we need to customize the evaluation module file. The controller file does not need to be changed.  
The content of the evaluation module file (app/models/evaluations/sus.rb in the example of this guide) should be something like this:  

```bash
# encoding: utf-8

class Evaluations::Sus < Evaluation
  # this is for Evaluations with evMethod=SUS (type=SusEvaluation)

  def init
    self.evmethod_id ||= Evmethod.find_by_name("SUS").id
    super
  end

  def self.getItems
    [
      {
        :name => "Item1",
        :type=> "integer"
      },{
        :name => "Item2",
        :type=> "integer"
      }
    ]
  end

  def self.getScale
    return [1,5]
  end

end
```

These are all the mandatory methods that the module needs to work on the LOEP platform:  


| Method         | Description |
|:-------------:|:-------------|
| _init_    | Initialization method. Mandatory. Does not need to be changed. | 
| _self.getItems_    | Here is the method where all the items of the evaluation model should be defined. See the <a href="evmodel_items">'How to define items for the evaluation model'</a> section for details. | 
| _self.getScale_    | Defines the scale in which the numeric items should be rated in the model. For instance, if the model requires a 5-point likert scale we should return the [1,5] array in the _getScale_ method. | 


#### <a name="evmodel_items">How to define items for the evaluation model</a>



### Enable and configure the new evaluation model  
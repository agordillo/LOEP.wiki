# Available Quality Metrics in LOEP

### The following quality metrics are supported by LOEP:


| Metric name        | Key          | Description |
|:-------------------:|:------------:|:------------|
| LORI Arithmetic Mean | _"LORI Arithmetic Mean"_ | Arithmetic mean for the LORI evaluation model. |
| LORI WAM CW | _"LORI WAM CW"_ | Weighted arithmetic mean for the LORI evaluation model with a set of weights collected from a survey. See [LOEP/app/models/metrics/loriwam1.rb](https://github.com/agordillo/LOEP/blob/master/app/models/metrics/loriwam1.rb) for details.  |
| LOEM Arithmetic Mean | _"LOEM Arithmetic Mean"_ | Arithmetic mean for the LOEM evaluation model. |
| WBLT-S Arithmetic Mean | _"WBLT-S Arithmetic Mean"_ | Arithmetic mean for the WBLT-S evaluation model. |
| WBLT-T Arithmetic Mean | _"WBLT-T Arithmetic Mean"_ | Arithmetic mean for the WBLT-T evaluation model. |
| UNE 71362 Student Arithmetic Mean | _"UNE 71362 Student AM"_ | Arithmetic mean for the student profile of the UNE 71362 standard. In order to use this metric, the plugin 'loep_une71362' should be enabled. |
| UNE 71362 Teacher Arithmetic Mean | _"UNE 71362 Teacher AM"_ | Arithmetic mean for the teacher profile of the UNE 71362 standard. In order to use this metric, the plugin 'loep_une71362' should be enabled. |
| SUS | _"Global SUS"_ | It calculates the standardized score for the SUS (System Usability Scale) evaluation model in a [0,10] scale. |
| LOM Metadata Quality | _"LOM Metadata Quality"_ | A global measure of the metadata quality taking into account the following criteria: Completeness, Coherence, Conformance, Consistency and Findability. |
| LOM Completeness Metadata Quality | _"LOM Completeness Metadata Quality"_ | A metric that measures the completeness of the metadata. |  
| Interaction Quality | _"Interaction Quality"_ | A global measure of the quality of a Learning Object based on the interactions that the end users have with it. The following interactions are considered: time spent, frequency of clicks and permanency rate. |

There are many more quality metrics available in LOEP.    
You can find them in the [LOEP/app/models/metrics/](https://github.com/agordillo/LOEP/tree/master/app/models/metrics) folder.  
Furthermore, you can [create your own metrics](https://github.com/agordillo/LOEP/wiki/How-to-add-a-new-metric) using the evaluations from one or several evaluation models.
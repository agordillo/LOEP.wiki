# Available Quality Metrics in LOEP

### The following quality metrics are supported by LOEP:


| Metric name        | Key          | Description |
|:-------------------:|:------------:|:------------|
| LORI Arithmetic Mean | _"LORI Arithmetic Mean"_ | Arithmetic Mean for the LORI evaluation model. |
| LOEM Arithmetic Mean | _"LOEM Arithmetic Mean"_ | Arithmetic Mean for the LOEM evaluation model. |
| WBLT-S Arithmetic Mean | _"WBLT-S Arithmetic Mean"_ | Arithmetic Mean for the WBLT-S evaluation model. |
| WBLT-T Arithmetic Mean | _"WBLT-T Arithmetic Mean"_ | Arithmetic Mean for the WBLT-T evaluation model. |
| LORI WAM CW | _"LORI WAM CW"_ | Weighted Arithmetic Mean for the LORI evaluation model with a set of weights collected from a survey. See [LOEP/app/models/metrics/loriwam1.rb](https://github.com/agordillo/LOEP/blob/master/app/models/metrics/loriwam1.rb) for details.  |
| SUS Metric | _"Global SUS Score"_ | It calculates the standardized score for the SUS (System Usability Scale) evaluation model in a [0,10] scale. |
| LOM Metadata Quality Metric | _"LOM Metadata Quality Metric"_ | A global measure of the metadata quality taking into account the following criteria: Completeness, Coherence, Conformance, Consistency and Findability. |
| LOM Completeness Metadata Quality Metric | _"LOM Completeness Metadata Quality Metric"_ | A metric that measures the completeness of the metadata. |  
| Interaction Quality Metric | _"Interaction Quality Metric"_ | A global measure of the quality of a Learning Object taking into account the interactions that the end users have with it. The following interactions are considered: time spent, frequency of clicks and permanency rate. |


There are many more quality metrics available in LOEP.    
You can find them in the [LOEP/app/models/metrics/](https://github.com/agordillo/LOEP/tree/master/app/models/metrics) folder.  
Furthermore, you can create your own metrics using the evaluations from one or several evaluation models.
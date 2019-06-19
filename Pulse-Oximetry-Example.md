This Pulse Oximetry example is 
1. Based on FHIR Oxygen Sat Profile
1. Adds 59408-5 Oxygen saturation in Arterial blood by Pulse oximetry as an additional observation code
1. Add Optional component for Inspired Oxygen Concentration
   - 3151-8 Inhaled oxygen flow rate
   - using quantitative scale  (e.g. 6l/min)
1. Other option:
   - 3150-0 Inhaled oxygen concentration
   -  using Quantitative scale ( e.g. 40% )
1.  Seeking feedback on whether answer codes are more common and should be used instead.

~~~json
{
   "resourceType":"Observation",
   "id":"satO2-fio2",
   "meta":{
      "profile":[
         "http://hl7.org/fhir/StructureDefinition/vitalsigns"
      ]
   },
   "identifier":[
      {
         "system":"http://goodcare.org/observation/id",
         "value":"o1223435-10"
      }
   ],
   "status":"final",
   "category":[
      {
         "coding":[
            {
               "system":"http://terminology.hl7.org/CodeSystem/observation-category",
               "code":"vital-signs",
               "display":"Vital Signs"
            }
         ],
         "text":"Vital Signs"
      }
   ],
   "code":{
      "coding":[
         {
            "system":"http://loinc.org",
            "code":"2708-6",
            "display":"Oxygen saturation in Arterial blood"
         },
         {
            "system":"http://loinc.org",
            "code":"59408-5",
            "display":"Oxygen saturation in Arterial blood by Pulse oximetry"
         },
         {
            "system":"urn:iso:std:iso:11073:10101",
            "code":"150456",
            "display":"MDC_PULS_OXIM_SAT_O2"
         }
      ]
   },
   "subject":{
      "reference":"Patient/example"
   },
   "effectiveDateTime":"2014-12-05T09:30:10+01:00",
   "valueQuantity":{
      "value":95,
      "unit":"%",
      "system":"http://unitsofmeasure.org",
      "code":"%"
   },
   "interpretation":[
      {
         "coding":[
            {
               "system":"http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation",
               "code":"N",
               "display":"Normal"
            }
         ],
         "text":"Normal (applies to non-numeric results)"
      }
   ],
   "device":{
      "reference":"DeviceMetric/example"
   },
   "referenceRange":[
      {
         "low":{
            "value":90,
            "unit":"%",
            "system":"http://unitsofmeasure.org",
            "code":"%"
         },
         "high":{
            "value":99,
            "unit":"%",
            "system":"http://unitsofmeasure.org",
            "code":"%"
         }
      }
   ],
   "component":[
      {
         "code":{
            "coding":[
               {
                  "system":"http://loinc.org",
                  "code":"3151-8",
                  "display":"Inhaled oxygen flow rate"
               }
            ],
            "text":"Inhaled oxygen flow rate"
         },
         "valueQuantity":{
            "value":6,
            "unit":"liters/min",
            "system":"http://unitsofmeasure.org",
            "code":"l/min"
         }
      }
   ]
}
~~~
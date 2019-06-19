This Pulse Oximetry example is shown below ( and can be fetched from here: GET
http://wildfhir4.aegis.net/fhir4-0-0/Observation/satO2-fio2)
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
  "resourceType" : "Observation",
  "id" : "satO2-fio2",
  "meta" : {
    "versionId" : "1",
    "lastUpdated" : "2019-06-18T20:28:18.099-04:00",
    "profile" : ["http://hl7.org/fhir/StructureDefinition/vitalsigns"]
  },
  "text" : {
    "status" : "generated",
    "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><p><b>Generated Narrative with Details</b></p><p><b>meta</b>:       \n      </p><p><b>identifier</b>: o1223435-10      \n      </p><p><b>status</b>: FINAL      \n      </p><p><b>category</b>: Vital Signs         \n        <span style=\"background: LightGoldenRodYellow\">(Details : {http://terminology.hl7.org/CodeSystem/observation-category code 'vital-signs' = 'Vital Signs', given as 'Vital Signs'})</span></p><p><b>code</b>: Oxygen saturation in Arterial blood         \n        <span style=\"background: LightGoldenRodYellow\">(Details : {LOINC code '2708-6' = '2708-6', given as 'Oxygen saturation in Arterial blood'}; {LOINC code '59408-5' = '59408-5', given as 'Oxygen saturation in Arterial blood by Pulse oximetry'}; {urn:iso:std:iso:11073:10101 code '150456' = '150456', given as 'MDC_PULS_OXIM_SAT_O2'})</span></p><p><b>subject</b>:         \n        <a href=\"Patient/example\">Patient/example</a></p><p><b>effective</b>: Dec 5, 2014 9:30:10 AM      \n      </p><p><b>value</b>: 95 %        \n        <span style=\"background: LightGoldenRodYellow\"> (Details: UCUM code % = '%')</span></p><p><b>interpretation</b>: Normal (applies to non-numeric results)         \n        <span style=\"background: LightGoldenRodYellow\">(Details : {http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation code 'N' = 'Normal', given as 'Normal'})</span></p><p><b>device</b>:         \n        <a href=\"DeviceMetric/example\">DeviceMetric/example</a></p><h3>ReferenceRanges</h3><table class=\"grid\"><tr><td>-</td><td><b>Low</b></td><td><b>High</b></td></tr><tr><td>*</td><td>90 %            \n            <span style=\"background: LightGoldenRodYellow\"> (Details: UCUM code % = '%')</span></td><td>99 %            \n            <span style=\"background: LightGoldenRodYellow\"> (Details: UCUM code % = '%')</span></td></tr></table><h3>Components</h3><table class=\"grid\"><tr><td>-</td><td><b>Code</b></td><td><b>Value[x]</b></td></tr><tr><td>*</td><td>Inhaled oxygen flow rate             \n            <span style=\"background: LightGoldenRodYellow\">(Details : {LOINC code '3151-8' = '3151-8', given as 'Inhaled oxygen flow rate'})</span></td><td>6 liters/min            \n            <span style=\"background: LightGoldenRodYellow\"> (Details: UCUM code l/min = 'l/min')</span></td></tr></table></div>"
  },
  "identifier" : [{
    "system" : "http://goodcare.org/observation/id",
    "value" : "o1223435-10"
  }],
  "status" : "final",
  "category" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/observation-category",
      "code" : "vital-signs",
      "display" : "Vital Signs"
    }],
    "text" : "Vital Signs"
  }],
  "code" : {
    "coding" : [{
      "system" : "http://loinc.org",
      "code" : "2708-6",
      "display" : "Oxygen saturation in Arterial blood"
    },
    {
      "system" : "http://loinc.org",
      "code" : "59408-5",
      "display" : "Oxygen saturation in Arterial blood by Pulse oximetry"
    },
    {
      "system" : "urn:iso:std:iso:11073:10101",
      "code" : "150456",
      "display" : "MDC_PULS_OXIM_SAT_O2"
    }]
  },
  "subject" : {
    "reference" : "Patient/example"
  },
  "effectiveDateTime" : "2014-12-05T09:30:10+01:00",
  "valueQuantity" : {
    "value" : 95,
    "unit" : "%",
    "system" : "http://unitsofmeasure.org",
    "code" : "%"
  },
  "interpretation" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation",
      "code" : "N",
      "display" : "Normal"
    }],
    "text" : "Normal (applies to non-numeric results)"
  }],
  "device" : {
    "reference" : "DeviceMetric/example"
  },
  "referenceRange" : [{
    "low" : {
      "value" : 90,
      "unit" : "%",
      "system" : "http://unitsofmeasure.org",
      "code" : "%"
    },
    "high" : {
      "value" : 99,
      "unit" : "%",
      "system" : "http://unitsofmeasure.org",
      "code" : "%"
    }
  }],
  "component" : [{
    "code" : {
      "coding" : [{
        "system" : "http://loinc.org",
        "code" : "3151-8",
        "display" : "Inhaled oxygen flow rate"
      }],
      "text" : "Inhaled oxygen flow rate"
    },
    "valueQuantity" : {
      "value" : 6,
      "unit" : "liters/min",
      "system" : "http://unitsofmeasure.org",
      "code" : "l/min"
    }
  }]
}
~~~
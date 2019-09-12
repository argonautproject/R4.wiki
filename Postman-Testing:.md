use Postman version 7+ for best results. 

1. You need to create an environment with these two variables:
   - uri = base url  (e.g. 'http://test.fhir.org/r4')
   - patient = Patient resource id  (e.g.  '123')
1. Click on the Button below to import Collection and run tests scripts starting with patient either as individual requests or using Postman Runner.
   - Note that the Collection will add javsacript as a string to your global variables to reuse for all subsequent test

### Example Synthea generated data for a patient

Synthea data for all resources except Docref on FHIR HAPI Reference Implementation:http://hapi.fhir.org/baseR4

Patient id: 8b42051b-e45b-4032-926a-747affe4e09d  

- [Patient Bundle](https://github.com/argonautproject/R4/blob/master/sprint_notes/test_bundle_1.json)
- [Provenance Bundle](https://github.com/argonautproject/R4/blob/master/sprint_notes/test_bundle_0.json)

See Collection on Public Server:  https://documenter.getpostman.com/view/1447203/SVmsTzP4

[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/26da0121ec41d5c98d98)

Collection link to manually import: `https://www.getpostman.com/collections/26da0121ec41d5c98d98`

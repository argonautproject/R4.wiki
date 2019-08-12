Poll results: https://docs.google.com/forms/d/1_I989YuX_B8ufvzfP2bKuSrluHD6NyUDEcG4zr-9cmc/edit#responses

### Regarding comments on the Data absent reason code to use for missing data:

> (1) The current approach is clear, and these are conveying two different kinds of reasons. What would be the rationale for trying to combine them?

> (2) Unsupported and Unknown are distinct concepts. If there is confusion on when to use one over the other, then add narrative describing the difference.

> (3) "Expected to exist but not known" and "Not capable of supporting this element" are two different concepts and both should be available to indicate precisely what's happening on the server. Include both in the code system.

Background: The code "unsupported" was inherited from DSTU2 specifically for using when a code was not available and we recommended using the DAR.  This guidance was incorrect for codes and thus updated.   http://www.fhir.org/guides/argonaut/r2/definitions.html

### Regarding comments on removing MedicationStatement from the IG:

>  (1) Update http://build.fhir.org/ig/argonautproject/R4/branches/master/all-meds.html#background-on-the-fhir-medications-resources to indicate that evern though FHIR provides 5 resources, we are only using two. And update http://build.fhir.org/ig/argonautproject/R4/branches/master/all-meds.html#medicationrequest-provenance to say that we do *not* use FHIR's MedicationStatement here (even though it appears in scope for anyone reading about FHIR MedicationStatement) -- maybe even including a bit of rationale, but at least stating the design choice explicitly.

  added text to clarify only using two.  (hold off on rationale for now - possible add as a footnote although is very technical and deep and doubt will be beneficial to anyone but HL7 insiders)

>  (2) Our only concern is that it will still be straightforward to support OTC meds. If this can easily be done with MedicationRequest, that would be preferred. If not, we should keep MedicationStatement for that purpose.

  Added definition of medications to guidance section to make clear includes OTC etc, Provided example of self-reported OTC so show how.  IMO no more difficult for source systems to represent this way vs using MedStatement.  (1) Creating 2 ways two represent the same thing is worse for interop and (2) MedStatement is not able to be used for both since Pharm broke the Data model for R4 and (3) Vendors are already developing and implementing it this way.

>  (3) Keep in US Core and support at the level specified in previous versions of the specification. Not all medications on a patient's med list are prescribed, and it's over-prescriptive to force all medications into a prescribed medication format with all of it's must-support elements.

  Don't understand the comment about "prescribed medication format with all of it's must-support elements".  Can be more specific? using only inline code or Medication resource for both ethical drugs and OTCs.  No difference in how represent them?

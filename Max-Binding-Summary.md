Summary of Max Bindings in US Core:

1. US Core CareTeam Provider Roles:  "Provider roles codes consist of NUCC Health Care Provider Taxonomy Code Set for providers and SNOMED-CT for - non clinical and organization roles including codes from the SCTID 125676002 Person (person) heirarchy and the SCTID 394730007 Healthcare related organization (qualifier value) heirarchy."

   - MU2015 Applicable standard - none
   - USCDI Applicable standard - none

2. US Core Vaccine Administered Value Set (CVX): "This identifies the vaccine substance administered - CVX codes. Inclusion Criteria: Any CVX code with CVX 'status' (VSAC Property) = Active,Inactive, Non-US except those noted in exclusions. Exclusion Criteria: CVX codes that have a CVX 'status' of either Pending or Never Active AND CVX codes with CVX 'Nonvaccine' property = True. Available at http://www2a.cdc.gov/vaccines/iis/iisstandards/vaccines.asp?rpt=cvx"

   - MU2015 Applicable standard 
     - The CCDS includes the Immunizations in accordance with at a minimum, the standards specified in §170.207(e)(3) HL7 Standard Code Set CVX—Vaccines Administered, updates through August 17, 2015  and §170.207(e)(4) National Drug Code (NDC) Directory Vaccine NDC Linker, updates through August 17 2015.

   - USCDI Applicable standard
      - CDC IIS: Current HL7 Standard Code Set, CVX -- Vaccines Administered, updates through October 27, 2017
      - CDC National Drug Code (NDC) Directory – Vaccine NDC Linker,
        updates through April 6, 2018

3. US Core Procedure Code: "This example value set defines a set of codes that can be used to indicate the type of procedure: a specific code indicating type of procedure performed, from CPT or SNOMED CT.  formally : Include all codes defined in http://www.ama-assn.org/go/cpt Include codes from http://snomed.info/sct where concept is-a 71388002 (Procedure)"

   - MU2015 Applicable standard
     - The CCDS includes the Procedures in accordance with at a minimum, the standard specified at §170.207(a)(4) IHTSDO SNOMED CT®, U.S. Edition, September 2015 Release or § 170.207(b)(2) CPT4/HCPCS. If the technology is developed primarily to record dental procedures, the CCDS may include Procedures in accordance with the standard specified in §170.207(b)(3) CDT, but the technology must at a minimum be able to support SNOMED CT® or CPT4/HCPCS.
   - USCDI Applicable standard
     - Health Care Financing Administration Common Procedure Coding
  System (HCPCS), as maintained and distributed by HHS.
     - Current Procedural Terminology, Fourth Edition (CPT-4), as
  maintained and distributed by the American Medical Association,
  for physician services and other health care services.
     - SNOMED International, Systematized Nomenclature of Medicine
  Clinical Terms (SNOMED CT®) U.S. Edition, March 2018 Release
      - Optional:
          - International Classification of Diseases ICD-10-PCS 2018
      - Optional for technology primarily developed to record dental
  procedures:
          - The code set specified in 45 CFR 162.1002(a)(4)
  SNODENT, as maintained and distributed by the American
  Dental Association, for dental services.

4. Language codes with language and optionally a region modifier: "This value set includes codes from BCP-47. This value set matches the ONC 2015 Edition LanguageCommunication data element value set within C-CDA to use a 2 character language code if one exists, and a 3 character code if a 2 character code does not exist. It points back to RFC 5646, however only the language codes are required, all other elements are optional. formally: Include codes from urn:ietf:bcp:47 where ext-lang exists false and urn:ietf:bcp:47 where script exists false and urn:ietf:bcp:47 where variant exists false and urn:ietf:bcp:47 where extension exists false and urn:ietf:bcp:47 where private-use exists false"

   - MU2015 Applicable standard
     - The Common Clinical Data Set includes the Preferred Language in accordance with the standard specified at §170.207(g)(2) Request for Comments (RFC) 5646.
     - RFC 5646 is compatible with C-CDA Release 2. [see also 80 FR 62619]
       - Testing for preferred language using the standard at § 170.207(g)(2) (RFC 5646) willfocus on all the languages present in ISO 639-2 [http://www.loc.gov/standards/iso639-2/php/code_list.php]
       - Consistent with the RFC 5646 the shortest alpha code for the language should be used. Testing will only test the primary language tag and not test for extension components specified in RFC 5646 such as extended language sub-tags, script tag, nor region tag. [see also 80 FR 16817] Specifically:
       - use alpha 2 character code if one exists (ISO 639-1);
       - use alpha 3 character code if an alpha 2 character code does not exist (ISO 639-2); and 
       - region extensions (ISO 3166-1) are permitted but not required (however, if a region extension is used, it will be verified for accuracy as part of testing and must be correct).

   - USCDI Applicable standard
     - Request for Comment (RFC) 5646, “Tags for Identifying Languages”,September 2009 (http://www.rfc-editor.org/info/rfc5646) See https://tools.ietf.org/html/bcp47  (details above)

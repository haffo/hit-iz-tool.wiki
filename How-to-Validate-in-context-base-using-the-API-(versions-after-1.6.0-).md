This API is for after 1.6.0 (included). The api documentation can be found at https://hl7v2-iz-r1.5-testing.nist.gov:8098/iztool/apidocs/swagger-ui.html 

## 1) Get list of test plans
 
* Request URL

`curl -X GET --header 'Accept: application/json' 'https://hl7v2-iz-r1.5-testing.nist.gov:8098/iztool/api/cb/testplans'`
 
* Response body 

`[
{"name":"CDC Immunization Related Requirements Test Plan (CNI) v5.3","persistentId":1107176,"description":"....","type":null,"stage":null,"position":1,"version":"null","scope":null,"preloaded":false,"supplements":[],"transport":true,"domain":"iz","id":113,"testPackage":null,"testPlanSummary":null,"testCases":[],"testCaseGroups":[]},{"name":"ONC 2015 Test Plan","persistentId":1123989,"description":"....","type":null,"stage":null,"position":3,"version":"null","scope":null,"preloaded":false,"supplements":[],"transport":true,"domain":"iz","id":460,"testPackage":null,"testPlanSummary":null,"testCases":[],"testCaseGroups":[]}]`

## 2) Load test plan by its id
* Request URL

`curl -X GET --header 'Accept: application/json' 'https://hl7v2-iz-r1.5-testing.nist.gov:8098/iztool/api/cb/testplans/460'`

* Example of Response Body  (some values are removed on purpose) 

`{`
  `"name": "ONC 2015 Test Plan",`
  `"persistentId": 1123989,`
  `"description": "....",`
  `"type": "TestPlan",`
  `"stage": "CB",`
  `"position": 3,`
  `"version": 1,`
  `"supplements": [],`
  `"scope": "GLOBAL",`
  `"preloaded": true,`
  `"id": 460,`
  `"testPlanSummary": {`
    `"id": 462,`
    `"name": "TestPlanSummary",`
    `"pdfPath": "Contextbased/ONC 2015 Test Plan/TestPlanSummary.pdf"`
  `},`
  `"testPackage": {`
    `"id": 461,`
    `"name": "TestPackage",`
    `"pdfPath": "Contextbased/ONC 2015 Test Plan/TestPackage.pdf"`
  `},`
  `"testCases": [],`
  `"testCaseGroups": [`
      `....`
   `]`
`}`


## 3) Identifier the test context and test step id of the targeted test step

Possible Paths are: 

* Test step 

`testplan/testCaseGroups[*]/testCases[*]/testSteps[*]/@id`

`testplan/testCases[*]/testSteps[*]/@id`

* Test Context 

`testplan/testCaseGroups[*]/testCases[*]/testSteps[*]/testContext/@id`

`testplan/testCases[*]/testSteps[*]/testContext/@id`

## 4) Validate the message  with the testContext id selected from the previous step


* Request 

`curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{`
 `"content":"MSH|^~\\&|NISTEHRAPP|NISTEHRFAC|NISTIISAPP|NISTIISFAC|20150624073733.994-0500||VXU^V04^VXU_V04|NIST-IZ-AD-1.1_Send_V04_Z22|P|2.5.1|||ER|AL|||||Z22^CDCPHINVS|NISTEHRFAC|NISTIISFAC\nPID|1||3123^^^NIST-MPI-1^MR||Richardson^Russell^Clint^^^^L|Billington^^^^^^M|20150415|M||1002-5^American Indian or Alaska Native^CDCREC|543 Blount Drive^^Bozeman^MT^59715^USA^P||^PRN^PH^^^406^5557690|||||||||2186-5^Not Hispanic or Latino^CDCREC||N|1|||||N\nPD1|||||||||||02^Reminder/recall - any method^HL70215|N|20150624|||A|20150415|20150624\nNK1|1|Richardson^Maria^Elizabeth^^^^L|MTH^Mother^HL70063|543 Blount Drive^^Bozeman^MT^59715^USA^P|^PRN^PH^^^406^5557690\nNK1|2|Richardson^John^William^^^^L|FTH^Father^HL70063|543 Blount Drive^^Bozeman^MT^59715^USA^P|^PRN^CP^^^406^5558299\nORC|RE|3140^NIST-AA-IZ-2|38766^NIST-AA-IZ-2|||||||7824^Jackson^Lily^Suzanne^^^^^NIST-PI-1^L^^^PRN||654^Thomas^Wilma^Elizabeth^^^^^NIST-PI-1^L^^^MD|||||NISTEHRFAC^NISTEHRFacility^HL70362|\nRXA|0|1|20150624||49281-0560-05^Pentacel^NDC|0.5|mL^mL^UCUM||00^New Record^NIP001|7824^Jackson^Lily^Suzanne^^^^^NIST-PI-1^L^^^PRN|^^^NIST-Clinic-1||||526434|20150722|PMC^Sanofi Pasteur^MVX|||CP|A\nRXR|C28161^Intramuscular^NCIT|RT^Right Thigh^HL70163\nOBX|1|CE|30963-3^Vaccine Funding Source^LN|1|VXC50^Public^CDCPHINVS||||||F|||20150624\nOBX|2|CE|64994-7^Vaccine Funding Program Eligibility^LN|2|V04^VFC Eligible - American Indian/Alaska Native^HL70064||||||F|||20150624|||VXC40^per immunization^CDCPHINVS\nOBX|3|CE|69764-9^Document Type^LN|3|253088698300017211160720^Polio VIS^cdcgs1vis||||||F|||20150624\nOBX|4|DT|29769-7^Date Vis Presented^LN|3|20150624||||||F|||20150624\nOBX|5|CE|69764-9^Document Type^LN|4|253088698300006611150402^Haemophilus Influenzae type b VIS^cdcgs1vis||||||F|||20150624\nOBX|6|DT|29769-7^Date Vis Presented^LN|4|20150624||||||F|||20150624\nOBX|7|CE|69764-9^Document Type^LN|5|253088698300003511070517^Diphtheria/Tetanus/Pertussis (DTaP) VIS^cdcgs1vis||||||F|||20150624\nOBX|8|DT|29769-7^Date Vis Presented^LN|5|20150624||||||F|||20150624\nORC|RE|8681^NIST-AA-IZ-2|65138^NIST-AA-IZ-2|||||||7824^Jackson^Lily^Suzanne^^^^^NIST-PI-1^L^^^PRN||654^Thomas^Wilma^Elizabeth^^^^^NIST-PI-1^L^^^MD|||||NISTEHRFAC^NISTEHRFacility^HL70362|\nRXA|0|1|20150624||00006-4047-20^RotaTeq^NDC|2.0|mL^mL^UCUM||00^New Record^NIP001|7824^Jackson^Lily^Suzanne^^^^^NIST-PI-1^L^^^PRN|^^^NIST-Clinic-1||||297961|20150916|MSD^Merck and Co., Inc.^MVX|||CP|A\nRXR|C38288^Oral^NCIT|\nOBX|1|CE|30963-3^Vaccine Funding Source^LN|1|VXC50^Public^CDCPHINVS||||||F|||20150624\nOBX|2|CE|64994-7^Vaccine Funding Program Eligibility^LN|2|V04^VFC Eligible - American Indian/Alaska Native^HL70064||||||F|||20150624|||VXC40^per immunization^CDCPHINVS\nOBX|3|CE|69764-9^Document Type^LN|3|253088698300019611150415^Rotavirus VIS^cdcgs1vis||||||F|||20150624\nOBX|4|DT|29769-7^Date Vis Presented^LN|3|20150624||||||F|||20150624\nORC|RE|7491^NIST-AA-IZ-2|79539^NIST-AA-IZ-2|||||||7824^Jackson^Lily^Suzanne^^^^^NIST-PI-1^L^^^PRN||654^Thomas^Wilma^Elizabeth^^^^^NIST-PI-1^L^^^MD|||||NISTEHRFAC^NISTEHRFacility^HL70362|\nRXA|0|1|20150624||00005-1971-01^Prevnar 13^NDC|0.5|mL^mL^UCUM||00^New Record^NIP001|7824^Jackson^Lily^Suzanne^^^^^NIST-PI-1^L^^^PRN|^^^NIST-Clinic-1||||353480|20150729|PFR^Pfizer, Inc^MVX|||CP|A\nRXR|C28161^Intramuscular^NCIT|LT^Left Thigh^HL70163\nOBX|1|CE|30963-3^Vaccine Funding Source^LN|1|VXC50^Public^CDCPHINVS||||||F|||20150624\nOBX|2|CE|64994-7^Vaccine Funding Program Eligibility^LN|2|V04^VFC Eligible - American Indian/Alaska Native^HL70064||||||F|||20150624|||VXC40^per immunization^CDCPHINVS\nOBX|3|CE|69764-9^Document Type^LN|3|253088698300015811151105^Pneumococcal Conjugate (PCV13) VIS^cdcgs1vis||||||F|||20150624\nOBX|4|DT|29769-7^Date Vis Presented^LN|3|20150624||||||F|||20150624\nORC|RE||31528^NIST-AA-IZ-2|||||||7824^Jackson^Lily^Suzanne^^^^^NIST-PI-1^L^^^PRN|||||||NISTEHRFAC^NISTEHRFacility^HL70362\nRXA|0|1|20150416||45^Hep B, unspecified formulation^CVX|999|||01^Historical Administration^NIP001|||||||||||CP|A\nORC|RE||82668^NIST-AA-IZ-2|||||||7824^Jackson^Lily^Suzanne^^^^^NIST-PI-1^L^^^PRN|||||||NISTEHRFAC^NISTEHRFacility^HL70362\nRXA|0|1|20150515||45^Hep B, unspecified formulation^CVX|999|||01^Historical Administration^NIP001|||||||||||CP|A\n",`
  `"contextType": "Based"`
 `}' 'https://hl7v2-iz-r1.5-testing.nist.gov:8098/iztool/api/hl7v2/testcontext/42/validateMessage'`

* Response body  (some values are removed on purpose)

`{"reportId":769,"json":"...."}`

## 5) Get the report in html/json

* Html 

Request 

`curl -X GET --header 'Accept: application/json' 'https://hl7v2-iz-r1.5-testing.nist.gov:8098/iztool/api/tsReport/html?testStepId=490&testReportId=769'`

Response (some values are removed on purpose) 

`"<html xmlns='http://www.w3.org/1999/xhtml'><head><title>Test Step Validation Report</title>`
`<body>....</body></html>"`

* Json

Request

`curl -X GET --header 'Accept: application/json' 'https://hl7v2-iz-r1.5-testing.nist.gov:8098/iztool/api/tsReport/json?testStepId=490&testReportId=769'`

Response (some values are removed on purpose) 

`"{\"metaData\":{\"date\":\"2017-07-12T15:45:35.948-04:00\",\"failuresInterpretation\":[{\"RE_USAGE\":\"WARNING\"},{\"CONSTRAINT_FAILURE\":\"ERROR\"},{\"CODED_ELEMENT\":\"ERROR\"},{\"CONTENT_SPEC_ERROR\":\"AFFIRMATIVE\"},{\"INVALID_CONTENT\":\"ERROR\"},{\"CONTENT_SUCCESS\":\"AFFIRMATIVE\"}.....}}}}"`














 
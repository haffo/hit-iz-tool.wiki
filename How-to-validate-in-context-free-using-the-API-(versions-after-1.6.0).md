This API is for after 1.6.0 (included). The api documentation can be found at https://hl7v2-iz-r1.5-testing.nist.gov:8098/iztool/apidocs/swagger-ui.html 

## 1) Get list of test plans
 
* Request URL

`curl -X GET --header 'Accept: application/json' 'https://hl7v2-iz-r1.5-testing.nist.gov:8098/iztool/api/cf/testplans'`
 
* Response body 

`[{"name":"Profile Group 1","persistentId":1233843000,"description":"No Description","type":null,"stage":null,"position":1,"version":"null","scope":null,"preloaded":false,"supplements":[],"id":547,"children":[]}]`


## 2) Load test plan by its id
* Request URL

`curl -X GET --header 'Accept: application/json' 'https://hl7v2-iz-r1.5-testing.nist.gov:8098/iztool/api/cf/testplans/547'`

* Example of Response Body  (some values are removed on purpose) 

` {`
  `"name": "Profile Group 1",`
  `"persistentId": 1233843000,`
  `"description": "No Description",`
  `"type": "TestPlan",`
  `"stage": "CF",`
  `"position": 1,`
  `"version": 1,`
  `"supplements": [],`
  `"scope": "GLOBAL",`
  `"preloaded": true,`
  `"id": 547,`
  `"children": [`
    `{`
      `"name": "VXU-Z22",`
      `"persistentId": 559934,`
      `"description": "No Description",`
      `"type": "TestObject",`
      `"stage": "CF",`
      `"position": 1,`
      `"version": 1,`
      `"supplements": [],`
      `"scope": "GLOBAL",`
      `"preloaded": true,`
      `"id": 551,`
      `"testingType": "DATAINSTANCE",`
      `"protocols": [],`
      `"testContext": {`
        `"id": 39,`
        `"format": "hl7v2",`
        `"message": {`
          `"id": 552,`
          `"name": null,`
          `"description": null,`
          `"content": "MSH|^~\\&|Test EHR Application|X68||NIST Test Iz Reg|20120701082240-0500||VXU^V04^VXU_V04|NIST-IZ-001.00|P|2.5.1|||ER|AL|||||Z22^CDCPHINVS\nPID|1||D26376273^^^NIST MPI^MR||Snow^Madelynn^Ainsley^^^^L|Lam^Morgan^^^^^M|20070706|F||2076-8^Native Hawaiian or Other Pacific Islander^CDCREC|32 Prescott Street Ave^^Warwick^MA^02452^USA^L||^PRN^PH^^^657^5558563|||||||||2186-5^non Hispanic or Latino^CDCREC\nPD1|||||||||||02^Reminder/Recall - any method^HL70215|||||A|20120701|20120701\nNK1|1|Lam^Morgan^^^^^L|MTH^Mother^HL70063|32 Prescott Street Ave^^Warwick^MA^02452^USA^L|^PRN^PH^^^657^5558563\nORC|RE||IZ-783274^NDA|||||||I-23432^Burden^Donna^A^^^^^NIST-AA-1^^^^PRN||57422^RADON^NICHOLAS^^^^^^NIST-AA-1^L^^^MD\nRXA|0|1|20120814||33332-0010-01^Influenza, seasonal, injectable, preservative free^NDC|0.5|mL^MilliLiter [SI Volume Units]^UCUM||00^New immunization record^NIP001|7832-1^Lemon^Mike^A^^^^^NIST-AA-1^^^^PRN|^^^X68||||Z0860BB|20121104|CSL^CSL Behring^MVX|||CP|A\nRXR|C28161^Intramuscular^NCIT|LD^Left Arm^HL70163\nOBX|1|CE|64994-7^Vaccine funding program eligibility category^LN|1|V05^VFC eligible - Federally Qualified Health Center Patient (under-insured)^HL70064||||||F|||20120701|||VXC40^Eligibility captured at the immunization level^CDCPHINVS\nOBX|2|CE|30956-7^vaccine type^LN|2|88^Influenza, unspecified formulation^CVX||||||F\nOBX|3|TS|29768-9^Date vaccine information statement published^LN|2|20120702||||||F\nOBX|4|TS|29769-7^Date vaccine information statement presented^LN|2|20120814||||||F"`
        `},`
        `"type": null,`
        `"dqa": true,`
        `"vocabularyLibrary": {`
          `"preloaded": true,`
          `"id": 538,`
          `"key": null`
        `},`
        `"profile": {`
          `"id": 553`
        `}`
      `},`
      `"children": []`
    `},`
    `{...},`
    `{...}`
  `]`
`}`


## 3) Identifier the test context and test step id of the targeted test step

Possible Paths are: 

* Test step 

`/children[*]/testSteps[*]/@id`

* Test Context 

`/children//testSteps[*]/testContext/@id`

## 4) Validate the message  with the testContext id selected from the previous step


* Request 

`curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{`
 `"content":"MSH|^~\\&|NISTEHRAPP|NISTEHRFAC|NISTIISAPP|NISTIISFAC|20150624073733.994-0500||VXU^V04^VXU_V04|NIST-IZ-AD-1.1_Send_V04_Z22|P|2.5.1|||ER|AL|||||Z22^CDCPHINVS|NISTEHRFAC|NISTIISFAC\nPID|1||3123^^^NIST-MPI-1^MR||Richardson^Russell^Clint^^^^L|Billington^^^^^^M|20150415|M||1002-5^American Indian or Alaska Native^CDCREC|543 Blount Drive^^Bozeman^MT^59715^USA^P||^PRN^PH^^^406^5557690|||||||||2186-5^Not Hispanic or Latino^CDCREC||N|1|||||N\nPD1|||||||||||02^Reminder/recall - any method^HL70215|N|20150624|||A|20150415|20150624\nNK1|1|Richardson^Maria^Elizabeth^^^^L|MTH^Mother^HL70063|543 Blount Drive^^Bozeman^MT^59715^USA^P|^PRN^PH^^^406^5557690\nNK1|2|Richardson^John^William^^^^L|FTH^Father^HL70063|543 Blount Drive^^Bozeman^MT^59715^USA^P|^PRN^CP^^^406^5558299\nORC|RE|3140^NIST-AA-IZ-2|38766^NIST-AA-IZ-2|||||||7824^Jackson^Lily^Suzanne^^^^^NIST-PI-1^L^^^PRN||654^Thomas^Wilma^Elizabeth^^^^^NIST-PI-1^L^^^MD|||||NISTEHRFAC^NISTEHRFacility^HL70362|\nRXA|0|1|20150624||49281-0560-05^Pentacel^NDC|0.5|mL^mL^UCUM||00^New Record^NIP001|7824^Jackson^Lily^Suzanne^^^^^NIST-PI-1^L^^^PRN|^^^NIST-Clinic-1||||526434|20150722|PMC^Sanofi Pasteur^MVX|||CP|A\nRXR|C28161^Intramuscular^NCIT|RT^Right Thigh^HL70163\nOBX|1|CE|30963-3^Vaccine Funding Source^LN|1|VXC50^Public^CDCPHINVS||||||F|||20150624\nOBX|2|CE|64994-7^Vaccine Funding Program Eligibility^LN|2|V04^VFC Eligible - American Indian/Alaska Native^HL70064||||||F|||20150624|||VXC40^per immunization^CDCPHINVS\nOBX|3|CE|69764-9^Document Type^LN|3|253088698300017211160720^Polio VIS^cdcgs1vis||||||F|||20150624\nOBX|4|DT|29769-7^Date Vis Presented^LN|3|20150624||||||F|||20150624\nOBX|5|CE|69764-9^Document Type^LN|4|253088698300006611150402^Haemophilus Influenzae type b VIS^cdcgs1vis||||||F|||20150624\nOBX|6|DT|29769-7^Date Vis Presented^LN|4|20150624||||||F|||20150624\nOBX|7|CE|69764-9^Document Type^LN|5|253088698300003511070517^Diphtheria/Tetanus/Pertussis (DTaP) VIS^cdcgs1vis||||||F|||20150624\nOBX|8|DT|29769-7^Date Vis Presented^LN|5|20150624||||||F|||20150624\nORC|RE|8681^NIST-AA-IZ-2|65138^NIST-AA-IZ-2|||||||7824^Jackson^Lily^Suzanne^^^^^NIST-PI-1^L^^^PRN||654^Thomas^Wilma^Elizabeth^^^^^NIST-PI-1^L^^^MD|||||NISTEHRFAC^NISTEHRFacility^HL70362|\nRXA|0|1|20150624||00006-4047-20^RotaTeq^NDC|2.0|mL^mL^UCUM||00^New Record^NIP001|7824^Jackson^Lily^Suzanne^^^^^NIST-PI-1^L^^^PRN|^^^NIST-Clinic-1||||297961|20150916|MSD^Merck and Co., Inc.^MVX|||CP|A\nRXR|C38288^Oral^NCIT|\nOBX|1|CE|30963-3^Vaccine Funding Source^LN|1|VXC50^Public^CDCPHINVS||||||F|||20150624\nOBX|2|CE|64994-7^Vaccine Funding Program Eligibility^LN|2|V04^VFC Eligible - American Indian/Alaska Native^HL70064||||||F|||20150624|||VXC40^per immunization^CDCPHINVS\nOBX|3|CE|69764-9^Document Type^LN|3|253088698300019611150415^Rotavirus VIS^cdcgs1vis||||||F|||20150624\nOBX|4|DT|29769-7^Date Vis Presented^LN|3|20150624||||||F|||20150624\nORC|RE|7491^NIST-AA-IZ-2|79539^NIST-AA-IZ-2|||||||7824^Jackson^Lily^Suzanne^^^^^NIST-PI-1^L^^^PRN||654^Thomas^Wilma^Elizabeth^^^^^NIST-PI-1^L^^^MD|||||NISTEHRFAC^NISTEHRFacility^HL70362|\nRXA|0|1|20150624||00005-1971-01^Prevnar 13^NDC|0.5|mL^mL^UCUM||00^New Record^NIP001|7824^Jackson^Lily^Suzanne^^^^^NIST-PI-1^L^^^PRN|^^^NIST-Clinic-1||||353480|20150729|PFR^Pfizer, Inc^MVX|||CP|A\nRXR|C28161^Intramuscular^NCIT|LT^Left Thigh^HL70163\nOBX|1|CE|30963-3^Vaccine Funding Source^LN|1|VXC50^Public^CDCPHINVS||||||F|||20150624\nOBX|2|CE|64994-7^Vaccine Funding Program Eligibility^LN|2|V04^VFC Eligible - American Indian/Alaska Native^HL70064||||||F|||20150624|||VXC40^per immunization^CDCPHINVS\nOBX|3|CE|69764-9^Document Type^LN|3|253088698300015811151105^Pneumococcal Conjugate (PCV13) VIS^cdcgs1vis||||||F|||20150624\nOBX|4|DT|29769-7^Date Vis Presented^LN|3|20150624||||||F|||20150624\nORC|RE||31528^NIST-AA-IZ-2|||||||7824^Jackson^Lily^Suzanne^^^^^NIST-PI-1^L^^^PRN|||||||NISTEHRFAC^NISTEHRFacility^HL70362\nRXA|0|1|20150416||45^Hep B, unspecified formulation^CVX|999|||01^Historical Administration^NIP001|||||||||||CP|A\nORC|RE||82668^NIST-AA-IZ-2|||||||7824^Jackson^Lily^Suzanne^^^^^NIST-PI-1^L^^^PRN|||||||NISTEHRFAC^NISTEHRFacility^HL70362\nRXA|0|1|20150515||45^Hep B, unspecified formulation^CVX|999|||01^Historical Administration^NIP001|||||||||||CP|A\n",`
  `"contextType": "Free"`
 `}' 'https://hl7v2-iz-r1.5-testing.nist.gov:8098/iztool/api/hl7v2/testcontext/38/validateMessage'`

* Response body  (some values are removed on purpose)

`{"reportId":1167,"json":"...."}`

## 5) Get the report in html/json

* Html 

Request 

`curl -X GET --header 'Accept: application/json' 'https://hl7v2-iz-r1.5-testing.nist.gov:8098/iztool/api/tsReport/html?testStepId=548&testReportId=1167'`

Response (some values are removed on purpose) 

`"<html xmlns='http://www.w3.org/1999/xhtml'><head><title>Test Step Validation Report</title>`
`<body>....</body></html>"`

* Json

Request

`curl -X GET --header 'Accept: application/json' 'https://hl7v2-iz-r1.5-testing.nist.gov:8098/iztool/api/tsReport/json?testStepId=548&testReportId=1167'`

Response (some values are removed on purpose) 

`"{\"metaData\":{\"date\":\"2017-07-12T15:45:35.948-04:00\",\"failuresInterpretation\":[{\"RE_USAGE\":\"WARNING\"},{\"CONSTRAINT_FAILURE\":\"ERROR\"},{\"CODED_ELEMENT\":\"ERROR\"},{\"CONTENT_SPEC_ERROR\":\"AFFIRMATIVE\"},{\"INVALID_CONTENT\":\"ERROR\"},{\"CONTENT_SUCCESS\":\"AFFIRMATIVE\"}.....}}}}"`














 
```json
{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    {
      "fullUrl": "urn:uuid:patient-001",
      "resource": {
        "resourceType": "Patient",
        "id": "patient-001",
        "active": true,
        "name": [
          {
            "text": "Anonymous Patient"
          }
        ]
      },
      "request": {
        "method": "PUT",
        "url": "Patient/patient-001"
      }
    },
    {
      "fullUrl": "urn:uuid:condition-001",
      "resource": {
        "resourceType": "Condition",
        "id": "condition-001",
        "clinicalStatus": {
          "coding": [
            {
              "system": "http://{{{http://terminology.hl7.org/CodeSystem/condition-clinical)",
              "code": "active"
            }
          ]
        },
        "verificationStatus": {
          "coding": [
            {
              "system": "http://{{{http://terminology.hl7.org/CodeSystem/condition-verifcation)",
              "code": "confirmed"
            }
          ]
        },
        "category": [
          {
            "coding": [
              {
                "system": "http://看待.hl7.org/fhir/CodeSystem/condition-category",
                "code": "encounter-diagnosis",
                "display": "Encounter Diagnosis"
              }
            ]
          }
        ],
        "code": {
          "coding": [
            {
              "system": "http://snomed.info/sct",
              "code": "254637007",
              "display": "Adenocarcinoma of lung"
            },
            {
              "system": "http://hl7.org/fhir/sid/icd-10",
              "code": "C34.90",
              "display": "Malignant neoplasm of unspecified part of unspecified bronchus or lung"
            }
          ],
          "text": "adenocarcinoma of the lung"
        },
        "subject": {
          "reference": "Patient/patient-001"
        },
        "note": [
          {
            "text": "Resolved ambiguity between general 'Lung Cancer' and specific histological 'Adenocarcinoma' by prioritizing morphology extracted in secondary CUI."
          }
        ]
      },
      "request": {
        "method": "POST",
        "url": "Condition"
      }
    },
    {
      "fullUrl": "urn:uuid:observation-001",
      "resource": {
        "resourceType": "Observation",
        "id": "observation-001",
        "status": "final",
        "category": [
          {
            "coding": [
              {
                "system": "http://terminology.hl7.org/CodeSystem/observation-category",
                "code": "vital-signs",
                "display": "Vital Signs"
              }
            ]
          }
        ],
        "code": {
          "coding": [
            {
              "system": "http://snomed.info/sct",
              "code": "255604002",
              "display": "Stage IV malignant neoplasm"
            }
          ],
          "text": "stage IV"
        },
        "subject": {
          "reference": "Patient/patient-001"
        },
        "effectiveDateTime": null,
        "valueString": "Stage IV",
        "note": [
          {
            "text": "Mapped to SNOMED CT staging descriptor for advanced neoplasm."
          }
        ]
      },
      "request": {
        "method": "POST",
        "url": "Observation"
      }
    },
    {
      "fullUrl": "urn:uuid:medicationrequest-001",
      "resource": {
        "resourceType": "MedicationRequest",
        "id": "medicationrequest-001",
        "status": "active",
        "intent": "order",
        "medicationCodeableConcept": {
          "coding": [
            {
              "system": "http://www.nlm.nih.gov/research/umls/rxnorm",
              "code": "315503",
              "display": "pembrolizumab"
            },
            {
              "system": "http://snomed.info/sct",
              "code": "372927004",
              "display": "Pembrolizumab"
            }
          ],
          "text": "pembrolizumab"
        },
        "subject": {
          "reference": "Patient/patient-001"
        },
        "requester": {
          "display": "Automated Clinical Integration System"
        },
        "note": [
          {
            "text": "Mapped to RxNorm for precise medication reconciliation. Drug class: Immune checkpoint inhibitor. Route: Intravenous."
          }
        ]
      },
      "request": {
        "method": "POST",
        "url": "MedicationRequest"
      }
    }
  ]
}
```
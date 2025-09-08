# Maiing-Agent
{
  "name": "Cold mailing agent",
  "nodes": [
    {
      "parameters": {},
      "type": "n8n-nodes-base.manualTrigger",
      "typeVersion": 1,
      "position": [
        -1040,
        -912
      ],
      "id": "a56957f1-1c4c-4456-ab7b-4364f50c5f1e",
      "name": "When clicking ‘Execute workflow’"
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict",
            "version": 2
          },
          "conditions": [
            {
              "id": "0de67bd6-1dd3-4848-b3e8-d38db2646cf0",
              "leftValue": "={{ $json[\"SEND STATUS\"] }}",
              "rightValue": "SENT",
              "operator": {
                "type": "string",
                "operation": "notEquals"
              }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      },
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.2,
      "position": [
        -528,
        -912
      ],
      "id": "43098159-0ee6-4eb7-b22d-12cdeb4e36dc",
      "name": "If"
    },
    {
      "parameters": {
        "documentId": {
          "__rl": true,
          "value": "1MIp8ngtZK64we8I4uwTyDBAZx_rpQfVk8twtMCGtkjU",
          "mode": "list",
          "cachedResultName": "LEAD SHEET",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1MIp8ngtZK64we8I4uwTyDBAZx_rpQfVk8twtMCGtkjU/edit?usp=drivesdk"
        },
        "sheetName": {
          "__rl": true,
          "value": "gid=0",
          "mode": "list",
          "cachedResultName": "Sheet1",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1MIp8ngtZK64we8I4uwTyDBAZx_rpQfVk8twtMCGtkjU/edit#gid=0"
        },
        "options": {}
      },
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 4.7,
      "position": [
        -768,
        -912
      ],
      "id": "184250fd-cee6-42af-8413-0f03b0629eba",
      "name": "Get row(s) in sheet",
      "alwaysOutputData": true,
      "credentials": {
        "googleSheetsOAuth2Api": {
          "id": "jR23ctAT3w2aL0Y0",
          "name": "Google Sheets account"
        }
      }
    },
    {
      "parameters": {
        "options": {}
      },
      "type": "n8n-nodes-base.splitInBatches",
      "typeVersion": 3,
      "position": [
        -288,
        -928
      ],
      "id": "74f4cecf-89fa-42f6-b76f-ceb485f39968",
      "name": "Loop Over Items"
    },
    {
      "parameters": {
        "documentId": {
          "__rl": true,
          "value": "1MIp8ngtZK64we8I4uwTyDBAZx_rpQfVk8twtMCGtkjU",
          "mode": "list",
          "cachedResultName": "LEAD SHEET",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1MIp8ngtZK64we8I4uwTyDBAZx_rpQfVk8twtMCGtkjU/edit?usp=drivesdk"
        },
        "sheetName": {
          "__rl": true,
          "value": 1236074842,
          "mode": "list",
          "cachedResultName": "Sheet2",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1MIp8ngtZK64we8I4uwTyDBAZx_rpQfVk8twtMCGtkjU/edit#gid=1236074842"
        },
        "options": {}
      },
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 4.7,
      "position": [
        208,
        -784
      ],
      "id": "aef5dde9-736c-47f8-8275-0879ea74143f",
      "name": "Get row(s) in sheet1",
      "credentials": {
        "googleSheetsOAuth2Api": {
          "id": "jR23ctAT3w2aL0Y0",
          "name": "Google Sheets account"
        }
      }
    },
    {
      "parameters": {
        "jsCode": "// Get templates from previous node\nconst templates = items.map(item => item.json);\n\nif (!templates || templates.length === 0) {\n  throw new Error('No templates found');\n}\n\n// Pick a random template\nconst index = Math.floor(Math.random() * templates.length);\nconst template = templates[index];\n\n// Handle body field with fallbacks\nconst bodyText = template.Body || template.body || template.message || \"No body provided\";\nconst bodyHtml = bodyText.replace(/\\n/g, '<br>');\n\n// Return in n8n-compatible format\nreturn [\n  {\n    json: {\n      subject: template.Subject || template.subject || \"No subject\",\n      Body: bodyHtml\n    }\n  }\n];\n"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        80,
        -1152
      ],
      "id": "41191b1f-3921-4b45-b61e-7926d73a0cfe",
      "name": "Code"
    },
    {
      "parameters": {
        "mode": "combine",
        "combineBy": "combineByPosition",
        "options": {}
      },
      "type": "n8n-nodes-base.merge",
      "typeVersion": 3.2,
      "position": [
        384,
        -1008
      ],
      "id": "5fced380-57d1-40a1-947f-fa250244348f",
      "name": "Merge"
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "d1284bdd-3746-432b-b473-f000d676e78c",
              "name": "Body",
              "value": "={{ $json.Body }} {{ $json.body.replace(\"[name]\", $json[\"Name\"] && $json[\"name\"].trim() !== '' ? $json[\"name\"].trim() : \"there\") }}",
              "type": "string"
            }
          ]
        },
        "includeOtherFields": true,
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        688,
        -1072
      ],
      "id": "84467615-0697-495f-a529-3ddda823c3d9",
      "name": "Edit Fields"
    },
    {
      "parameters": {
        "sendTo": "={{ $json.email }}",
        "subject": "={{ $json.subject }}",
        "message": "={{ $json.Body }}",
        "options": {
          "appendAttribution": false,
          "senderName": "Shankh Technology"
        }
      },
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2.1,
      "position": [
        976,
        -1024
      ],
      "id": "60ada8af-b099-4ee3-a0bf-40a900cf9169",
      "name": "Send a message",
      "webhookId": "7d7d4d61-2cd0-4e4a-bfa6-ebe3084b16d4",
      "credentials": {
        "gmailOAuth2": {
          "id": "lcp3IAmrCHTr4Oy5",
          "name": "Gmail account 2"
        }
      }
    }
  ],
  "pinData": {},
  "connections": {
    "When clicking ‘Execute workflow’": {
      "main": [
        [
          {
            "node": "Get row(s) in sheet",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "If": {
      "main": [
        [
          {
            "node": "Loop Over Items",
            "type": "main",
            "index": 0
          }
        ],
        []
      ]
    },
    "Get row(s) in sheet": {
      "main": [
        [
          {
            "node": "If",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Loop Over Items": {
      "main": [
        [],
        [
          {
            "node": "Get row(s) in sheet1",
            "type": "main",
            "index": 0
          },
          {
            "node": "Merge",
            "type": "main",
            "index": 1
          }
        ]
      ]
    },
    "Get row(s) in sheet1": {
      "main": [
        [
          {
            "node": "Code",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Code": {
      "main": [
        [
          {
            "node": "Merge",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Merge": {
      "main": [
        [
          {
            "node": "Edit Fields",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Edit Fields": {
      "main": [
        [
          {
            "node": "Send a message",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {
    "executionOrder": "v1"
  },
  "versionId": "4cbfa1c3-e7c5-4214-a743-abac9b8d05a7",
  "meta": {
    "templateCredsSetupCompleted": true,
    "instanceId": "977866f4fb3ab562f9f62deb98bf3f0908db8e765ce7049cb7b88633bdb43f96"
  },
  "id": "bL6CJ3wGAog0juWY",
  "tags": []
}

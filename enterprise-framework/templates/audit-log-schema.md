# Spec: Golden Audit Trail JSON Schema

The following schema defines the mandatory structure for all agentic logs in the O&G framework. This ensures compatibility with WORM storage and regulatory forensics.

- `metadata.asset_class` is the agent's class. `trace[].action_class` is the class of that single action. Reads and alerts to humans are Informational, so a safety alert never waits for approval.
- An executed Critical action is only valid with a Tier 3 approval and a PVS signature.
- An executed Operational action with confidence below 0.90, or with no confidence recorded, is only valid with a human approval.
- Proposed and denied actions are logged without those fields, so refusals stay on record.
- The schema checks that approval fields are present. It cannot prove that a signature is genuine; the logging service must verify that.

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "OG_Agent_Audit_Log",
  "type": "object",
  "properties": {
    "metadata": {
      "type": "object",
      "properties": {
        "session_id": { "type": "string" },
        "agent_id": { "type": "string" },
        "asset_class": { "enum": ["Informational", "Operational", "Critical"] },
        "timestamp": { "type": "string", "format": "date-time" }
      },
      "required": ["session_id", "agent_id", "asset_class", "timestamp"]
    },
    "trace": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "step": { "type": "integer" },
          "thought": { "type": "string" },
          "action": { "type": "string" },
          "action_class": { "enum": ["Informational", "Operational", "Critical"] },
          "status": { "enum": ["proposed", "denied", "executed"] },
          "tool_input": { "type": "object" },
          "tool_output": { "type": "string" },
          "confidence": { "type": "number", "minimum": 0, "maximum": 1 },
          "hitl_approval": {
            "type": "object",
            "properties": {
              "tier": { "enum": ["1", "2", "3"] },
              "approver_id": { "type": "string", "minLength": 1 },
              "approval_timestamp": { "type": "string", "format": "date-time" },
              "pvs_signature_id": { "type": "string", "minLength": 1 }
            }
          }
        },
        "required": ["step", "thought", "action", "action_class", "status"],
        "allOf": [
          {
            "if": { "properties": { "status": { "const": "executed" } } },
            "then": { "required": ["tool_output"] }
          },
          {
            "if": { "properties": { "status": { "const": "executed" }, "action_class": { "const": "Critical" } } },
            "then": {
              "required": ["hitl_approval"],
              "properties": {
                "hitl_approval": {
                  "properties": { "tier": { "const": "3" } },
                  "required": ["tier", "approver_id", "approval_timestamp", "pvs_signature_id"]
                }
              }
            }
          },
          {
            "if": {
              "properties": { "status": { "const": "executed" }, "action_class": { "const": "Operational" } },
              "not": { "properties": { "confidence": { "minimum": 0.9 } }, "required": ["confidence"] }
            },
            "then": {
              "required": ["hitl_approval"],
              "properties": {
                "hitl_approval": {
                  "properties": { "tier": { "enum": ["2", "3"] } },
                  "required": ["tier", "approver_id", "approval_timestamp"]
                }
              }
            }
          }
        ]
      }
    },
    "compliance_tag": {
      "type": "string",
      "description": "Mapping to API RP 75 or ISO 27001 section"
    }
  },
  "required": ["metadata", "trace"]
}
```

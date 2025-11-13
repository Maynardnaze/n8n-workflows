# CLAUDE.md - AI Assistant Guide for n8n-workflows Repository

> **Last Updated:** 2025-11-13
> **Purpose:** Guide AI assistants working with Telnyx + n8n voice workflow integrations

---

## 📚 Repository Overview

### Purpose
This repository contains production-ready n8n workflow definitions for handling inbound VoIP calls via Telnyx Call Control API with AI-powered data collection. The workflows use Telnyx's "Gather Using AI" feature to extract structured data from natural speech during phone calls.

### Key Use Cases
- **Lead Capture**: Automatically collect contact information from inbound calls
- **Customer Data Collection**: Gather caller information without manual agent input
- **AI-Powered IVR**: Replace traditional DTMF-based IVR systems with conversational AI
- **Speech-to-Structured-Data**: Convert natural speech into validated, structured data

### Technology Stack
- **n8n**: Workflow automation platform (Node.js-based)
- **Telnyx Call Control API v2**: VoIP/telephony platform with AI capabilities
- **Google Sheets API**: Optional data storage (OAuth2)
- **Slack Webhooks**: Optional real-time notifications
- **JavaScript**: Used in n8n Code nodes for data transformation and validation

---

## 📁 Repository Structure

```
/home/user/n8n-workflows/
├── .git/                                    # Git repository
├── README.md                                # User-facing documentation (330 lines)
├── telnyx-inbound-ai-gather.json            # Basic workflow (691 lines)
└── telnyx-inbound-ai-gather-advanced.json   # Advanced workflow (699 lines)
```

### File Descriptions

#### `README.md`
- **Target Audience**: End users, developers implementing the workflows
- **Content**: Setup instructions, configuration guide, testing examples, troubleshooting
- **Structure**: Prerequisites → Configuration → Flow Diagrams → Customization → Testing → Production Tips
- **Important Sections**:
  - Telnyx account setup checklist
  - n8n credential configuration
  - Voice customization examples
  - cURL testing commands
  - Production security recommendations

#### `telnyx-inbound-ai-gather.json`
- **Purpose**: Basic single-field email capture workflow
- **Complexity**: Beginner-friendly, minimal configuration required
- **Features**:
  - Email address capture via AI
  - Basic email format validation (regex: `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`)
  - Optional Google Sheets integration
  - Graceful call termination
- **Best For**: Simple lead capture, proof-of-concept, learning the Telnyx API

#### `telnyx-inbound-ai-gather-advanced.json`
- **Purpose**: Multi-field data capture with advanced validation
- **Complexity**: Production-grade with complex validation logic
- **Features**:
  - Multi-field capture: `first_name`, `last_name`, `email`, `phone`, `reason`
  - Completeness scoring (0-100% based on required fields)
  - Dynamic error messages tailored to missing fields
  - Agent transfer capability on validation failure
  - Optional Slack notifications
  - Optional Google Sheets integration
- **Best For**: Complex lead qualification, customer intake, service requests

---

## 🏗️ Workflow Architecture

### Event-Driven Design Pattern

Both workflows use a **webhook-based event routing architecture**:

```
Telnyx Webhook Event
    ↓
Parse Event Data
    ↓
Route by Event Type (Switch Node)
    ↓
┌───────────────┼───────────────┬──────────────────┐
↓               ↓               ↓                  ↓
call.initiated  call.answered   call.ai_gather.ended  call.hangup
```

### Key Workflow Nodes (by Type)

#### 1. **Webhook Node** (`n8n-nodes-base.webhook`)
- **ID Pattern**: `webhook-telnyx-inbound` or `webhook-telnyx-inbound-advanced`
- **Path**: `/webhook/telnyx-inbound` or `/webhook/telnyx-inbound-advanced`
- **Method**: `POST`
- **Response Mode**: `responseNode` (always respond via dedicated Response nodes)
- **Purpose**: Entry point for all Telnyx Call Control events

#### 2. **Code Node** (`n8n-nodes-base.code`)
- **ID Pattern**: `parse-webhook-data`, `process-ai-gather-results`, `validate-*`
- **Language**: JavaScript (ES6+)
- **Common Pattern**:
  ```javascript
  // Extract from webhook
  const body = $input.item.json.body || $input.item.json;
  const payload = body?.data?.payload || {};

  // Process and return
  return {
    json: {
      // structured data
    }
  };
  ```
- **Purpose**: Data transformation, validation, business logic

#### 3. **Switch Node** (`n8n-nodes-base.switch`)
- **ID Pattern**: `route-by-event-type`
- **Mode**: `rules`
- **Expression Pattern**: `={{ $json.event_type }}`
- **Output Keys**: `call_initiated`, `call_answered`, `ai_gather_ended`, etc.
- **Purpose**: Route different Telnyx events to appropriate handlers

#### 4. **HTTP Request Node** (`n8n-nodes-base.httpRequest`)
- **ID Pattern**: `telnyx-answer-call`, `telnyx-gather-ai`, `telnyx-speak`, `telnyx-hangup`, `telnyx-transfer`
- **Authentication**: Header Auth credential named `Telnyx API Key`
- **Base URL**: `https://api.telnyx.com/v2/calls/`
- **Header**: `Authorization: Bearer YOUR_TELNYX_API_KEY`
- **URL Pattern**: `https://api.telnyx.com/v2/calls/{{ $json.call_control_id }}/actions/{action}`
- **Purpose**: Execute Telnyx Call Control commands

#### 5. **Response Node** (`n8n-nodes-base.respondToWebhook`)
- **Critical**: ALWAYS respond `200 OK` to Telnyx webhooks
- **Timing**: Must respond within 10 seconds (Telnyx timeout)
- **Pattern**: One response node per event path
- **Body**: Usually `{ "status": "success" }` or empty object
- **Purpose**: Acknowledge webhook receipt, prevent retries

#### 6. **If Node** (`n8n-nodes-base.if`)
- **ID Pattern**: `validate-email`, `check-completeness`
- **Conditions**: Boolean validation checks
- **Outputs**: `true` and `false` branches
- **Purpose**: Conditional routing based on validation results

#### 7. **Google Sheets Node** (`n8n-nodes-base.googleSheets`)
- **Optional**: Can be removed if not using Sheets
- **Operation**: `Create` (append row)
- **Credential**: Google Sheets OAuth2 API
- **Column Mapping**: Dynamic based on captured fields
- **Purpose**: Persist captured data to spreadsheet

---

## 🔑 Credentials and Configuration

### Required Credentials

#### 1. Telnyx API Key
- **Type**: Header Auth
- **Credential Name in n8n**: `Telnyx API Key` (exact name expected)
- **Header Name**: `Authorization`
- **Header Value Format**: `Bearer YOUR_TELNYX_API_KEY_HERE`
- **How to Obtain**: Telnyx Portal → API Keys
- **Used By**: All HTTP Request nodes calling Telnyx API
- **Security Note**: NEVER commit API keys to git, always use n8n's credential system

#### 2. Google Sheets OAuth2 API (Optional)
- **Type**: OAuth2
- **Credential Name**: Variable (configure in Google Sheets node)
- **Scopes Required**: Google Sheets API write access
- **How to Obtain**: Google Cloud Console → Enable Sheets API → Create OAuth credentials
- **Used By**: "Save to Google Sheets" node (if enabled)
- **Can Be Removed**: Yes, delete the Google Sheets node if not needed

#### 3. Slack Webhook (Optional - Advanced Workflow Only)
- **Type**: Webhook URL
- **Format**: `https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK`
- **How to Obtain**: Slack App → Incoming Webhooks
- **Used By**: HTTP Request node posting to Slack
- **Can Be Removed**: Yes, delete the Slack notification node if not needed

### Configuration Points in Workflow JSON

When modifying workflows, these are the key configuration points:

#### Webhook Path
```json
{
  "parameters": {
    "path": "telnyx-inbound"  // Change this to customize webhook URL
  },
  "type": "n8n-nodes-base.webhook"
}
```

#### AI Greeting and Fields
```json
{
  "parameters": {
    "url": "https://api.telnyx.com/v2/calls/{{ $json.call_control_id }}/actions/gather_using_ai",
    "options": {
      "bodyParameters": {
        "parameters": [
          {
            "name": "greeting",
            "value": "Hi! Please tell me your email address."
          },
          {
            "name": "parameters",
            "value": {
              "type": "object",
              "properties": {
                "email": {
                  "type": "string",
                  "format": "email",
                  "description": "Caller's email address"
                }
              },
              "required": ["email"]
            }
          }
        ]
      }
    }
  }
}
```

#### Voice Selection
Available Polly voices (set in `gather_using_ai` payload):
- **Female**: `Polly.Joanna`, `Polly.Kendra`, `Polly.Kimberly`, `Polly.Salli`, `Polly.Amy`
- **Male**: `Polly.Matthew`, `Polly.Justin`, `Polly.Joey`, `Polly.Brian`

---

## 🎯 Development Workflows

### Workflow 1: Modifying Captured Fields

**Scenario**: User wants to capture phone number instead of email

**Steps**:
1. **Read** the workflow JSON file
2. **Locate** the "Gather Using AI" HTTP Request node (search for `gather_using_ai`)
3. **Modify** the `parameters.properties` object:
   ```json
   "properties": {
     "phone": {
       "type": "string",
       "pattern": "^\\+?[1-9]\\d{1,14}$",
       "description": "Phone number in E.164 format"
     }
   },
   "required": ["phone"]
   ```
4. **Update** validation logic in the Code node (search for `validate-` nodes)
5. **Update** Google Sheets column mapping if used
6. **Test** with cURL simulation before deploying

### Workflow 2: Adding New Event Handlers

**Scenario**: User wants to handle `call.hangup` events for logging

**Steps**:
1. **Locate** the Switch node (`route-by-event-type`)
2. **Add** new rule:
   ```json
   {
     "conditions": {
       "conditions": [
         {
           "leftValue": "={{ $json.event_type }}",
           "rightValue": "call.hangup"
         }
       ]
     },
     "outputKey": "call_hangup"
   }
   ```
3. **Create** new processing logic (Code node or HTTP Request)
4. **Add** corresponding Response node for 200 OK
5. **Connect** nodes in workflow graph

### Workflow 3: Customizing Validation Logic

**Scenario**: User wants stricter email validation in advanced workflow

**Steps**:
1. **Find** the validation Code node (ID: `validate-email` or similar)
2. **Modify** the regex pattern or add additional checks:
   ```javascript
   const email = parameters?.email || '';
   const emailRegex = /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/;
   const isValid = emailRegex.test(email);

   // Additional validation
   const hasMXRecord = checkMXRecord(email); // Custom logic

   return {
     json: {
       email: email,
       email_valid: isValid && hasMXRecord
     }
   };
   ```
3. **Test** validation with various email formats
4. **Update** error messages in Speak nodes

### Workflow 4: Adding Slack/Email Notifications

**Scenario**: User wants notification when lead is captured

**Steps**:
1. **Add** HTTP Request node after successful validation
2. **Configure** webhook or API endpoint:
   ```json
   {
     "method": "POST",
     "url": "https://hooks.slack.com/services/YOUR/WEBHOOK",
     "body": {
       "text": "New lead: {{ $json.email }}"
     }
   }
   ```
3. **Position** node in parallel or sequence with Google Sheets
4. **Add** error handling (optional)
5. **Do NOT block** the 200 OK response to Telnyx

---

## 🧪 Testing and Debugging

### Testing with cURL

The README.md contains cURL commands for simulating Telnyx webhooks. When testing:

1. **Use the actual webhook URL** from n8n (activate workflow first)
2. **Test each event type separately**:
   - `call.initiated` → Should trigger Answer Call
   - `call.answered` → Should trigger Gather Using AI
   - `call.ai_gather.ended` → Should trigger validation and response
3. **Check n8n execution logs** for errors
4. **Verify 200 OK responses** are sent

### Common Testing Scenarios

#### Test 1: Valid Email Capture
```bash
curl -X POST "https://your-n8n.com/webhook/telnyx-inbound" \
  -H "Content-Type: application/json" \
  -d '{
    "data": {
      "event_type": "call.ai_gather.ended",
      "payload": {
        "call_control_id": "test-123",
        "parameters": {
          "email": "valid@example.com"
        },
        "transcript": "My email is valid at example dot com"
      }
    }
  }'
```

#### Test 2: Invalid Email Format
```bash
curl -X POST "https://your-n8n.com/webhook/telnyx-inbound" \
  -H "Content-Type: application/json" \
  -d '{
    "data": {
      "event_type": "call.ai_gather.ended",
      "payload": {
        "call_control_id": "test-456",
        "parameters": {
          "email": "invalid-email"
        },
        "transcript": "My email is invalid-email"
      }
    }
  }'
```

### Debugging Checklist

When workflow execution fails:

- [ ] **Check n8n execution logs** (bottom panel in n8n UI)
- [ ] **Verify credentials are configured** (`Telnyx API Key`)
- [ ] **Confirm webhook is active** (green dot on Webhook node)
- [ ] **Check Telnyx API response** (errors in HTTP Request nodes)
- [ ] **Validate JSON structure** (use JSON validator on workflow files)
- [ ] **Test expression syntax** (use n8n expression tester: `{{ }}`)
- [ ] **Check node connections** (ensure all outputs are connected)
- [ ] **Verify 200 OK is always sent** (Response nodes on all paths)

---

## 📏 Key Conventions for AI Assistants

### DO's ✅

1. **Always Read Before Edit**
   - Use `Read` tool to view current workflow JSON before making changes
   - Understand the full context of surrounding nodes

2. **Preserve Node IDs**
   - Node IDs (e.g., `webhook-telnyx-inbound`) should remain stable
   - Changing IDs breaks node connections

3. **Maintain Response Nodes**
   - Every webhook event path MUST end with a Response node
   - Always respond `200 OK` to prevent Telnyx retries

4. **Use n8n Expressions Correctly**
   - Syntax: `={{ $json.field_name }}`
   - Context variables: `$json`, `$input`, `$node`, `$env`
   - Test expressions in n8n UI before committing

5. **Validate JSON Structure**
   - n8n workflow JSON must be valid
   - Use proper escaping in strings (e.g., `\\+` for regex `\+`)
   - Preserve exact indentation when editing

6. **Document Changes in README.md**
   - Update README when adding new features
   - Include configuration examples
   - Add troubleshooting steps for new functionality

7. **Test with cURL Before Production**
   - Provide cURL commands for testing changes
   - Simulate both success and failure scenarios

8. **Consider Performance**
   - Heavy processing (DB writes, external APIs) should not block 200 OK response
   - Use separate workflows or background execution for slow operations

9. **Handle Errors Gracefully**
   - Invalid data should result in friendly error messages to caller
   - Log errors for debugging but don't crash workflow
   - Always clean up calls (hangup even on errors)

10. **Follow Telnyx Best Practices**
    - Respond within 10 seconds to webhooks
    - Verify webhook signatures in production (Ed25519)
    - Use idempotency keys for critical operations

### DON'Ts ❌

1. **Don't Remove Response Nodes**
   - Telnyx will retry if no 200 OK is sent
   - This can cause duplicate processing

2. **Don't Hardcode Credentials**
   - Always use n8n credential system
   - NEVER put API keys in workflow JSON

3. **Don't Break Event Routing**
   - Switch node must handle all expected event types
   - Missing event handlers cause workflow failures

4. **Don't Modify Call Control IDs**
   - `call_control_id` is unique per call, provided by Telnyx
   - Never generate or modify these IDs

5. **Don't Block Webhook Response**
   - Google Sheets writes, Slack notifications, etc. should not delay 200 OK
   - Move slow operations after response or to separate workflow

6. **Don't Use Unsupported n8n Features**
   - Stick to node types available in standard n8n installation
   - Test custom code in n8n Code node before committing

7. **Don't Ignore Validation**
   - User input from AI gather must be validated
   - Malformed data should be caught before storage

8. **Don't Skip Error Messages**
   - Callers need clear feedback when validation fails
   - Error messages should be helpful, not technical

9. **Don't Forget Node Positioning**
   - Workflow JSON includes `position: [x, y]` for visual layout
   - Maintain reasonable spacing for readability in n8n UI

10. **Don't Commit Without Testing**
    - Always test workflow changes before git commit
    - Verify both happy path and error scenarios

---

## 🔄 Git Workflow

### Branch Strategy

- **Development Branch**: `claude/claude-md-mhxu0141ceyztsmc-01ArgKwqqfJvaU5ksVdEG4Zu`
- **Main Branch**: (not specified - check with user before merging)
- **Branch Pattern**: `claude/*` branches are for AI assistant development

### Commit Guidelines

**Good Commit Messages**:
```
Add phone number validation to advanced workflow
Update AI greeting message for clarity
Fix email regex to support plus addressing
Add Slack notification for failed validations
```

**Bad Commit Messages**:
```
Update file
Changes
Fix bug
WIP
```

**Commit Message Format**:
- **Type**: Action verb (Add, Update, Fix, Remove, Refactor)
- **Scope**: What was changed (workflow name, feature, validation, etc.)
- **Description**: Why the change was made (focus on "why" not "what")

### Files to Commit

**Always Commit**:
- `*.json` (workflow files)
- `README.md` (documentation updates)
- `CLAUDE.md` (this file when updated)

**Never Commit**:
- `.env` files (credentials)
- `credentials.json` (API keys)
- `.n8n/` directory (local n8n data)
- Personal API keys or tokens

### Git Commands for AI Assistants

```bash
# Check status
git status

# View recent commits
git log -5 --oneline

# Stage workflow changes
git add telnyx-inbound-ai-gather.json README.md

# Commit with descriptive message
git commit -m "$(cat <<'EOF'
Add retry logic for failed AI gather attempts

- Add retry counter to workflow state
- Implement exponential backoff (2s, 4s, 8s)
- Maximum 3 retry attempts before agent transfer
- Update error messages to reflect retry status
EOF
)"

# Push to development branch
git push -u origin claude/claude-md-mhxu0141ceyztsmc-01ArgKwqqfJvaU5ksVdEG4Zu
```

### Before Pushing Checklist

- [ ] Workflow JSON is valid (test import in n8n)
- [ ] README.md is updated with new features/changes
- [ ] All credentials are removed from code
- [ ] cURL test commands are provided for new features
- [ ] Git status shows only intended files
- [ ] Commit message is descriptive
- [ ] No sensitive data (API keys, phone numbers) in commit

---

## 🛠️ Common Tasks Reference

### Task: Add a New Field to Capture

1. **Modify Gather Using AI node**:
   - Update `parameters.properties` with new field
   - Add to `required` array if mandatory
   - Provide clear `description` for AI understanding

2. **Update Validation Logic**:
   - Add validation in Code node
   - Create appropriate error messages

3. **Update Data Storage**:
   - Add column to Google Sheets (if used)
   - Update column mapping in Google Sheets node

4. **Test**:
   - Create cURL test with new field
   - Verify validation works correctly

### Task: Change Voice or Greeting

1. **Find Gather Using AI node**
2. **Modify `greeting` parameter**:
   ```json
   "greeting": "Your new greeting message here"
   ```
3. **Change `voice` parameter**:
   ```json
   "voice": "Polly.Matthew"
   ```
4. **Test** with real call or Telnyx test tools

### Task: Add Agent Transfer on Failure

1. **Add HTTP Request node** after validation failure
2. **Configure transfer action**:
   ```json
   {
     "url": "https://api.telnyx.com/v2/calls/{{ $json.call_control_id }}/actions/transfer",
     "method": "POST",
     "body": {
       "to": "+15551234567"  // Agent phone number
     }
   }
   ```
3. **Add Response node** after transfer
4. **Test** transfer flow

### Task: Implement Webhook Signature Verification

1. **Find Parse Webhook Data node**
2. **Add verification code**:
   ```javascript
   const signature = $request.headers['telnyx-signature-ed25519'];
   const timestamp = $request.headers['telnyx-timestamp'];
   const publicKey = 'your-telnyx-public-key';

   // Implement Ed25519 verification
   // See: https://developers.telnyx.com/docs/v2/development/webhooks#verify-webhooks

   if (!isValidSignature(signature, timestamp, publicKey)) {
     throw new Error('Invalid webhook signature');
   }
   ```
3. **Test** with real Telnyx webhooks

### Task: Add Custom Validation Logic

1. **Locate validation Code node**
2. **Implement validation function**:
   ```javascript
   const validate = (data) => {
     const errors = [];

     // Custom validation rules
     if (data.email && !isValidDomain(data.email)) {
       errors.push('Email domain not allowed');
     }

     if (data.phone && !isUSNumber(data.phone)) {
       errors.push('Only US phone numbers accepted');
     }

     return {
       valid: errors.length === 0,
       errors: errors
     };
   };

   const result = validate($json.parameters);
   ```
3. **Update error message logic**
4. **Test** with various inputs

---

## 📖 Telnyx API Reference

### Common Endpoints

| Action | Endpoint | Method | Body Example |
|--------|----------|--------|--------------|
| Answer Call | `/v2/calls/{call_control_id}/actions/answer` | POST | `{}` |
| Gather Using AI | `/v2/calls/{call_control_id}/actions/gather_using_ai` | POST | `{ "greeting": "...", "parameters": {...} }` |
| Speak | `/v2/calls/{call_control_id}/actions/speak` | POST | `{ "payload": "Hello", "voice": "Polly.Joanna" }` |
| Hangup | `/v2/calls/{call_control_id}/actions/hangup` | POST | `{}` |
| Transfer | `/v2/calls/{call_control_id}/actions/transfer` | POST | `{ "to": "+15551234567" }` |

### Webhook Events

| Event Type | When Triggered | Payload Fields |
|------------|----------------|----------------|
| `call.initiated` | Inbound call received | `call_control_id`, `from`, `to`, `direction` |
| `call.answered` | Call answered successfully | `call_control_id`, `state` |
| `call.ai_gather.ended` | AI gather completed | `parameters`, `transcript`, `status` |
| `call.ai_gather.partial_results` | Streaming results during gather | `partial_parameters`, `interim_transcript` |
| `call.hangup` | Call ended | `call_control_id`, `hangup_cause` |

---

## 🔗 Important Links

- **Telnyx Call Control API**: https://developers.telnyx.com/docs/api/call-control
- **Telnyx Gather Using AI**: https://developers.telnyx.com/api/call-control/call-gather-using-ai
- **n8n Webhook Documentation**: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/
- **n8n Code Node**: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.code/
- **Standard Webhooks**: https://www.standardwebhooks.com/
- **Telnyx Webhook Verification**: https://developers.telnyx.com/docs/v2/development/webhooks#verify-webhooks

---

## 💡 Tips for AI Assistants

### When User Asks to "Add a Feature"

1. **Clarify requirements** first (which workflow? what data? where to store?)
2. **Check if similar functionality exists** in the other workflow
3. **Plan the changes** before editing:
   - New nodes needed?
   - Validation logic?
   - Error handling?
   - Testing approach?
4. **Make changes incrementally**:
   - One logical change at a time
   - Test after each change
   - Commit working states

### When User Reports a Bug

1. **Gather information**:
   - Which workflow?
   - What event type?
   - What was expected vs. actual behavior?
   - Any error messages?
2. **Reproduce the issue**:
   - Create cURL test case
   - Check n8n execution logs
3. **Fix and test**:
   - Make minimal change to fix bug
   - Test both success and failure cases
   - Update documentation if needed

### When User Wants to Customize

1. **Identify customization point**:
   - Greeting message?
   - Captured fields?
   - Validation rules?
   - Integration endpoints?
2. **Provide example code/JSON**
3. **Explain trade-offs** (e.g., more fields = longer call time)
4. **Suggest testing approach**

### When User Needs Help Understanding

1. **Start with README.md** (user-friendly documentation)
2. **Provide specific examples** from the workflow JSON
3. **Use flow diagrams** to explain logic
4. **Link to official documentation** for deep dives
5. **Offer to show actual code** from nodes

---

## 🚨 Production Readiness Checklist

Before deploying to production, ensure:

### Security
- [ ] Webhook signature verification implemented (Ed25519)
- [ ] API credentials stored in n8n credential system (not hardcoded)
- [ ] HTTPS enabled for webhook endpoint
- [ ] Rate limiting configured (if high volume expected)
- [ ] Input validation on all user-provided data

### Reliability
- [ ] All event paths end with 200 OK response
- [ ] Error handling for API failures
- [ ] Timeout handling for slow operations
- [ ] Retry logic for transient failures
- [ ] Graceful degradation when integrations fail

### Observability
- [ ] Execution logging enabled in n8n
- [ ] Error notifications configured (email/Slack)
- [ ] Monitoring for webhook failures
- [ ] Call metrics tracking (success rate, validation failures, etc.)
- [ ] Alerting for critical failures

### Data Quality
- [ ] All captured fields validated
- [ ] Data stored in secure location
- [ ] PII handling compliant with regulations
- [ ] Data retention policy implemented
- [ ] Backup strategy for stored data

### User Experience
- [ ] Clear, friendly voice prompts
- [ ] Helpful error messages when validation fails
- [ ] Reasonable timeout for AI gather (30-60s)
- [ ] Fallback to agent transfer option
- [ ] Confirmation of captured data to caller

---

## 📝 Version History

| Date | Version | Changes |
|------|---------|---------|
| 2025-11-13 | 1.0 | Initial CLAUDE.md creation - comprehensive guide for AI assistants |

---

## 🤝 Contributing Guidelines for AI Assistants

When making changes to this repository:

1. **Read this entire CLAUDE.md file** before starting work
2. **Review README.md** to understand user-facing documentation
3. **Test all changes** with cURL before committing
4. **Update README.md** if adding user-facing features
5. **Update this CLAUDE.md** if adding new conventions or patterns
6. **Commit with descriptive messages** following the format above
7. **Push to the designated branch** (`claude/*` pattern)
8. **Provide testing instructions** to the user

---

**Remember**: This repository is production code used for real phone calls. Always prioritize reliability, security, and user experience over feature complexity. When in doubt, ask the user for clarification before making changes.

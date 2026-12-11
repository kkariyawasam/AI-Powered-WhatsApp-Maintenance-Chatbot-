# AI-Powered-WhatsApp-Maintenance-Chatbot-
AI-powered WhatsApp chatbot prototype for property maintenance requests, built with n8n, OpenAI, and MySQL. Features conversation management, input validation, automated ticket creation, and error handling. Tested using Python and DeepEval.


# Whatsapp chatbot for complains

This README describes the active n8n staging workflow named **`Whatsapp chatbot for complains`**.

## Purpose

The workflow receives resident text messages from Meta WhatsApp Cloud API and guides the resident through creating a property complaint/ticket. It uses OpenAI only to interpret natural language. Validation, state transitions, authorization rules, confirmation, and ticket creation are handled deterministically by workflow code and MySQL.

## Main processing flow

```text
Meta webhook
  -> Normalize incoming WhatsApp message
  -> Load fictional staging resident
  -> Load conversation state and category configuration
  -> OpenAI structured extraction
  -> Deterministic validation
  -> Deterministic state machine
  -> Save and verify conversation state
  -> Ticket, status, handoff, or normal reply branch
  -> Shared Meta WhatsApp sender workflow
```

### Responsibilities

- **Normalize Incoming** converts Meta's nested webhook payload into the internal message format. The normalized WhatsApp number becomes the conversation `session_id`.
- **Extract Message Meaning** uses OpenAI structured output to interpret intent and extract supplied information.
- **Context-Aware Input Validator** validates information against the current question and configured categories.
- **Deterministic State Machine** selects the next action and asks only for missing information.
- **Save Evaluation State** persists structured conversation state with optimistic-concurrency protection.
- Ticket and handoff branches verify database writes before reporting success.
- **Prepare WhatsApp Reply** passes the final text to the shared WhatsApp sending workflow.

## Supported staging behaviour

- Greeting and starting a complaint
- Heating, plumbing, electricity, and general-inquiry categories
- Apartment selection from authorized staging apartments
- Multiple details supplied in one message
- Invalid, irrelevant, and uncertain responses
- Corrections to collected information
- Explicit confirmation before ticket creation
- Cancellation and `START OVER`
- Ticket creation with `EVAL-...` references
- Human handoff and handoff-status lookup
- Retry limits and automatic handoff
- Conversation state stored separately from permanent ticket records

## Conversation handling

| Situation | Current behavior |
|---|---|
| Customer gives an invalid apartment | Rejects it and displays the authorized staging apartments. |
| Customer gives an unclear response | Requests clarification without advancing the conversation. |
| Customer provides several details in one message | Extracts and validates the individual fields. |
| Customer changes previously provided information | Updates the relevant field while preserving unrelated valid details. |
| Customer repeatedly gives invalid answers | Creates a human-assistance handoff after the configured retry limit. |
| Customer gives incomplete information | Asks for the next required field. |
| Customer says something unexpected during confirmation | Interprets approval, rejection, correction, or ambiguity and does not create the ticket without clear approval. |
| Customer sends `START OVER` | Clears the current conversation draft. |
| Meta redelivers the same confirmed message | Ticket creation is protected using the source message ID. |

Duplicate protection applies only to repeated delivery of the same source message. A new WhatsApp message describing the same complaint is not treated as a semantic duplicate and may create another ticket after confirmation.


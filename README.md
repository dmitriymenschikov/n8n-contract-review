# Contract review with n8n and Ollama

A small, runnable adaptation of an internal document review workflow. It demonstrates how I split a task between deterministic checks and a local model, validate coverage, and route incomplete results to a person. All examples are fictional.

## Try it in a minute

Import **demo.json** into n8n and execute manually. Inspect **Validate and report**. The example returns **REVIEW_FINDINGS** with two issues (missing currency and a repeated word). The replies are fixed test fixtures. Editing the document in this mode will not change the simulated answers.

With Node.js 22 you can also run **node test.cjs** without dependencies. It executes the actual Code node bodies with simulated n8n inputs. It does not require n8n, credentials or a model.

## Run local inference

1. Install Ollama, run **ollama pull qwen3.5:9b** and start the local service.
2. Import **ollama.json**. The HTTP Request node calls the local chat endpoint on port 11434. For a container, change the loopback hostname to the private address of your Ollama service reachable from n8n.
3. Run manually with the synthetic sample. Replace the sample node with one item containing a string in **text** or **data** to try other synthetic inputs. Model output will vary. Do not use private documents on a shared instance.

## Design

Manual input → rule checklist and proofreading chunks → model replies → validation → human review

* Reject blank input, multiple documents and text longer than 12,000 UTF-16 units. Flag unresolved placeholders.
* Check five sample requirements against the whole document. Proofread chunks of up to 3,000 code points. A boundary can split a sentence.
* Match task IDs and verify every rule exactly once. Malformed, incomplete or duplicate replies produce **INCOMPLETE**. HTTP failures stop the run. Neither outcome approves a contract.
* Escape findings before HTML rendering. No email, ERP writes, external logging or credentials are included.

## What this demonstrates

The original design used email attachments and internal review rules. This public version replaces both with a synthetic input and generic checks. The same coverage checks could flag incomplete CRM enrichment before a lead reaches sales. It is a document review demo, not a deployed marketing integration.

Tests cover local JavaScript and simulated replies. Live n8n import, Ollama behavior and model accuracy require separate evaluation. A complete response can still be wrong. All decisions remain with a reviewer.

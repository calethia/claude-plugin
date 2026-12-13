# AI questions in a policy (`calethia.ai`)

Some compliance facts appear only in a screenshot of an admin page or in the text of a
document. `calethia.ai` lets a policy ask a model to read such a fact into a typed
observation. **The model reads facts. The Python code of the policy decides pass or fail.**
Never ask the model for a verdict, and never turn a model answer into a finding without a
Python comparison.

Use `calethia.ai` only when no provider facade or context reads the fact. An API value is
always better evidence than a screenshot. Install `calethia>=0.8.0`, the first release with
`calethia.ai`, with the extra for the model provider. A screenshot policy also needs the browser extra:

```bash
pip install 'calethia[ai-anthropic]'   # or ai-openai, ai-gemini, or ai for all three
pip install 'calethia[browser]'
playwright install chromium
```

## Penpot browser functionality demonstration

The reviewed `sdk/examples/penpot_webgl_disabled.py` deliberately demonstrates screenshot interpretation.
The [Penpot guide](https://docs.calethia.ai/integrations/penpot) covers the separate `browser:penpot_demo` password connection.
Keep `login="penpot_demo"`, `egress=["design.penpot.app"]`, and `AiRequirement(max_calls=1, min_confidence=0.9)` unchanged.
Use the `BrowserContext` compatibility form for the scripted login and read-only options capture.
Do not replace the screenshot with the native renderer property in this demonstration.
The collector takes no login screenshot and never changes the WebGL preference.
Python passes only visible, explicitly disabled, consistent facts; enabled fails, and unknown or low-confidence facts require review.
Return immediately when `ai.ask` returns `None`. Credential, login, capture, model, schema, and gateway failures remain ERROR.
Keep the screenshot, trace, and interpretation on the signed evidence path.
The WebGL preference has no security-framework mapping and stays outside customer onboarding bundles.
The real password account belongs only to Acme on Demo. A full reset requires manual reconnection.

## Worked example: a settings toggle

The policy captures the portal security page and asks whether the "Require SSO for all
members" toggle is on. The schema names the one fact. The Python code compares it.

```python
# policies/portal_sso_required.py
from pydantic import BaseModel, ConfigDict, Field

from calethia import Result, Severity, ai, policy
from calethia.ai import AiRequirement
from calethia.browser import BrowserContext, Screenshot, WaitFor
from calethia.frameworks import SOC2


class SsoToggle(BaseModel):
    """The Require SSO for all members toggle on the portal security settings page."""

    model_config = ConfigDict(frozen=True, extra="forbid")

    sso_required: bool | None = Field(
        description="Whether the Require SSO for all members toggle is on. Null when the page does not show it."
    )


@policy(
    id="portal.security.sso_required",
    name="Portal Requires SSO for All Members",
    severity=Severity.HIGH,
    frameworks=[SOC2("CC6.1")],
    ai=AiRequirement(min_confidence=0.9),
)
def check_sso_required(ctx: BrowserContext) -> Result:
    """Pass only when the security page shows the Require SSO toggle switched on."""
    page = ctx.capture(
        "https://admin.example.com/settings/security",
        (WaitFor("#require-sso"), Screenshot(full_page=True)),
    )
    toggle = ai.ask(page, "Is the Require SSO for all members toggle switched on?", SsoToggle)
    if toggle is None:
        # ai.ask already recorded a needs_review or an error finding for the page.
        return ctx.result()
    if toggle.sso_required is True:
        ctx.pass_(page.to_resource(), "The Require SSO toggle is on")
    elif toggle.sso_required is False:
        ctx.fail(page.to_resource(), "The Require SSO toggle is off")
    else:
        ctx.fail(page.to_resource(), "The security page does not show the Require SSO toggle")
    return ctx.result()
```

The example shows each rule of this page:

- `ai=AiRequirement(...)` declares AI use. Without it, lint reports CAL028 and the call
  raises `AiNotConfiguredError` at run time, so the policy is ERROR.
- The schema is a frozen Pydantic model with `extra="forbid"`. Each field has no default
  and the type `X | None`. The class docstring and each `description` become the JSON
  schema that the model receives, so describe the fact and its unit there.
- `ai.ask` returns `None` after it records a finding itself. Record no other finding for
  that resource. A policy that reads one resource returns `ctx.result()` at once; a policy
  that loops over several resources continues with the next one.
- A `None` field means that the input does not show the fact. The policy decides what an
  unknown fact means. Unknown never passes.
- The `True` comparison is in Python. A model output never becomes a pass by itself.

A screenshot policy is a compatibility context policy, so it uses the `ctx` finding
helpers. Run it locally with the portal host allowed:

```bash
export ANTHROPIC_API_KEY=...   # your own key, never in a file
calethia run policies/portal_sso_required.py --preflight
calethia run policies/portal_sso_required.py --var allowed_hosts=admin.example.com
```

## Declare AI use

`@policy(ai=AiRequirement(...))` is keyword-only. The runtime binds a model client only for
a policy with this declaration. `AiRequirement` has four fields:

| Field | Default | Effect |
| --- | --- | --- |
| `model` | `None` | The model id. `None` uses the `ai:` section of `config/calethia.yaml`, then the provider default. |
| `max_tokens` | `None` | The output token limit for one call. `None` uses the `ai:` section, then the provider default. |
| `max_calls` | `20` | The most model calls in one policy run, from 1 to 1,000. |
| `min_confidence` | `0.9` | The lowest confidence, from 0 to 1, that returns an observation. |

An out-of-range value raises `ValueError` when the policy module is imported.

Each policy run has three caps. A run makes at most `max_calls` calls. Each call may spend
`max_tokens` output tokens plus a 34,368-token input allowance, and the run spends at most
`max_calls` times that sum. Each call waits at most 180 seconds.
A call past a cap raises `AiCapExceededError`, an `AiRateLimitedError` whose `cap` attribute
is `max_tokens`, `max_calls`, or `call_timeout`. The cap stays hit for the rest of the run.

## Ask and interpret

- `ai.ask(target, question, schema, min_confidence=None, *, resource=None)` answers a
  question about a target. The question must not be blank and has at most 2,000 characters.
- `ai.interpret(target, schema, min_confidence=None, *, resource=None)` is `ask` without a
  question. The field descriptions tell the model what to read.

A `calethia.browser.Capture` target sends the screenshot and the page text, and the default
resource is the capture page. A `str` target sends the text, and `resource=` is required
because the SDK cannot infer the resource. Each resource takes one AI interpretation in a
run. After a call that returned an observation or recorded a `needs_review` finding, a
second call for the same resource raises `ValueError`, so read every fact of one resource
with one schema.

## Reserved fields

Every observation carries two reserved fields. A schema that declares neither field gets
both from the SDK at run time:

| Field | Type | Meaning |
| --- | --- | --- |
| `confidence` | `float` | The model's own estimate, from 0 to 1, that every other field is correct. |
| `cited_region` | `BBox \| None` | The rectangle of the screenshot, in pixels, that shows the facts. `None` for a text input. |

A type checker still sees the plain schema. When the policy code reads a reserved field,
subclass `calethia.ai.Observation` instead of `BaseModel`. A schema that declares one of
the reserved fields must subclass `Observation`. Otherwise the call raises
`ObservationSchemaError`, and the message names the fix. A field with a default, an
`Observation` subclass that is not frozen, or a class that is not a Pydantic model raises
the same error.

## `min_confidence` and the review gate

An observation below the threshold never reaches the policy code. `ai.ask` records a
`needs_review` finding with the message `confidence below threshold`, and the finding
details hold `confidence` and `min_confidence`. A person must decide the finding. The
threshold is the first value that is set:

1. The `min_confidence` argument of the call.
2. The `min_confidence` of the policy's `AiRequirement`.
3. `0.9`.

Set the threshold for the risk of the control. Never lower it to clear a NEEDS_REVIEW
result. An ERROR or a FAIL finding sets the policy status first. Without either, a
`needs_review` finding makes the policy NEEDS_REVIEW, and `calethia run` exits with code `3`.

A failed call records an `error` finding with the message
`AI interpretation failed: <reason>`, so the policy is ERROR. The reason is one of
`not_configured`, `rate_limited`, `cap_exceeded`, `model_error`, `schema_invalid`, or
`image_missing`. A `cap_exceeded` finding names the cap in its message, for example
`AI interpretation failed: cap_exceeded (max_calls)`, and in `details["cap"]`.

## Model configuration and keys

The optional `ai:` section of `config/calethia.yaml` selects the provider. The section never
holds a key:

```yaml
schema_version: 1
ai:
  provider: anthropic        # anthropic, openai, gemini, bedrock, or vertex
  model: claude-sonnet-5-5   # optional
  max_tokens: 4096           # optional
```

`calethia run` reads `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, or `GEMINI_API_KEY` for the
configured provider only. Without an `ai:` section the provider is `anthropic`. A missing
key or extra stops the run with exit code `2` before any policy executes. `bedrock` reads
no key: the AWS credential chain signs each call, and the region comes from `AWS_REGION`,
`AWS_DEFAULT_REGION`, or the `AWS_PROFILE` profile. Outside the US commercial regions,
set `model` to an inference profile id for the region. `vertex` reads no key: Google
Application Default Credentials sign each call, `GOOGLE_CLOUD_PROJECT` names the project, and
`GOOGLE_CLOUD_LOCATION` names the location (default `global`). Install
`calethia[ai-vertex]`. A missing project stops the run with exit code `2`. The hosted runtime sends each AI call
through the Calethia LLM gateway with a per-run token, and the evaluator holds no provider
key. The gateway charges each call to the run's token budget. An install without the gateway
binds no client, so a hosted run of an AI policy is ERROR with `AiNotConfiguredError`.

## Test an AI policy

A unit test binds a fake client with `ai.bind_ai_client` and never calls a model. The fake
returns an `AiResponse` that holds a validated schema instance. A subclass of
`BrowserContext` returns a fixed capture, so the test opens no browser:

```python
# tests/test_portal_sso_required.py
from calethia import ai
from calethia.browser import ActionTrace, BrowserContext, BrowserContextConfig, Capture
from calethia.testing import assert_needs_review, assert_policy_fails, assert_policy_passes, run_policy
from calethia.types import Severity

from policies.portal_sso_required import check_sso_required


class FixedClient:
    def __init__(self, payload):
        self.payload = payload

    def generate_text(self, prompt, schema):
        return ai.AiResponse(output=schema.model_validate(self.payload), model_id="test-model")

    def interpret_image(self, image_png, prompt, schema):
        return self.generate_text(prompt, schema)


class FixedPage(BrowserContext):
    def capture(self, start_url, steps, login=None):
        png = b"\x89PNG\r\n\x1a\n" + b"\x00" * 32
        return Capture(png=png, dom_text="", final_url=start_url, trace=ActionTrace((), ()), account_id="acme")


def _run(payload):
    context = FixedPage(BrowserContextConfig(
        policy_id="portal.security.sso_required", policy_name="Portal Requires SSO for All Members",
        severity=Severity.HIGH, account_id="acme", allowed_hosts=("admin.example.com",),
    ))
    with ai.bind_ai_client(FixedClient(payload)):
        return run_policy(check_sso_required, context=context)


def test_toggle_on_passes():
    assert_policy_passes(_run({"sso_required": True, "confidence": 0.97, "cited_region": None}))


def test_toggle_off_fails():
    assert_policy_fails(_run({"sso_required": False, "confidence": 0.97, "cited_region": None}))


def test_low_confidence_needs_review():
    assert_needs_review(_run({"sso_required": True, "confidence": 0.4, "cited_region": None}))
```

Test the low-confidence path in every AI policy. It proves that a doubtful read never
becomes a pass.

## What is recorded

Each successful call records an `ai_interpreted` record under every finding of the
resource: `model_id`, `prompt_sha256`, `schema_sha256`, the full `observation`,
`confidence`, `cited_region`, the token counts, `interpreted_at`, and the `question` of an
`ask`. An auditor uses `cited_region` to find the fact in the screenshot. A local
`calethia run` writes the result without a signature.

## Limits and anti-patterns

- Never ask the model "is this compliant?" or put a pass or fail field in the schema. Ask
  for the fact, and compare it in Python.
- Never catch the `None` return to record a pass, and never record a second finding for
  that resource.
- Never lower `min_confidence` to turn NEEDS_REVIEW into PASS.
- Never put a key in `config/calethia.yaml` or in the policy file.
- Text on a captured page or in a document can still change the observation and the
  confidence. The confidence is the model's own estimate, not a calibrated probability.
  Read targets that you trust, and review a sample of the observations.
- `calethia.browser.interpret` is a separate path that needs no `ai=` declaration and
  ignores the `ai:` section. The rules on this page apply to `ai.ask` and `ai.interpret`.

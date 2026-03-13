Welcome to the kaapi-backend wiki!
<html><head></head><body><h1>Gemini TTS 500 INTERNAL Error — Diagnostic Guide</h1>
<h2>Error Signature</h2>
<pre><code>google.genai.errors.ServerError: 500 INTERNAL.
{'error': {'code': 500, 'message': 'An internal error has occurred.
Please retry or report in https://developers.generativeai.google/guide/troubleshooting',
'status': 'INTERNAL'}}
</code></pre>
<hr>
<h2>Root Causes</h2>
<h3>1. Outdated <code>google-genai</code> SDK</h3>
<p><strong>Symptoms:</strong> TTS calls that previously worked start failing with 500 across all languages/voices.</p>
<p><strong>Fix:</strong></p>
<pre><code class="language-bash">uv add google-genai --upgrade
</code></pre>
<p><strong>Why:</strong> Google frequently updates the Gemini API. Older SDK versions may send request formats the API no longer accepts, resulting in opaque 500s instead of proper deprecation errors.</p>
<hr>
<h3>2. Unsupported Language Code</h3>
<p><strong>Symptoms:</strong> 500 only for specific languages (e.g., <code>od-IN</code> for Odia).</p>
<p><strong>Diagnosis:</strong> Check if the language code is in the supported list:</p>
<p><code>en-IN</code>, <code>hi-IN</code>, <code>bn-IN</code>, <code>ta-IN</code>, <code>te-IN</code>, <code>mr-IN</code>, <code>gu-IN</code>, <code>kn-IN</code>, <code>ml-IN</code>, <code>pa-IN</code>, <code>sd-IN</code></p>
<p><strong>Fix:</strong> Use a supported BCP-47 language code, or omit language entirely to let Gemini auto-detect from the text script.</p>
<hr>
<h3>3. Invalid Voice + Language Combination</h3>
<p><strong>Symptoms:</strong> 500 with a valid language but specific voice.</p>
<p><strong>Diagnosis:</strong> Not all Gemini voices support all languages. Current supported voices: <code>Kore</code>, <code>Orus</code>, <code>Leda</code>, <code>Charon</code>.</p>
<p><strong>Fix:</strong> Try a different voice (default: <code>Kore</code>) or test the combination in Google AI Studio.</p>
<hr>
<h3>4. Deprecated or Renamed Model</h3>
<p><strong>Symptoms:</strong> 500 across all requests regardless of language/voice.</p>
<p><strong>Diagnosis:</strong> Gemini TTS models are in preview and may be renamed or rotated. Current known models:</p>
<ul>
<li><code>gemini-2.5-pro-preview-tts</code></li>
<li><code>gemini-2.5-flash-preview-tts</code></li>
</ul>
<p><strong>Fix:</strong> Verify model availability at <a href="https://ai.google.dev/gemini-api/docs/models/gemini">Gemini model docs</a> and update <code>SUPPORTED_MODELS</code> in <code>app/models/llm/request.py</code>.</p>
<hr>
<h2>Quick Triage Checklist</h2>

Step | Action | Pass?
-- | -- | --
1 | Update google-genai SDK to latest | ☐
2 | Test with model=gemini-2.5-flash-preview-tts, voice=Kore, language=en-IN | ☐
3 | If step 2 works, narrow down by changing one param at a time | ☐
4 | If step 2 fails, check Google AI Status for outages | ☐
5 | Test directly in Google AI Studio to isolate SDK vs API issue | ☐

</body></html># Gemini TTS 500 INTERNAL Error — Diagnostic Guide

## Error Signature

```
google.genai.errors.ServerError: 500 INTERNAL.
{'error': {'code': 500, 'message': 'An internal error has occurred.
Please retry or report in https://developers.generativeai.google/guide/troubleshooting',
'status': 'INTERNAL'}}
```

---

## Root Causes

### 1. Outdated `google-genai` SDK

**Symptoms:** TTS calls that previously worked start failing with 500 across all languages/voices.

**Fix:**
```bash
uv add google-genai --upgrade
```

**Why:** Google frequently updates the Gemini API. Older SDK versions may send request formats the API no longer accepts, resulting in opaque 500s instead of proper deprecation errors.

---

### 2. Unsupported Language Code

**Symptoms:** 500 only for specific languages (e.g., `od-IN` for Odia).

**Diagnosis:** Check if the language code is in the supported list:

`en-IN`, `hi-IN`, `bn-IN`, `ta-IN`, `te-IN`, `mr-IN`, `gu-IN`, `kn-IN`, `ml-IN`, `pa-IN`, `sd-IN`

**Fix:** Use a supported BCP-47 language code, or omit language entirely to let Gemini auto-detect from the text script.

---

### 3. Invalid Voice + Language Combination

**Symptoms:** 500 with a valid language but specific voice.

**Diagnosis:** Not all Gemini voices support all languages. Current supported voices: `Kore`, `Orus`, `Leda`, `Charon`.

**Fix:** Try a different voice (default: `Kore`) or test the combination in Google AI Studio.

---

### 4. Deprecated or Renamed Model

**Symptoms:** 500 across all requests regardless of language/voice.

**Diagnosis:** Gemini TTS models are in preview and may be renamed or rotated. Current known models:
- `gemini-2.5-pro-preview-tts`
- `gemini-2.5-flash-preview-tts`

**Fix:** Verify model availability at [[Gemini model docs](https://ai.google.dev/gemini-api/docs/models/gemini)](https://ai.google.dev/gemini-api/docs/models/gemini) and update `SUPPORTED_MODELS` in `app/models/llm/request.py`.

---

## Quick Triage Checklist

| Step | Action | Pass? |
|------|--------|-------|
| 1 | Update `google-genai` SDK to latest | ☐ |
| 2 | Test with `model=gemini-2.5-flash-preview-tts`, `voice=Kore`, `language=en-IN` | ☐ |
| 3 | If step 2 works, narrow down by changing one param at a time | ☐ |
| 4 | If step 2 fails, check [[Google AI Status](https://status.cloud.google.com/)](https://status.cloud.google.com/) for outages | ☐ |
| 5 | Test directly in [[Google AI Studio](https://aistudio.google.com/)](https://aistudio.google.com/) to isolate SDK vs API issue | ☐ |

---

## Key Files

| Purpose | Path |
|---------|------|
| TTS provider | `app/services/llm/providers/gai.py` → `_execute_tts` |
| Language map | `app/services/llm/mappers.py` → `BCP47_LOCALE_TO_GEMINI_LANG` |
| Defaults & models | `app/models/llm/request.py` → `DEFAULT_TTS_MODEL`, `SUPPORTED_MODELS` |

Relevant sources https://github.com/google/adk-python/issues/1113
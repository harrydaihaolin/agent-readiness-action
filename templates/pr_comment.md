## Agent Readiness — PR comment template

Use this template when posting scan results on a pull request.
Substitute `{{ ... }}` placeholders with values from the JSON scan output.

---

### Score: {{ overall_score }}/100 ({{ grade }})

| Pillar | Score |
|---|---|
| Cognitive Load | {{ pillar_scores.cognitive_load }} |
| Feedback | {{ pillar_scores.feedback }} |
| Flow | {{ pillar_scores.flow }} |
| Safety | {{ pillar_scores.safety }} |
| Ontology | {{ pillar_scores.ontology }} |

> **Note:** Pillar previously called **Coordination** — now **Ontology**.
> During the M5 → M6 deprecation window the scanner emits both
> `pillar_scores.ontology` and `pillar_scores.coordination` (aliased to the
> same value). Prefer `ontology` in new integrations.

{% if top_findings %}
#### Top findings

{% for finding in top_findings %}
- **{{ finding.pillar }}** — {{ finding.message }}
{% endfor %}
{% endif %}

---

*Scanned with [agent-readiness-action](https://github.com/harrydaihaolin/agent-readiness-action)*

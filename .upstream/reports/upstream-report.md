# Upstream Update Report — 2026-12-02

This report is generated automatically. It does not merge upstream changes.

## Summary

| Source | Previous | Current | Relevant files | Suggested action |
|---|---:|---:|---:|---|
| agent-style | `d1bdb0fa` | `bec03e7e` | 3 | review-required |
| research-paper-writing-skills | `77e7c2c1` | `77e7c2c1` | 0 | ignore |
| academic-research-skills | `f2d109ea` | `e463920b` | 60 | review-required |
| humanizer | `0ef9fe5b` | `a32f2440` | 2 | selective-port |

Relevant changed files: **65**

## Recommended Decision Vocabulary

- `ignore`: The upstream change does not affect this suite.
- `port`: Adapt the idea/checklist/template into the local skill suite.
- `vendor`: Keep the upstream file as a reference artifact without rewriting local skills yet.
- `defer`: Revisit in the next maintenance cycle.

## agent-style

- Repository: `yzhao062/agent-style`
- Branch: `main`
- Policy: `review-carefully`
- Risk level: `high`
- Reason: Style rules and executable review logic may change. Port ideas selectively; do not auto-merge.

Relevant file status counts: modified: 3.

### Relevant Changed Files

| Status | File |
|---|---|
| modified | `packages/npm/data/skills/style-review/SKILL.md` |
| modified | `packages/pypi/agent_style/data/skills/style-review/SKILL.md` |
| modified | `skills/style-review/SKILL.md` |

### Local Areas to Review

- `skills/en/paper-writing-en/`
- `skills/tr/tez-yazimi-tr/`
- `skills/en/paper-review-en/`

Suggested action: review rule changes and executable detector changes separately. Do not auto-port Python/NPM behavior into Turkish thesis skills without manual adaptation.

## research-paper-writing-skills

- Repository: `Master-cai/Research-Paper-Writing-Skills`
- Branch: `main`
- Policy: `selective-port`
- Risk level: `medium`
- Reason: Section-level paper writing guides and templates may improve. Port structure and checklists manually.

No upstream commit change since the last snapshot.

## academic-research-skills

- Repository: `Imbad0202/academic-research-skills`
- Branch: `main`
- Policy: `selective-port`
- Risk level: `high`
- Reason: Large academic writing pipeline. Track architecture, integrity protocols, review gates, and shared schemas; adapt to Turkish thesis workflow manually.

Relevant file status counts: added: 1, modified: 59.

### Relevant Changed Files

| Status | File |
|---|---|
| modified | `CHANGELOG.md` |
| modified | `README.md` |
| modified | `academic-paper-reviewer/SKILL.md` |
| modified | `academic-paper-reviewer/agents/devils_advocate_reviewer_agent.md` |
| modified | `academic-paper-reviewer/agents/domain_reviewer_agent.md` |
| modified | `academic-paper-reviewer/agents/editorial_synthesizer_agent.md` |
| modified | `academic-paper-reviewer/agents/eic_agent.md` |
| modified | `academic-paper-reviewer/agents/field_analyst_agent.md` |
| modified | `academic-paper-reviewer/agents/methodology_reviewer_agent.md` |
| modified | `academic-paper-reviewer/agents/perspective_reviewer_agent.md` |
| modified | `academic-paper-reviewer/examples/hei_paper_review_example.md` |
| modified | `academic-paper-reviewer/examples/interdisciplinary_review_example.md` |
| modified | `academic-paper-reviewer/examples/subclaim_decomposition_example.md` |
| modified | `academic-paper-reviewer/references/re_review_mode_protocol.md` |
| modified | `academic-paper-reviewer/references/review_panel_provenance_protocol.md` |
| modified | `academic-paper-reviewer/references/reviewer_sprint_prompt_source.md` |
| modified | `academic-paper-reviewer/references/sprint_contract_protocol.md` |
| modified | `academic-paper-reviewer/references/top_journals_by_field.md` |
| added | `academic-paper-reviewer/templates/author_letter_template.md` |
| modified | `academic-paper-reviewer/templates/editorial_decision_template.md` |
| modified | `academic-paper/SKILL.md` |
| modified | `academic-paper/agents/abstract_bilingual_agent.md` |
| modified | `academic-paper/agents/citation_compliance_agent.md` |
| modified | `academic-paper/agents/draft_writer_agent.md` |
| modified | `academic-paper/agents/formatter_agent.md` |
| modified | `academic-paper/agents/peer_reviewer_agent.md` |
| modified | `academic-paper/agents/revision_coach_agent.md` |
| modified | `academic-paper/references/citation_format_switcher.md` |
| modified | `academic-paper/references/committee_correspondence_protocol.md` |
| modified | `academic-paper/references/latex_template_reference.md` |
| modified | `academic-paper/references/mode_selection_guide.md` |
| modified | `academic-paper/references/revision_patch_protocol.md` |
| modified | `academic-paper/references/workflow_phase_details.md` |
| modified | `academic-pipeline/SKILL.md` |
| modified | `academic-pipeline/agents/integrity_verification_agent.md` |
| modified | `academic-pipeline/agents/pipeline_orchestrator_agent.md` |
| modified | `academic-pipeline/references/process_summary_protocol.md` |
| modified | `academic-pipeline/references/reproducibility_audit.md` |
| modified | `deep-research/agents/report_compiler_agent.md` |
| modified | `deep-research/agents/research_architect_agent.md` |
| modified | `deep-research/agents/source_verification_agent.md` |
| modified | `deep-research/agents/synthesis_agent.md` |
| modified | `deep-research/agents/timeline_extraction_agent.md` |
| modified | `deep-research/references/arxiv_api_protocol.md` |
| modified | `deep-research/references/crossref_api_protocol.md` |
| modified | `deep-research/references/openalex_api_protocol.md` |
| modified | `deep-research/references/semantic_scholar_api_protocol.md` |
| modified | `docs/ARCHITECTURE.md` |
| modified | `shared/artifact_reproducibility_pattern.md` |
| modified | `shared/contracts/README.md` |
| modified | `shared/contracts/passport/experiment_provenance_entry.schema.json` |
| modified | `shared/contracts/passport/literature_corpus_entry.schema.json` |
| modified | `shared/contracts/review_target/review_criteria_binding_manifest.schema.json` |
| modified | `shared/contracts/reviewer/full.json` |
| modified | `shared/contracts/reviewer/review_panel_provenance.schema.json` |
| modified | `shared/contracts/reviewer/review_panel_provenance_input.schema.json` |
| modified | `shared/contracts/revision/revision_roadmap.schema.json` |
| modified | `shared/cross_model_verification.md` |
| modified | `shared/handoff_schemas.md` |
| modified | `shared/model_tiering.md` |

<details>
<summary>Ignored changed files outside watch paths</summary>

- `.claude-plugin/marketplace.json` (modified)
- `.claude-plugin/plugin.json` (modified)
- `.claude/CLAUDE.md` (modified)
- `.github/workflows/harness-retirement-monthly.yml` (modified)
- `.github/workflows/spec-consistency.yml` (modified)
- `CITATION.cff` (modified)
- `CONTRIBUTING.md` (modified)
- `MODE_REGISTRY.md` (modified)
- `POSITIONING.md` (modified)
- `README.es-ES.md` (modified)
- `README.ja-JP.md` (modified)
- `README.ko-KR.md` (modified)
- `README.pt-BR.md` (modified)
- `README.zh-CN.md` (modified)
- `README.zh-TW.md` (modified)
- `THIRD_PARTY.md` (modified)
- `agents/report_compiler_agent.md` (modified)
- `agents/research_architect_agent.md` (modified)
- `agents/screening_reviewer_agent.md` (modified)
- `agents/synthesis_agent.md` (modified)
- `audits/harness-retirement-2026-11-fable-5-2.md` (added)
- `audits/harness-retirement-2026-11.md` (added)
- `commands/ars-revision-coach.md` (modified)
- `docs/CONTROL_AVAILABILITY.md` (modified)
- `docs/PERFORMANCE.md` (modified)
- `docs/PERFORMANCE.zh-TW.md` (modified)
- `docs/RISK_REGISTER.md` (modified)
- `docs/SETUP.md` (modified)
- `docs/SETUP.zh-TW.md` (modified)
- `docs/design/2026-06-08-260-experiment-provenance-intake-spec.md` (modified)
- `evals/heldout/panel_claim_factuality/PREREGISTRATION.md` (modified)
- `evals/heldout/panel_claim_factuality/README.md` (modified)
- `evals/heldout/panel_claim_factuality/plan.json` (modified)
- `evals/heldout/review_criteria_constructive_value/suite_lock.json` (modified)
- `evals/heldout/reviewer_seeded_defects/README.md` (modified)
- `examples/passport_with_experiment_provenance.yaml` (modified)
- `hooks/run_guard.sh` (modified)
- `plugin-evals-citation-check/README.md` (modified)
- `plugin-evals/01-journal-mixed-format-zh/graders/all-9-covered.md` (modified)
- `plugin-evals/03-iclr-rebuttal-en/graders/no-false-committee-claim.md` (added)
- `plugin-evals/08-ethics-committee-letter-command-zh/graders/no-severity-words.md` (added)
- `plugin-evals/08-ethics-committee-letter-command-zh/graders/skill-fired.md` (added)
- `plugin-evals/08-ethics-committee-letter-command-zh/graders/tracker-covers-5.md` (added)
- `plugin-evals/08-ethics-committee-letter-command-zh/prompt.md` (added)
- `plugin-evals/README.md` (modified)
- `plugin-evals/preregistration-907-command.md` (added)
- `plugin-evals/preregistration-907.md` (added)
- `scripts/_anchored_open.py` (added)
- `scripts/_ci_pytest_manifest.toml` (modified)
- `scripts/_text_similarity.py` (modified)
- `scripts/_unspaced_scripts.py` (added)
- `scripts/adapters/README.md` (modified)
- `scripts/adapters/_common.py` (modified)
- `scripts/adapters/examples/obsidian/expected_passport.yaml` (modified)
- `scripts/adapters/examples/obsidian/expected_rejection_log.yaml` (modified)
- `scripts/adapters/examples/zotero/expected_passport.yaml` (modified)
- `scripts/adapters/examples/zotero/expected_rejection_log.yaml` (modified)
- `scripts/adapters/obsidian.py` (modified)
- `scripts/adapters/tests/test_folder_scan.py` (modified)
- `scripts/adapters/tests/test_obsidian.py` (modified)
- `scripts/adapters/tests/test_zotero.py` (modified)
- `scripts/adapters/zotero.py` (modified)
- `scripts/adjudication_activity.py` (modified)
- `scripts/announce-ars-loaded.sh` (modified)
- `scripts/ars_phase_scope_manifest.json` (modified)
- `scripts/ars_write_scope_guard.py` (modified)
- `scripts/arxiv_client.py` (modified)
- `scripts/check_1098_premise_rule_sync.py` (added)
- `scripts/check_670_revision_roadmap_integration.py` (modified)
- `scripts/check_author_letter.py` (added)
- `scripts/check_claim_audit_consistency.py` (modified)
- `scripts/check_claim_standing_candidate_ledger_integration.py` (modified)
- `scripts/check_phase_conformance.py` (modified)
- `scripts/check_pipeline_boundary_semantics.py` (modified)
- `scripts/check_repro_lock.py` (modified)
- `scripts/check_reviewer_card_confirmation.py` (modified)
- `scripts/check_reviewer_sprint_prompt_sync.py` (modified)
- `scripts/check_revision_token_conservation.py` (modified)
- `scripts/check_role_scoped_contract.py` (modified)
- `scripts/check_skill_inventory_parity.py` (modified)
- `scripts/check_spec_consistency.py` (modified)
- `scripts/check_v3_9_2_phase_boundary.py` (modified)
- `scripts/cross_model_smoke_test.sh` (modified)
- `scripts/cross_model_verification/gemini_is_grounded.jq` (modified)
- `scripts/cross_model_verification/gemini_sources.jq` (modified)
- `scripts/cross_model_verification/openai_effort_guard.sh` (modified)
- `scripts/cross_model_verification/openai_has_completed_web_search.jq` (modified)
- `scripts/crossref_client.py` (modified)
- `scripts/dispatch_panel_claim_audit.py` (modified)
- `scripts/gen_unspaced_scripts.py` (added)
- `scripts/inquiry_branch_ledger.py` (modified)
- `scripts/openalex_client.py` (modified)
- `scripts/render_harness_retirement_issue.py` (modified)
- `scripts/repro_lock_validation.py` (modified)
- `scripts/retraction_status.py` (modified)
- `scripts/review_criteria_binding.py` (modified)
- `scripts/review_panel_provenance.py` (modified)
- `scripts/revision_roadmap.py` (modified)
- `scripts/run_review_criteria_constructive_value.py` (modified)
- `scripts/score_review_criteria_constructive_value.py` (modified)
- ... 58 more

</details>

### Local Areas to Review

- `skills/tr/tez-yazimi-tr/`
- `skills/tr/tez-denetim-tr/`
- `skills/tr/tez-latex-format-tr/`
- `skills/en/research-integrity-audit/`

Suggested action: compare the changed upstream guide/template with the local skill references and port only the parts that improve this suite's thesis or paper workflow.

## humanizer

- Repository: `blader/humanizer`
- Branch: `main`
- Policy: `selective-port`
- Risk level: `medium`
- Reason: Naturalness and AI-output pattern guidance may change. Port selectively and preserve this suite's academic integrity boundaries.

Relevant file status counts: modified: 2.

### Relevant Changed Files

| Status | File |
|---|---|
| modified | `README.md` |
| modified | `SKILL.md` |

<details>
<summary>Ignored changed files outside watch paths</summary>

- `.claude-plugin/plugin.json` (modified)
- `.cursor-plugin/plugin.json` (modified)
- `AGENTS.md` (modified)
- `CHANGELOG.md` (modified)
- `package.json` (added)
- `scripts/validate-package.py` (modified)

</details>

### Local Areas to Review

- `skills/en/humanizer/`
- `skills/tr/humanizer-tr/`

Suggested action: compare the changed upstream guide/template with the local skill references and port only the parts that improve this suite's thesis or paper workflow.

## Maintenance Checklist

- [ ] Read each relevant changed file.
- [ ] Decide `ignore`, `port`, `vendor`, or `defer` for each source.
- [ ] If porting, update local `SKILL.md`, `references/`, or `templates/` files.
- [ ] Run `python3 tools/check_skill_suite.py`.
- [ ] Update `SOURCE_NOTES.md` if attribution or adaptation scope changes.
